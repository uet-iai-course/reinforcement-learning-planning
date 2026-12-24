# Nhận xét của Claude CLI (thay Codex): mạch 4 "Đánh giá chính sách bằng giải hệ", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html` tại `764dc98` cộng thay đổi chưa commit; 11 trang (L03-4-00, L03-4-01, L03-4-02, L03-4-03, L03-4-04, L03-4-05, L03-4-06, L03-4-07, L03-4-08, L03-4-09, L03-4-10).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 7,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Đánh giá chính sách bằng giải hệ" (mạch 4) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html#/4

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
Ảnh đính kèm là 11 trang của phần này, đúng thứ tự trình chiếu (L03-4-00, L03-4-01, L03-4-02, L03-4-03, L03-4-04, L03-4-05, L03-4-06, L03-4-07, L03-4-08, L03-4-09, L03-4-10), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-4-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét mạch 4 (Bài 03): "Đánh giá chính sách bằng giải hệ"

**Tóm tắt.** Mạch đi đúng vòng rút gọn: ý tưởng kèm một lần tính tay, listing, chạy tay hiện dần, trang cài đặt, trang hội tụ, câu hỏi, bài tập. Các con số đều đúng: tôi đã tính lại toàn bộ các trang 4-01, 4-05, 4-06, 4-09 và ô giữa lưới ở 4-10. Hình ở 4-04 là trang tốt nhất của mạch. Có ba điểm yếu chính:

1. Trang mở mạch (4-01) không nhắc lại vấn đề. Mục tiêu "ô ? của chọn đều" chỉ hiện ra ở 4-09.
2. Chạy tay trên luôn nhanh gần như không minh họa được thuật toán. Ma trận $A$ đã là tam giác nên không có bước khử nào, chính sách tất định nên trọng số $\pi$ không được dùng tới, và phần dư luôn bằng 0.
3. Trang hội tụ 4-08 đưa ra chi phí $\tfrac23 n^3$ mà không có đường tính. Trang cũng không nói vì sao phần dư nhỏ thì nghiệm gần đúng.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở mạch 1, ô giá trị của chính sách chọn đều còn để "?". Mạch 3 đã đưa bài toán về hệ tuyến tính $(I-\gamma P_\pi)v=r_\pi$, có đúng một nghiệm khi $\gamma<1$, nhưng kết thúc bằng câu "Chưa có thủ tục cho hệ $n$ ẩn". Mạch này dựng thủ tục đó qua bốn việc: lập hệ từ hàm động lực, khử Gauss, kiểm phần dư, rồi suy ra $q$. Thủ tục được chạy thử trên luôn nhanh và kết thúc bằng việc điền ô "?" của chọn đều ở 4-09.

Chỗ còn thiếu: lý do mạch tồn tại không có trên trang mở mạch. 4-01 chỉ ghi "Không cộng chuỗi: khử từng ẩn". Sinh viên phải tự nhớ lại L03-1-05 và L03-3-08 mới biết đang giải để làm gì. Vì sao chạy tay trên luôn nhanh chứ không trên chọn đều: **không rút ra được từ trang chiếu (L03-4-04)**.

### 2. Phương pháp và thuật toán

**Khử Gauss (4-01)**
- **Ý tưởng:** cộng một bội của phương trình này vào phương trình kia để một ẩn biến mất. Giải ẩn còn lại, rồi thế ngược lên.
- **Các bước:**
  - Viết hai phương trình Bellman của $\pi_1$ thành hai hàng.
  - Lấy hàng Nóng cộng một phần ba hàng Mát, hệ số của $v(\mathrm M)$ về 0.
  - Chia để có $v(\mathrm N)$.
  - Thế vào hàng Mát để có $v(\mathrm M)$.
  - Thay cả hai lại vào hàng Nóng để thấy lệch 0.
- **Vì sao giải được vấn đề:** hệ có hữu hạn ẩn nên khử xong sau hữu hạn bước, không phải cộng chuỗi vô hạn.
- **Khác cách trước:** Bài 02 cộng chuỗi hình học hoặc liệt kê, chỉ dùng được khi cấu trúc đặc biệt. Chuỗi Neumann ở mạch 3 là tổng vô hạn.
- **Chỗ phải đoán:** hệ số $\tfrac13$ được giải thích bằng "$\tfrac13=\tfrac14:\tfrac34$". Lý do thật là "để $-\tfrac14+\tfrac13\cdot\tfrac34=0$", nhưng trang không viết ra (L03-4-01).

