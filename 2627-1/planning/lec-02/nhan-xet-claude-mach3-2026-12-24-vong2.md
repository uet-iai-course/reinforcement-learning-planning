# Nhận xét của Claude CLI (thay Codex): mạch 3 "Tính Markov và quá trình quyết định Markov hữu hạn", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html` tại `7b542db` cộng thay đổi chưa commit; 11 trang (L02-3-00, L02-3-01, L02-3-02, L02-3-03, L02-3-04, L02-3-05, L02-3-06, L02-3-07, L02-3-08, L02-3-09, L02-3-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach3-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,43).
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
# Mạch 3 (Tính Markov và MDP hữu hạn), bản sau chỉnh sửa: nhận xét, kiểm trình tự NT-RL-14 và chấm điểm

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở xe đua, tác tử chỉ thấy đèn báo. Hai lịch sử cùng kết thúc bằng "đèn tắt" có thể cho hai tương lai khác nhau (đèn sáng với xác suất 0 hoặc ½). Khi đó "đèn tắt" không có một giá trị xác định (L02-3-01). Vì vậy cần một tiêu chuẩn cho biết khi nào một cách tóm tắt lịch sử là đủ để dự báo. Đó là tính Markov.

Mạch đi theo thứ tự sau:
- định nghĩa tính Markov, rồi mệnh đề: lịch sử và quan sát đầy đủ có tính này;
- quan sát một phần rất phổ biến, còn cửa sổ cỡ cố định thì không cứu được;
- cuối cùng mô tả môi trường bằng trạng thái (mức nhiệt) và hàm động lực $p$, gom lại thành MDP hữu hạn.

Có hai chỗ còn hở:
- Vì sao cần "kích thước cố định" (L02-3-06): **không rút ra được từ trang chiếu**. Trang chỉ ghi "lịch sử dài dần".
- Mạch dừng ở đâu: sau L02-3-09 sinh viên biết "MDP là của môi trường" và thấy hai kiểu tác tử. Nhưng các phần sau giả định tác tử nào (thấy mức nhiệt hay chỉ thấy đèn) thì **không rút ra được từ trang chiếu** (L02-3-09).

### 2. Các "phương pháp" xuất hiện

Mạch không có thuật toán. Có bốn cách làm được dùng như phương pháp.

**(a) Bác bỏ tính Markov bằng hai lịch sử (L02-3-01, L02-3-02)**
- **Ý tưởng:** tìm hai lịch sử có cùng biểu diễn nhưng dự báo bước sau khác nhau.
- **Các bước:**
  1. Chọn biểu diễn "đèn cuối", ở hình là $X_1=f(H_1)$.
  2. Lấy hai lịch sử $H_1$ có cùng $O_1=0$: một lịch sử lái chậm, một lịch sử lái nhanh ở bước đầu.
  3. Suy ra xe đang ở đâu: chắc chắn ở Mát, hoặc Mát và Nóng mỗi nơi ½.
  4. Cho cùng hành động "nhanh" và tính xác suất đèn sáng: 0 so với ½.
  5. Hai số khác nhau, nên biểu diễn không Markov.
- **Vì sao giải được vấn đề:** nếu mọi lịch sử cùng biểu diễn đều cho cùng dự báo, thì phần lịch sử bị bỏ đi không cần cho việc dự báo.
- **So với bản trước:** đã kể lại được từ trang. Tiêu đề cột $O_0,A_0,R_1,O_1$, ngoặc "lịch sử $H_1$" và ngoặc "$X_1=f(H_1)$: đèn cuối" đã lấp ba chỗ hở cũ.
- **Còn phải đoán (L02-3-02):** định nghĩa viết $X_{t+1}$, còn dòng thay số viết $O_2$. Sinh viên phải tự nối "đèn cuối" với $X_2=O_2$.