**ĐÁNH-GIÁ-GIẢI-HỆ với bốn hàm con (4-02, 4-03)**
- **Ý tưởng:** gom phương trình Bellman của mọi trạng thái thành một hệ tuyến tính, giải đúng một lần, kiểm bằng cách thay lại, rồi tính giá trị hành động.
- **LẬP-HỆ:**
  - Với mỗi trạng thái, xét mỗi hành động chính sách có thể chọn và mỗi phản hồi (trạng thái kế, thưởng) có thể xảy ra.
  - Trọng số của phản hồi là xác suất chọn hành động nhân xác suất phản hồi.
  - Cộng trọng số × thưởng vào ô thưởng của hàng.
  - Nếu trạng thái kế không kết thúc, cộng trọng số vào ô (hàng hiện tại, cột trạng thái kế). Trạng thái kết thúc không có cột vì giá trị của nó bằng 0. Hình 4-04 cho thấy rõ việc này.
  - Cuối cùng kiểm không hàng nào có tổng vượt 1.
- **GIẢI-TUYẾN-TÍNH:** chuyển vế để có $A=I-\gamma P$, rồi khử Gauss. Không lập nghịch đảo.
- **KIỂM-PHẦN-DƯ:** thay nghiệm vào hệ và lấy độ lệch lớn nhất theo trạng thái. Nếu độ lệch lớn so với cỡ của thưởng thì báo sai số làm tròn.
- **TÍNH-Q:** với mỗi cặp trạng thái–hành động, ấn định hành động đầu, lấy trung bình theo phản hồi của thưởng cộng giá trị chiết khấu của trạng thái kế.
- **Vì sao giải được vấn đề:** phương trình Bellman (mạch 2) đúng cho $v_\pi$, và dạng ma trận có nghiệm duy nhất khi $\gamma<1$ (mạch 3). Vậy nghiệm của hệ chính là $v_\pi$, như dòng "Bảo đảm" ở 4-08.
- **Khác cách trước:** dùng được cho mọi chính sách, kể cả ngẫu nhiên, và dừng sau hữu hạn phép tính.
- **Không rút ra được từ trang chiếu:**
  - Vì sao thuật toán phải trả thêm $q$. Lý do chỉ lộ ra ở dòng Diễn giải của 4-06 (L03-4-02).
  - Phần dư nhỏ thì $v$ gần $v_\pi$ đến mức nào. Lượt chạy tay luôn cho phần dư bằng 0 nên không thấy bước kiểm bắt được gì (L03-4-03, L03-4-05).
  - Vì sao ngưỡng là $\eta\cdot\max(1,\|r\|_\infty)$, tức vì sao dùng ngưỡng tương đối (L03-4-03).
  - Khử có thể gặp hệ số chéo bằng 0 không (L03-4-03).
  - Ở lượt chạy tay, ô "khử: hàng Nóng một ẩn" thực ra không khử gì, vì hàng Nóng của $A$ đã là $(0;1)$. Sinh viên không thấy bước then chốt của GIẢI-TUYẾN-TÍNH chạy trong lượt chạy tay (L03-4-05).

### 3. Công thức chính

| Công thức | Kể lại bằng lời, chỉ từ mặt trang | Chỗ thiếu |
|---|---|---|
| $(I-\gamma P_\pi)v=r_\pi$ (4-01, 4-03) | Từ "$v=r+\gamma Pv$": giá trị bằng thưởng một bước cộng giá trị chiết khấu của bước sau, chuyển vế sang trái. | Đủ. |
| $w=\pi(a\mid s_i)\,p(s',\rho\mid s_i,a)$; $r_i\mathrel{+}=w\rho$; $P_{ij}\mathrel{+}=w$ (4-02) | $w$ là xác suất "chọn $a$ rồi gặp phản hồi đó". $r_i$ dồn thành thưởng kỳ vọng một bước. $P_{ij}$ dồn thành xác suất sang $s_j$. Hình 4-04 nối từng cạnh với ô của nó. | Ở lượt chạy tay $\pi=1$ nên phép nhân với $\pi$ không được thấy (L03-4-04). |
| Tổng hàng của $P$ $>1+\eta$ thì báo lỗi (4-02) | Tổng hàng là xác suất không kết thúc. Vượt 1 nghĩa là $p$ nhập sai. | Không nói đây chính là điều kiện mà chứng minh nghiệm duy nhất ở L03-3-06 cần (L03-4-02). |
| $e=\|v-r-\gamma Pv\|_\infty$, so với $\eta\max(1,\|r\|_\infty)$ (4-03) | $e$ đo độ lệch lớn nhất khi thay nghiệm vào hệ. Vượt ngưỡng thì báo. | Không có đường từ $e$ đến sai số của $v$. $\eta$ không có giá trị số nào (L03-4-03, L03-4-07). |
| $q(s,a)=\sum p(s',\rho\mid s,a)[\rho+\gamma v(s')]$ (4-03, 4-06) | Ấn định hành động đầu, trung bình thưởng cộng giá trị kế chiết khấu. Cột $q-v$ đo phần được hay mất khi đổi hành động đầu. | Đủ. |
| $\sum_k 2(n-k)^2\approx\tfrac23 n^3$ (4-08) | Đọc được kết quả "bậc ba". | Vì sao mỗi bước tốn $2(n-k)^2$, $k$ chạy từ đâu đến đâu, và "nghịch đảo gấp ba" ở 4-07: **không rút ra được từ trang chiếu (L03-4-08, L03-4-07)**. |

---

## Nhận xét theo trang

- **L03-4-00.** Đúng luật NT-RL-18: năm cụm từ khóa, không có dòng dẫn.
- **L03-4-01.**
  - Thiếu một dòng nêu vấn đề.
  - Lý do của hệ số $\tfrac13$ viết dưới dạng tỉ số, không nói mục đích là triệt tiêu một hệ số.
  - Quá trình khử chỉ được viết thành bảng chữ.
  - Ưu điểm: thử trên $\pi_1$, đáp số $(3{,}5;2{,}5)$ đã biết, nên bước "kiểm" có ý nghĩa.
- **L03-4-02.**
  - Listing chia hàm con có tên, mỗi cột ≤ 14 dòng.
  - Đầu vào ghi đúng giả thiết: MDP hữu hạn, chiết khấu dưới 1.
  - Dòng "Đầu ra" không nói $q$ dùng để làm gì.
  - Phép kiểm tổng hàng không được nối với tính chất nào đã học.
- **L03-4-03.**
  - Định nghĩa phần dư rõ.
  - Chú thích "không tính $A^{-1}$" tốt.
  - Không nói phần dư bảo đảm điều gì.
- **L03-4-04.**
  - Hình tốt nhất của mạch: cạnh nối thẳng vào ô, "không cột Q", tổng hàng bằng 0 ở hàng Nóng.
  - Hạn chế đến từ việc chọn chính sách tất định. Vòng "mỗi $a$ có $\pi(a\mid s_i)>0$" chỉ chạy một lần mỗi hàng.
- **L03-4-05.**
  - Ma trận $A$ đã tam giác nên không có bước khử. Hàng "khử: hàng Nóng một ẩn" dễ gây hiểu sai rằng khử là "đọc thẳng".
  - KIỂM-PHẦN-DƯ tính bằng số đúng nên ra 0, không cho thấy công dụng.
  - Tiêu đề dài, xuống hai dòng.
- **L03-4-06.**
  - Bảng đúng, cột $q-v$ hay.
  - Dòng Diễn giải dùng "lợi tức" ở chỗ cần "lợi tức kỳ vọng" (giá trị).
  - Kết luận "luôn nhanh chưa tốt nhất" nhảy một bước. Đổi riêng bước đầu là một chính sách không dừng, và "tốt nhất" đến mạch 5 mới được định nghĩa.
- **L03-4-07.** Đúng vai trò trang cài đặt, không có mã. "Lập nghịch đảo tốn gấp ba" là con số không có đường tính, và $\eta$ không có giá trị gợi ý.
- **L03-4-08.**
  - Có điểm dừng, chi phí, bộ nhớ, giới hạn "mỗi lần một chính sách", và dòng "Bảo đảm" nối về mạch 3.
  - Thiếu đường tính cho $\tfrac23 n^3$ và thiếu chặn sai số theo phần dư.