**(b) Mệnh đề: lịch sử và quan sát đầy đủ (L02-3-03, L02-3-04)**
- Giữ cả lịch sử: cùng biểu diễn tức là cùng lịch sử, nên hai dự báo trùng nhau.
- Thấy được trạng thái: cùng quan sát thì cùng nút trên đồ thị. Nhãn cạnh ra chỉ phụ thuộc nút và hành động, nên dự báo trùng nhau.
- Kể lại được từ trang.
- Vì sao cần giả thiết "tập quan sát, tập phần thưởng hữu hạn", và "khả hữu" ở L02-3-02 nghĩa là gì: **không rút ra được từ trang chiếu** (L02-3-02, L02-3-03).

**(c) Cửa sổ quan sát (L02-3-06)**
- **Ý tưởng:** chỉ giữ $m$ quan sát cuối, kèm hành động và thưởng xen giữa, để biểu diễn có cỡ cố định.
- **Các bước:**
  1. Đặt khung $m=2$ lên hai lịch sử chỉ khác nhau ở bước nằm ngoài khung.
  2. Hàng dưới: sau bước nhanh, Nóng ½; sau một lần chậm còn ¼, vì "Nóng–chậm: ½ ở lại".
  3. Dự báo đèn sáng là 0 so với ¼, nên không Markov.
- **So với "đèn":** nhớ nhiều hơn. **So với lịch sử:** cỡ cố định.
- **Còn phải đoán:**
  - Vì sao "mọi $m$" đều hỏng: sinh viên phải tự suy ra rằng mỗi lần chậm thêm chỉ nhân xác suất Nóng với ½, nên xác suất này không bao giờ về 0. Nhãn "m lớn hơn vẫn hỏng" chỉ khẳng định, không cho lý do.
  - Vì sao cần cỡ cố định: không rút ra được từ trang (xem mục 1).