- **L03-4-09.**
  - Câu hỏi kiểm đúng chỗ khó của LẬP-HỆ: trọng số $\pi\cdot p$ và cạnh sang trạng thái kết thúc.
  - Lời giải bỏ qua bước thế ngược ra $v(\mathrm M)=\tfrac{24}{17}$.
  - Hệ số $\tfrac15$ lặp lại cách giải thích kiểu tỉ số như 4-01.
- **L03-4-10.**
  - Bài tập đúng luật: đề từ tệp bài tập, có nguồn, lời giải không trên trang.
  - Tính lại: $0{,}9\cdot\tfrac14(2{,}3+0{,}4-0{,}4+0{,}7)=0{,}675\approx0{,}7$, khớp.
  - Câu chốt "Chưa biết chính sách nào tốt hơn" nối sang mạch 5.

---

## Kiểm trình tự NT-RL-14 cho Bài 03

| Bước | Trang | Đánh giá |
|---|---|---|
| 1. Bài toán | L03-1-05 | Có. Bảng ba chính sách, ô "?" của chọn đều. |
| 2. Ví dụ chung xe đua | L03-1-06 | Có, nguồn CS188. |
| 3. Ứng dụng có nguồn | L03-1-08 | Có. Tồn kho (Szepesvári, 2010), backgammon (Bertsekas, 2020). |
| Giới hạn của Bài 02 | L03-1-05, L03-1-09 | Có. "chưa tính được"; "chuỗi hình học cần thưởng kỳ vọng không đổi". |
| 4. Tính chất | mạch 2, mạch 3 | Có. Phương trình Bellman, dạng ma trận, nghiệm duy nhất khi $\gamma<1$. |
| 5. Ý tưởng kèm một cập nhật tính tay | L03-4-01 | Có, nhưng thiếu dòng nêu vấn đề ở đầu mạch (điểm trừ Mạch dẫn dắt). |
| 6. "Thuật toán." với listing, hàm con có tên | L03-4-02, L03-4-03 | Có, đúng giới hạn dòng. |
| 7. Chạy tay hiện dần ngay sau listing | L03-4-04 đến L03-4-06 | Có, nhưng chính sách được chọn không cho thấy bước khử và trọng số $\pi$ (điểm trừ). |
| 8. Cài đặt (không mã) | L03-4-07 | Có. |
| 9. Đánh giá ("Hội tụ: …") | L03-4-08 | Có, thiếu đường tính chi phí và chặn sai số. |
| 10. Cải tiến | mạch 5–6 (khối "cải tiến" trong sơ đồ L03-7-01) | Bài khái niệm, không đòi vòng đầy đủ. |
| "Câu hỏi:" của mạch | L03-4-09 | Có. |
| Bài tập cuối mạch | L03-4-10 | Có. |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | L03-6-12, L03-6-13 | Có, đúng chỗ (mạch 6), không thuộc mạch 4. |
| Ranh giới với Bài 02 | toàn mạch 4 | Đạt. Không định nghĩa lại MDP, lợi tức, $v_\pi$, $q_\pi$. TÍNH-Q dùng mệnh đề "$q_\pi$ theo $v_\pi$" của mạch 2. |
| Giả thiết | 4-02, 4-07, 4-08 | Đúng ghi chú: MDP hữu hạn, $\gamma<1$. Sự tồn tại nghiệm của phương trình tối ưu chỉ dẫn nguồn ở L03-6-05, ngoài mạch này. |

Trình tự lõi "vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra" ứng với mạch 4 như sau:
- **Vấn đề:** thiếu trên mặt trang của mạch.
- **Trực giác và ví dụ có số:** 4-01.
- **Phát biểu:** 4-02, 4-03.
- **Vận dụng:** 4-04 đến 4-06, sau đó là cài đặt và hội tụ, đúng vòng rút gọn.
- **Kiểm tra:** 4-09.

Sĩ số trang: cả bài 69 trang, 7 mạch, đều dưới trần. Các đề xuất dưới đây không thêm trang.

---

## Đề xuất, theo thứ tự ưu tiên

### 1. Nêu vấn đề ngay ở L03-4-01

Thay câu "Không cộng chuỗi: khử từng ẩn." bằng:
> Chọn đều còn ô "?": cần thủ tục cho hệ $n$ ẩn. Thử trước trên $\pi_1$, đáp số đã biết.

Câu này khoảng 20 âm tiết, không thêm phần tử mới.

Ở hàng "khử Gauss", thay "$\tfrac13=\tfrac14:\tfrac34$" bằng "chọn $\tfrac13$ để $-\tfrac14+\tfrac13\cdot\tfrac34=0$". Khi đó mục đích của phép khử (triệt tiêu một hệ số) nằm ngay trên trang.

**Hình đề xuất** (thay cột "phép tính", để trang còn dưới trần 30 âm tiết):
- Ma trận mở rộng 2×3: hàng M là $\tfrac34,\ -\tfrac14 \mid 2$; hàng N là $-\tfrac14,\ \tfrac34 \mid 1$.
- Mũi tên cong từ hàng M xuống hàng N, ghi "$+\tfrac13\times$".
- Bên phải là ma trận sau khử: hàng N thành $0,\ \tfrac23 \mid \tfrac53$, ô 0 tô vàng.
- Mũi tên đi lên ghi "thế ngược", mang $v(\mathrm N)=2{,}5$ vào hàng M.

### 2. Chạy tay trên chọn đều, dời luôn nhanh sang "Câu hỏi:" ở 4-09

Ở lượt chạy hiện tại, mỗi hàm con có một phần không chạy: LẬP-HỆ không nhân với $\pi$, GIẢI-TUYẾN-TÍNH không khử, KIỂM-PHẦN-DƯ ra 0. Chọn đều cho mọi dòng của listing một việc thật, và điền ô "?" ngay trong lượt chạy, đúng cao trào của mạch. Số liệu đã kiểm:

- **4-04, LẬP-HỆ.**
  - Hàng M có ba phản hồi:
    - (chậm, về M, +1), trọng số $\tfrac12\cdot1$;
    - (nhanh, về M, +2), trọng số $\tfrac12\cdot\tfrac12$;
    - (nhanh, sang N, +2), trọng số $\tfrac12\cdot\tfrac12$.

    Từ đó $P_{\mathrm M}=(\tfrac34;\tfrac14)$, $r_{\mathrm M}=1{,}5$, tổng hàng 1.
  - Hàng N cho $P_{\mathrm N}=(\tfrac14;\tfrac14)$, $r_{\mathrm N}=-4{,}5$, tổng hàng $\tfrac12$. Cạnh nhanh sang Q đổ vào ô $r$ và không có cột.
  - Giữ nguyên kiểu hình hiện tại: cạnh nối vào ô, có thêm nhãn trọng số $\pi\cdot p$ trên mỗi cạnh.
- **4-05, GIẢI-TUYẾN-TÍNH.**
  - $A=\begin{pmatrix}\tfrac58&-\tfrac18\\-\tfrac18&\tfrac78\end{pmatrix}$.
  - Khử: hàng N cộng $\tfrac15$ hàng M, chọn $\tfrac15$ để $-\tfrac18+\tfrac15\cdot\tfrac58=0$. Được $\tfrac{17}{20}v(\mathrm N)=-4{,}2$, nên $v(\mathrm N)=-\tfrac{84}{17}$.
  - Thế ngược: $\tfrac58v(\mathrm M)=1{,}5-\tfrac{10{,}5}{17}$, nên $v(\mathrm M)=\tfrac{24}{17}$.
- **4-05, KIỂM-PHẦN-DƯ với số đã làm tròn.**
  - Lấy $v\approx(1{,}41;\,-4{,}94)$. Hàng M lệch $-0{,}00125$, hàng N lệch $+0{,}00125$, nên $e=0{,}00125$.
  - Với $\eta=10^{-3}$ thì ngưỡng là $\eta\cdot\max(1;4{,}5)=0{,}0045$: qua.

  Sinh viên thấy phần dư khác 0 và thấy phép so với ngưỡng.
- **4-06, TÍNH-Q.**
  - $q(\mathrm M,\cdot)=(\tfrac{29}{17};\tfrac{19}{17})$, $q(\mathrm N,\cdot)=(\tfrac{2}{17};-10)$.
  - Thêm cột "trung bình theo $\pi$ của $q$", ra đúng $v$: $\tfrac{24}{17}$ và $-\tfrac{84}{17}$. Đây là phép tự kiểm, dùng lại mệnh đề "$v_\pi$ theo $q_\pi$" của mạch 2.
  - Phân số mẫu 17 nặng hơn. Có thể ghi thập phân hai chữ số trong ô bảng; số trong ô không tính âm tiết.