**(d) Đặc tả môi trường thành MDP hữu hạn (L02-3-07 đến L02-3-09)**
- **Các bước:**
  1. Mỗi cạnh của đồ thị cho một giá trị $p(s',r\mid s,a)$. Hình tô cạnh Mát → Nóng, gắn số (1)–(4) lên đồ thị, ghi $p=\tfrac12$.
  2. Gộp theo thưởng để có xác suất chuyển.
  3. Lấy trung bình thưởng theo xác suất để có phần thưởng kỳ vọng.
  4. Gom tập trạng thái, tập hành động và $p$ thành bộ $(\mathcal S,\mathcal A,p)$.
- **Vì sao được:** "$p$ ghi nhãn cạnh, dù tác tử thấy gì", tức $p$ thuộc về môi trường, không phụ thuộc cái tác tử quan sát.
- **Không rút ra được từ trang chiếu (L02-3-08, L02-3-09):** $\mathcal S=\{\mathrm M,\mathrm N\}$ và $\mathrm Q\notin\mathcal S$, nhưng bảng lại có $p(\mathrm Q\mid\mathrm N,\mathrm{nh})=1$. Vậy $s'$ chạy trên tập nào? Hình chỉ nhắc lại "kết thúc, ngoài S".

### 3. Các công thức chính

**Định nghĩa tính Markov (L02-3-02)**
- (1) là xác suất để thưởng kế bằng $r$ và biểu diễn kế bằng $x'$, khi biết lịch sử $h$ và hành động $a$.
- (2) là cùng xác suất đó, nhưng với lịch sử $h'$.
- Đòi (1) = (2) với mọi $t,a,r,x'$ khi $f(h)=f(h')$, tức biểu diễn thay được lịch sử khi dự báo.
- Thay số: $0\ne\tfrac12$.
- Điều kiện $f(h)=f(h')$ chỉ đọc được qua ngoặc ở hình L02-3-01, không được thay số tại L02-3-02.

**Hàm động lực (L02-3-07)**
- $p(s',r\mid s,a)$: (3) đang ở $s$, (4) làm $a$, thì (1) sang $s'$ và (2) nhận $r$ với xác suất bằng nhãn cạnh.
- Thay số trên hình: $p(\text{Nóng},2\mid\text{Mát},\text{nh})=\tfrac12$.
- "$\forall t$" (không đổi theo thời gian) đọc được gián tiếp từ "nhãn cạnh".

**Xác suất chuyển (L02-3-08)**
- (1) cộng các xác suất có cùng $s'$ nhưng khác $r$.
- "Mỗi $s'$ một mức thưởng: tổng một số hạng." Bảng cho đủ số.

**Phần thưởng kỳ vọng (L02-3-08)**
- (2) là thưởng trung bình một bước: mỗi mức thưởng nhân với xác suất của nó.
- Thay số: $2\cdot\tfrac12+2\cdot\tfrac12=2$; L02-3-10 có thêm $3\cdot\tfrac12+2\cdot\tfrac12=2{,}5$.
- Mục đích "cho phần giá trị" có nêu, nhưng còn mơ hồ: không nói giá trị sẽ dùng $r(s,a)$ thế nào.

**MDP hữu hạn (L02-3-09)**
- Ba thành phần: các trạng thái, các hành động, và $p$.
- Có bộ thay số cụ thể.
- Tập trạng thái kế, gồm cả Q, không được nêu (xem (d)).

---

## Đề xuất lần trước: đã thực hiện đến đâu

| Trang | Đề xuất trước | Tình trạng | Đánh giá |
|---|---|---|---|
| L02-3-01 | Tiêu đề cột $O_0,A_0,R_1,O_1$, ngoặc "lịch sử $H_1$" | **Đã làm** | Tốt. Thêm chú giải "0: tắt, 1: sáng" giúp đọc $O_t$. |
| L02-3-01 | Ngoặc "$X_1=f(H_1)$: đèn cuối" | **Đã làm** | Đúng ý, nhưng chữ xoay dọc khó đọc. |
| L02-3-01 | Dòng cuối "Cùng đèn tắt, tương lai khác: giá trị … không xác định" | **Đã làm** | Lấp được chỗ hở lớn nhất của "Ý đồ". |
| L02-3-02 | Đưa "Trực quan." lên trên Định nghĩa | **Chưa làm** | Vẫn nằm sau công thức, cạnh chú giải. |
| L02-3-02 | Dòng (0) $f(h)=f(h')=0$ trong khối aligned | **Chưa làm** | Được bù một phần nhờ ngoặc ở L02-3-01. |
| L02-3-03 | Trực quan bám ví dụ cho cả (a) và (b) | **Làm một phần** | Chỉ có vế (a): "Giữ cả lịch sử thì không mất gì". Vế (b) không trỏ về hàng đối chứng "thấy mức nhiệt" ở L02-3-01. |
| L02-3-03 | Lý do giả thiết hữu hạn | **Chưa làm** | |
| L02-3-04 | "Nhắc lại" cụ thể | **Đã làm** | Tốt. |
| L02-3-04 | Chuỗi "⇒ cùng dự báo" | **Làm một phần** | Thiếu vế cuối "cùng dự báo"; vẫn là chữ. |
| L02-3-04 | Câu hỏi "trái giả thiết của phần nào" | **Đã làm** | Tốt. |
| L02-3-05 | Thay cờ vua bằng Tic-tac-toe | **Đã làm** | Đúng, ảnh đã đổi. Phần mô tả hình trong `mach.md` còn ghi cờ vua, là chỗ lệch của tệp văn bản. |
| L02-3-06 | Định nghĩa khớp khung (kèm hành động, thưởng) | **Làm một phần** | Nhãn hình "m = 2, kèm lái, thưởng" đã khớp; dòng định nghĩa vẫn chỉ ghi "m quan sát cuối". |
| L02-3-06 | Lý do cần kích thước cố định | **Chưa làm** | |
| L02-3-06 | Thay "m lớn hơn vẫn hỏng" bằng lý do | **Làm một phần** | Thêm "Nóng–chậm: ½ ở lại" cho cơ chế, nhưng nhãn "m lớn hơn vẫn hỏng" (khẩu ngữ, không lý do) vẫn còn. |
| L02-3-06 | Dòng cuối "Mọi $m$: …" | **Đã làm** | |
| L02-3-07 | Hình đồ thị gắn (1)–(4) | **Đã làm, tốt** | Thay đổi có giá trị nhất của bản này: $p$ thành "nhãn cạnh" nhìn thấy được. |
| L02-3-07 | Trực quan nêu giả thiết chuyển sang trạng thái | **Đã làm theo cách khác** | "dù tác tử thấy gì" nối được quan sát với môi trường. Tốt. |
| L02-3-08 | Tách hai trang (≤ 1 phần tử mới), nêu vấn đề | **Làm một phần** | Có dòng dẫn "Cho phần giá trị, suy từ $p$". Vẫn hai ký hiệu mới trên một trang, mục đích còn mơ hồ. |
| L02-3-09 | Thay "bảng động lực" | **Đã làm** | |
| L02-3-09 | Q chỉ làm trạng thái kế | **Chưa làm** | Nhãn "kết thúc, ngoài S" chỉ nhắc lại $\mathrm Q\notin\mathcal S$. |
| L02-3-10 | Câu chuyển mạch nối MDP | **Đã làm** | "$r(\mathrm M,\mathrm{ch})=1$ mãi: tổng vô hạn" nối tốt sang mạch Lợi tức. |

Tóm lại, bốn trong năm chỗ "cần sửa trước" đã được xử lý toàn bộ hoặc một phần. Chỗ còn nguyên là mâu thuẫn bề ngoài giữa $\mathrm Q\notin\mathcal S$ và $p(\mathrm Q\mid\cdot)$.

---

## Kiểm trình tự NT-RL-14 cho bài khái niệm

| Điểm kiểm | Kết quả | Ghi chú |
|---|---|---|
| Bài không có thuật toán chính | Đạt | Mạch 3 là mạch khái niệm; không có trang "Thuật toán.". |
| Mạch mở đầu: bài toán, ví dụ chung, ứng dụng có nguồn | Đạt (không chấm ở đây) | Bài toán ở L02-1-05, xe đua ở L02-1-06, Szepesvári (2010) ở L02-1-07, Gymnasium 1.4.0 ở L02-1-08. |
| Vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | **Lệch nhẹ ở 2 chỗ** | Xem danh sách ngay dưới bảng. |
| Mỗi mạch nội dung có "Câu hỏi:" | Đạt | L02-3-04 và L02-3-10. |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | Đạt (không chấm ở đây) | L02-6-12, L02-6-13. Mạch 3 không cần trang "Bài tập:". |
| $v_\pi$, $q_\pi$ không qua Bellman | Đạt | Mạch 3 chuẩn bị $p(s'\mid s,a)$ và $r(s,a)$; L02-5-04 cộng kỳ vọng từng bước. |

Phần đi đúng thứ tự:
- L02-3-01 nêu vấn đề kèm số.
- L02-3-03 đặt trực quan trước mệnh đề.
- L02-3-07 có trực quan, định nghĩa và hình có số.
- L02-3-10 là trang kiểm tra.

Hai chỗ lệch:
- **L02-3-02:** phát biểu đi trước trực quan.
- **L02-3-08:** hai khái niệm trên một trang. Dòng vấn đề có, nhưng không nói rõ mỗi đại lượng trả lời câu hỏi gì.

Hai chỗ lệch được tính vào "Mạch dẫn dắt".

---

## Nhận xét và đề xuất theo trang

**L02-3-01, ví dụ đèn báo** (trang tốt nhất của mạch)
- Ô "½ Nóng" đọc như "Nóng với xác suất ½" và bỏ mất Mát. Nên ghi "Mát ½ · Nóng ½".
- Đồ thị thiếu hai cạnh chậm từ Nóng, trong khi L02-3-06 dùng đúng cạnh "Nóng–chậm: ½ ở lại". Nên vẽ hai cạnh này nét mờ, không cần nhãn, để đồ thị không gợi ý sai rằng Nóng không có hành động chậm.
- Ngoặc "$X_1=f(H_1)$: đèn cuối" đang xoay dọc. Nên đặt ngang dưới ngoặc "lịch sử $H_1$", ví dụ "$X_1=f(H_1)=O_1$: đèn cuối". Cách ghi này cũng chuẩn bị cho chỗ $X_2=O_2$ ở L02-3-02.

**L02-3-02, định nghĩa tính Markov**
- Đưa "Trực quan. Cùng biểu diễn thì cùng dự báo." lên trên dòng Định nghĩa. Số âm tiết không đổi, và trang đúng NT-RL-14.
- Trong khối thay số, viết $O_2$ thành $X_2{=}O_2{=}1$. Khối vẫn là công thức hiển thị, không thêm âm tiết, và sinh viên khỏi phải đoán $X_{t+1}$ là gì.
- Nếu còn chỗ trong cùng khối aligned, thêm dòng $f(0,\mathrm{ch},1,0)=f(0,\mathrm{nh},2,0)=0$.

**L02-3-03, mệnh đề**
- Viết Trực quan đủ hai vế: "Giữ cả lịch sử thì không mất gì; thấy mức nhiệt như hàng đối chứng." Câu này trỏ về hàng "thấy mức nhiệt: không cần lịch sử" đã có ở L02-3-01.
- Trang đang khoảng 37/40 âm tiết. Nếu vượt trần, rút "tập quan sát, tập phần thưởng hữu hạn" thành "các tập hữu hạn".

**L02-3-04, ý tưởng chứng minh**
- Chuỗi suy luận (b) nên vẽ thành hình nhỏ, bỏ gạch đầu dòng (b) để về trần 40 của trang có hình. Mô tả hình:
  - Bên trái: hai dải lịch sử khác nhau cùng kết thúc bằng ô "Nóng". Hai mũi tên hội tụ vào nút N, từ N tỏa đúng hai cạnh (chậm: ½ về M, ½ ở lại; nhanh: 1, −10). Nhãn: "cùng nút, cùng cạnh ra".
  - Bên phải, đối chứng: ô "tắt" có hai mũi tên tới hai nút M và N, mỗi nút một chùm cạnh khác nhau. Nhãn: "một quan sát, hai nút".
- Hình bên phải cũng là hình cho Câu hỏi "đèn báo trái giả thiết của phần nào".
- Nếu còn âm tiết, thêm một dòng cho giả thiết hữu hạn: "Hữu hạn: mỗi lịch sử khả hữu có xác suất dương." Dòng này giải luôn chữ "khả hữu" ở L02-3-02.

**L02-3-05, so sánh quan sát đầy đủ và một phần**
- Thẻ Tic-tac-toe đã đúng. Các nhãn vàng ("địch ẩn: cùng sương", "hai góc giống nhau", "Mát, Nóng: cùng tắt") cho đúng lý do theo định nghĩa. Tốt.
- Hoạt động "Xếp mỗi thẻ" mất tác dụng, vì ngay lớp đầu thẻ đã nằm sẵn trong hai khung. Đề xuất:
  - Lớp đầu: sáu thẻ đánh số xếp lẫn trong một lưới 3×2, theo thứ tự 1 Mê cung, 6 Xe đua chỉ đèn, 2 Tic-tac-toe, 4 Dota, 3 Xe đua mức nhiệt, 5 Robot.
  - Lớp sau: bố cục hai khung như hiện nay.
  - Gắn nhãn "Câu hỏi:" cho dòng "Xếp mỗi thẻ vào một nhóm."

**L02-3-06, cửa sổ quan sát**
- Thay nhãn "m lớn hơn vẫn hỏng" bằng "m lớn hơn: Nóng $(\tfrac12)^{m}>0$". Nhãn này ≤ 5 âm tiết nên không tính vào số đếm. Nó bỏ được chữ khẩu ngữ "hỏng" và cho lý do của "Mọi $m$".
- Dòng dẫn nên nối với L02-3-03(a) và nêu lý do cần cỡ cố định: "Lịch sử Markov nhưng dài mãi, số lịch sử không hữu hạn." Câu này dài hơn câu cũ khoảng 3 âm tiết. Để bù, rút dòng cuối thành "Mọi $m$: cùng cửa sổ, khác dự báo."
- Dòng định nghĩa: "Cửa sổ quan sát: $m$ quan sát cuối, kèm hành động, thưởng." Nếu vượt trần, giữ chữ như hiện nay vì nhãn hình đã nói đủ.

**L02-3-07, hàm động lực**
- Hình tốt. Có thể bỏ chú thích "p là nhãn cạnh" vì trùng dòng Trực quan.

**L02-3-08, xác suất chuyển và phần thưởng kỳ vọng**
- Trang vẫn có hai phần tử mới, vượt trần "≤ 1 phần tử mới", và đang sát trần 40 âm tiết. Thêm vào đó, $p$ bị dùng cho hai hàm khác số đối số mà trang không lưu ý.
- Đề xuất tách bằng chỗ trống cuối cùng: deck hiện 71 trang, tách xong là 72, đúng trần.
  - Trang "Xác suất chuyển": dòng dẫn "Xe tới đâu, bỏ qua thưởng: gộp theo $r$." Công thức (1), ba hàng $p(\cdot\mid s,a)$ của bảng, dòng "Mỗi $s'$ một mức thưởng: tổng một số hạng".
  - Trang "Phần thưởng kỳ vọng": dòng dẫn "Thưởng trung bình một bước; giá trị cộng các số này qua các bước." Công thức (2), hàng $r(s,a)$ có dòng thay số.
- Nếu muốn giữ 71 trang, chuyển hộp Câu hỏi của L02-3-10 xuống cuối trang "Phần thưởng kỳ vọng" rồi bỏ L02-3-10. Câu chuyển "lái chậm mãi: tổng vô hạn" thì đưa lên L02-3-09. Phải kiểm lại trần 40 bằng `deck_lint.py`.

**L02-3-09, MDP hữu hạn**
- Đây là chỗ cần sửa trước nhất: tập của $s'$. Đề xuất hai thay đổi:
  - Trong công thức hiển thị, đổi "$\mathrm Q\notin\mathcal S$" thành "$\mathrm Q\notin\mathcal S,\ s'\in\mathcal S\cup\{\mathrm Q\}$".
  - Đổi nhãn dưới Q thành "kết thúc: chỉ là $s'$" (≤ 5 âm tiết).
- Đóng mạch: thêm vào Lưu ý một vế cho biết tác tử nào được dùng từ đây, ví dụ "Lưu ý: MDP là của môi trường; từ đây tác tử thấy mức nhiệt."
- Biểu tượng tròn rỗng trên mũi tên "chỉ thấy đèn" chưa giống đèn. Nên vẽ bóng đèn như ở L02-3-01.

**L02-3-10, câu hỏi**
- Câu hỏi tốt. Biến thể thưởng 3 và 2 là cần thiết, vì ở ví dụ gốc $r(\mathrm M,\mathrm{nh})=2$ không phân biệt được "trung bình có trọng số" với "lấy một mức".
- Câu chuyển nên ghi chủ ngữ: "Lái chậm mãi: $r(\mathrm M,\mathrm{ch})=1$ mỗi bước, tổng vô hạn."

---

## Điểm trừ theo tiêu chí

**Ý đồ của mạch**
- L02-3-06: lý do cần "kích thước cố định" không có trên trang.
- L02-3-09: không nói từ đây dùng tác tử nào, nên điểm đến của mạch phải đoán.

**Hiểu trực quan thuật toán** (chấm theo cách đặc tả bài toán)
- L02-3-08, L02-3-09: $\mathrm Q\notin\mathcal S$ trong khi $p(\mathrm Q\mid\mathrm N,\mathrm{nh})=1$.
- L02-3-02: $X_{t+1}$ và $O_2$ phải tự nối với nhau.

**Mạch dẫn dắt**
- L02-3-02: định nghĩa đi trước trực quan, lệch NT-RL-14.
- L02-3-08: hai phần tử mới trên một trang, dòng vấn đề còn mơ hồ.
- L02-3-05 → L02-3-06: dòng dẫn không nối với mệnh đề (a).
- Văn phong: L02-3-06 còn chữ "hỏng" thay cho "không Markov".

**Trực quan hóa**
- L02-3-04: chuỗi "cùng quan sát → cùng nút → cùng cạnh ra" vẫn là chữ.
- L02-3-05: hoạt động xếp thẻ lộ đáp án ngay từ lớp đầu.

**Liên kết ví dụ–toán**
- L02-3-02: $f(h)=f(h')$ chỉ thấy gián tiếp qua hình trang trước, và $X_2=O_2$ không ghi.
- L02-3-09: miền của $s'$ chưa có nghĩa trên trang.

**Cân bằng trực giác–chứng minh**
- L02-3-06: "m lớn hơn vẫn hỏng" chưa có dòng lý do $(\tfrac12)^m>0$.
- L02-3-03: vế (b) thiếu trực quan bám ví dụ; giả thiết hữu hạn và chữ "khả hữu" không có lý do (nhỏ).

**Từ lý thuyết đến thuật toán**
- L02-3-08: "Cho phần giá trị" chưa nói giá trị sẽ dùng $p(s'\mid s,a)$ và $r(s,a)$ thế nào.

## Câu hỏi cho tác giả

1. Deck còn đúng một chỗ trống (71/72). Nếu chỗ này dùng để tách L02-3-08, thì không còn chỗ cho một trang "Ý tưởng chứng minh" rằng biểu diễn Markov làm giá trị thành hàm của biểu diễn. Ý này được dùng ở L02-7-02. L02-3-01 hiện chỉ nêu chiều ngược lại ("không Markov thì giá trị không xác định"). Thêm cả hai trang sẽ lên 73, vượt trần. Tác giả muốn dùng chỗ trống cho việc nào? Nếu giữ 71 trang, có thể theo phương án gộp Câu hỏi của L02-3-10 vào trang "Phần thưởng kỳ vọng".

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: lý do "để có một giá trị" đã nằm ở L02-3-01, nhưng lý do cần cỡ cố định (L02-3-06) và điểm đến của mạch (tác tử nào, L02-3-09) chưa kể lại được từ trang. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: kể lại được cách bác bỏ Markov và cách đặc tả MDP, nhưng $s'\in\mathcal S\cup\{\mathrm Q\}$ (L02-3-08, L02-3-09) và $X_2=O_2$ (L02-3-02) phải đoán. |
| Mạch dẫn dắt | 8 | Mốc 8: mỗi trang đẩy câu hỏi thêm một bước, còn lệch trình tự ở L02-3-02 (định nghĩa trước trực quan), hai phần tử mới ở L02-3-08 và chuyển L02-3-05 → L02-3-06 thiếu nối với (a). |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: hình mới ở L02-3-07 biến $p$ thành nhãn cạnh, nhưng chuỗi suy luận L02-3-04 còn viết bằng chữ và hoạt động xếp thẻ L02-3-05 lộ đáp án. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi công thức chính đã có dòng thay số, còn $f(h)=f(h')$ và $X_2=O_2$ (L02-3-02) cùng miền của $s'$ (L02-3-09) chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: định nghĩa, mệnh đề, hàm động lực đều có trực quan và lý do, còn "m lớn hơn vẫn hỏng" (L02-3-06) thiếu dòng $(\tfrac12)^m>0$ và vế (b) ở L02-3-03 thiếu trực quan bám ví dụ. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: thấy rõ chuỗi tính Markov → $p$ → $p(s'\mid s,a)$, $r(s,a)$ → MDP, còn vai trò của hai đại lượng suy ra đối với việc tính giá trị (L02-3-08) chỉ nêu mơ hồ. |