- **4-09, Câu hỏi mới.**
  > Câu hỏi: Luôn nhanh: hàng Nóng của $P$ là gì, có cần khử không?
  >
  > Lời giải: hàng Nóng là $(0;0)$, $r_{\mathrm N}=-10$; $A$ tam giác nên $v(\mathrm N)=-10$ ngay; thế ngược được $v(\mathrm M)=-\tfrac23$, khớp Bài 02.

  Một công thức hiển thị là đủ.

Nếu giữ luôn nhanh thì ít nhất:
- ghi rõ "hàng Nóng đã một ẩn: không cần khử" ở 4-05;
- làm KIỂM-PHẦN-DƯ với $v(\mathrm M)\approx-0{,}667$: hàng Mát lệch $\tfrac34(-0{,}667)+0{,}5=-0{,}00025$.

### 3. Trang hội tụ (L03-4-08): cho đường tính chi phí và chặn sai số

**Hình bậc thang** (thay phần chữ của hàng "Thời gian"):
- Lưới $n\times n$. Các khối vuông lồng nhau tô đậm dần, cỡ $(n-1)^2,\ (n-2)^2,\dots$.
- Nhãn: "bước khử thứ $k$: sửa $(n-k)^2$ ô, mỗi ô một nhân, một trừ". Sửa lại ký hiệu tổng thành $\sum_{k=1}^{n-1}$.
- Cạnh hình có thanh so sánh "giải: $\tfrac23n^3$; nghịch đảo: $2n^3$, gấp ba". Hình này cũng cho 4-07 đường tính chữ "gấp ba".

**Hàng "Sai số":** thay "chỉ làm tròn, nếu đúng $p$" bằng "$\|v-v_\pi\|_\infty\le e/(1-\gamma)$". Dòng lý do: phần dư bằng $(I-\gamma P)(v-v_\pi)$, rồi chuỗi Neumann (mạch 3) chặn bởi $\tfrac1{1-\gamma}$. Đây là vận dụng kết quả của mạch 3, không phải khái niệm mới. Với số ở đề xuất 2: chặn là $0{,}0025$, sai số thật của $v(\mathrm M)$ là $0{,}0018$.

Trang có hình thì trần 40 âm tiết. Cần rút dòng "Dừng" thành "hữu hạn phép tính" cho vừa.

### 4. Làm rõ vì sao có $q$ và nối phép kiểm tổng hàng với lý thuyết (L03-4-02)

- Đầu ra: "$v$; $q$: được hay mất khi đổi hành động đầu".
- Chú thích dòng kiểm tổng hàng: "▷ tổng hàng ≤ 1: điều kiện nghiệm duy nhất (mạch 3)".

### 5. Vẽ phép so sánh $q$ với $v$ (L03-4-06)

**Hình đề xuất:**
- Hai nhóm cột, Mát và Nóng. Mỗi nhóm có cột chậm (viền liền) và cột nhanh (viền đứt).
- Vạch ngang đứt ghi $v(s)$. Cột nào vượt vạch thì tô vàng, kèm nhãn "đổi bước đầu: $+\tfrac43$" (hoặc số tương ứng nếu chạy tay trên chọn đều).

Sửa dòng Diễn giải: "ở Mát, chậm ở bước đầu rồi theo chính sách cũ: giá trị cao hơn". Bỏ kết luận "chưa tốt nhất", để L03-5-01 nói.

### 6. Tinh chỉnh

- **4-07:** nêu một giá trị $\eta$ (ví dụ $10^{-8}$ với số thực 64 bit) và ghi "ngưỡng tương đối theo cỡ thưởng".
- **4-09** (nếu giữ chọn đều ở đây): thêm dòng thế ngược ra $v(\mathrm M)$.
- **4-05:** rút tiêu đề cho gọn một dòng.

---

## Điểm trừ theo tiêu chí

| Mã trang | Tiêu chí | Điểm trừ | Cách sửa |
|---|---|---|---|
| L03-4-01 | Mạch dẫn dắt; Ý đồ của mạch | Lệch trình tự "vấn đề → trực giác": mạch mở bằng ý tưởng, không nhắc ô "?" hay "hệ $n$ ẩn". | Đề xuất 1. |
| L03-4-04 đến L03-4-06 | Hiểu trực quan thuật toán; Mạch dẫn dắt | Chạy tay trên chính sách tất định, $A$ tam giác: không có bước khử, không có trọng số $\pi$, phần dư bằng 0. Trang cũng không nói vì sao chọn chính sách này. | Đề xuất 2. |
| L03-4-03, L03-4-08 | Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán | KIỂM-PHẦN-DƯ không gắn với bảo đảm nào. Chi phí $\tfrac23n^3$ không có ý tưởng chứng minh. | Đề xuất 3. |
| L03-4-08, L03-4-07 | Liên kết ví dụ–toán | $\sum_k2(n-k)^2$ không có miền của $k$ và không có nghĩa của từng thừa số. "Gấp ba" không có đường tính. $\eta$ không có số. | Đề xuất 3 và 6. |
| L03-4-01, L03-4-05, L03-4-06, L03-4-08 | Trực quan hóa | Khử Gauss, phép so sánh $q$ với $v$ và chi phí bậc ba chỉ được viết thành bảng chữ. Chỉ 4-04 có hình. | Đề xuất 1, 3, 5. |
| L03-4-02 | Từ lý thuyết đến thuật toán | Phép kiểm tổng hàng và việc trả $q$ không gắn với tính chất hay mục tiêu đã nêu. | Đề xuất 4. |
| L03-4-06 | Mạch dẫn dắt (nhỏ) | "lợi tức" thay cho lợi tức kỳ vọng. "chưa tốt nhất" dựa trên khái niệm của mạch sau. | Đề xuất 5. |

---

## Câu hỏi cho tác giả

1. Trang cài đặt 4-07 ghi tên hàm `np.linalg.solve`. Luật NT-RL-14 cấm "đoạn mã trên trang". Một tên hàm thư viện có tính là đoạn mã không? Tôi không trừ điểm vì chỗ này.
2. Đề xuất 3 thêm hình vào trang "Hội tụ: …", nên trần hạ từ 50 xuống 40 âm tiết. Nếu tác giả muốn giữ cả năm hàng bảng nguyên văn lẫn hình, trang sẽ vượt trần. Tác giả muốn rút hàng nào ("Dừng" hay "Bộ nhớ")? Điểm trừ tương ứng vẫn sửa được trong luật bằng cách rút chữ, nên đã tính vào điểm.
3. $\eta$ đang dùng cho hai việc: dung sai tổng hàng và ngưỡng phần dư. Tác giả có muốn tách thành hai tham số không? Đây là lựa chọn thiết kế, không phải điểm trừ.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy vì sao cần (ô "?", hệ $n$ ẩn), nhưng phải nhớ lại L03-1-05 và L03-3-08 vì trang mở mạch 4-01 không nêu vấn đề. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: kể được các bước và lý do (nghiệm duy nhất là $v_\pi$), nhưng lượt chạy tay 4-05 không cho thấy bước khử, và công dụng của KIỂM-PHẦN-DƯ chỉ có dưới dạng công thức. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: các trang đúng vòng rút gọn, nhưng còn hai chỗ chuyển thiếu lý do: mở mạch không có vấn đề, và không nói vì sao chạy tay trên luôn nhanh. |
| Trực quan hóa | 7,5 | Giữa mốc 7 và 8: hình 4-04 mang ý chính của LẬP-HỆ, còn khử Gauss, so sánh $q$ với $v$ và chi phí đều viết bằng chữ. |
| Liên kết ví dụ–toán | 8 | Mốc 8: LẬP-HỆ và TÍNH-Q có dòng thay số đầy đủ; còn công thức chi phí ở 4-08 và ngưỡng $\eta$ chưa có nghĩa hay số trên trang. |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa mốc 7 và 8: tính đúng dẫn về định lý ở mạch 3, nhưng chi phí $\tfrac23n^3$ và ý nghĩa của phần dư thiếu cả trực giác lẫn ý tưởng chứng minh. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: GIẢI-TUYẾN-TÍNH và TÍNH-Q gắn với tính chất của mạch 2–3; phép kiểm tổng hàng và ngưỡng phần dư ở 4-02, 4-03 chưa gắn với tính chất nào. |
