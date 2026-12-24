# Nhận xét của Claude CLI (thay Codex): mạch 5 "Thứ tự giữa các chính sách và giá trị tối ưu", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html` tại `2467396`; 7 trang (L03-5-00, L03-5-01, L03-5-02, L03-5-03, L03-5-04, L03-5-05, L03-5-06).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach5-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 9,0; Hiểu trực quan thuật toán 9,0; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,43).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Thứ tự giữa các chính sách và giá trị tối ưu" (mạch 5) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html#/5

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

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
# Nhận xét mạch 5 (vòng 3): "Thứ tự giữa các chính sách và giá trị tối ưu" (L03-5-00 … L03-5-06)

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Mạch 4 cho ĐÁNH-GIÁ-GIẢI-HỆ, tính được giá trị của bất kỳ chính sách nào, kể cả chọn đều. Câu hỏi tiếp theo là chính sách nào tốt nhất (L03-5-01). Có hai chỗ khó. Thứ nhất, giá trị là một vector, nên có cặp mà mỗi bên hơn ở một trạng thái: π2 hơn chọn đều ở Mát nhưng kém ở Nóng. Thứ hai, π1 không kém năm chính sách trong bảng, nhưng ngoài bảng còn vô số chính sách ngẫu nhiên, không thể giải hệ cho từng cái.

Mạch đi qua các trang sau:
- **L03-5-02:** chuyển sang γ = 0, vì khi đó giá trị chỉ là thưởng một bước và tính tay được cho mọi chính sách.
- **L03-5-03:** định nghĩa thứ tự theo từng trạng thái xuất phát. Đó là thứ tự bộ phận.
- **L03-5-04:** dựng mức trần $v_*$ cho mọi chính sách.
- **L03-5-05:** gọi chính sách chạm mức trần ở mọi trạng thái là tối ưu.
- **L03-5-06:** dừng ở chỗ: khi γ > 0, lý lẽ "trung bình ≤ lớn nhất" còn cần giá trị của trạng thái kế.

Không có chỗ nào phải ghi "không rút ra được từ trang chiếu". Còn hai chỗ sinh viên phải tự ghép:
- **Câu hỏi ở γ = ½ của L03-5-01 còn mở hay đã xong.** Không trang nào nói thẳng câu hỏi "π1 có không kém vô số chính sách ngẫu nhiên không" vẫn còn mở. Sinh viên phải tự ghép Lưu ý ở L03-5-05 với dòng cuối L03-5-06.
- **Thứ tự ≥ ở L03-5-03 dùng vào đâu.** Định nghĩa $v_*$ (L03-5-04) và $\pi_*$ (L03-5-05) đều không nhắc lại dấu ≥. Không chữ hay hình nào nói "$\pi_*$ là chính sách ≥ mọi chính sách", tức phần tử lớn nhất của một thứ tự vốn chỉ là bộ phận.

### 2. Các phương pháp xuất hiện

Mạch không có thuật toán mới. Nó dùng lại ĐÁNH-GIÁ-GIẢI-HỆ ở L03-5-01 và có ba thao tác.

**(a) So hai chính sách theo từng trạng thái (L03-5-01, L03-5-03)**
- **Ý tưởng:** π không kém π′ khi xuất phát ở đâu π cũng không kém.
- **Cách làm:**
  - tính hai vector giá trị;
  - so số ở Mát, rồi so số ở Nóng;
  - nếu π không kém ở cả hai thì π ≥ π′;
  - nếu mỗi bên hơn một chỗ thì hai chính sách không so sánh được.
- **Trên hình:** điểm của π phải nằm trong góc trên–phải của điểm π′.
- **Vì sao giải được vấn đề:** cho một quy ước rõ ràng khi giá trị là vector. Hình góc phần tư cho thấy ngay cặp luôn chậm – luôn nhanh không so sánh được, còn π1 nằm trong cả hai góc.
- **Khác mạch trước:** mạch 4 tính từng vector riêng; ở đây đặt các vector cạnh nhau để so.

**(b) Ghép hành động tốt hơn ở từng trạng thái (L03-5-02, L03-5-05)**
- **Ý tưởng:** khi γ = 0, giá trị ở mỗi trạng thái chỉ phụ thuộc hành động chọn ở trạng thái đó, nên có thể chọn riêng từng chỗ.
- **Cách làm:**
  - ở Mát, nhanh (2) hơn chậm (1);
  - ở Nóng, chậm (1) hơn nhanh (−10);
  - ghép lại được π1 = (2; 1).
- **Trên hình L03-5-05:**
  - từ luôn chậm, đổi Mát sang nhanh thì đi ngang tới ngôi sao;
  - từ luôn nhanh, đổi Nóng sang chậm thì đi dọc tới ngôi sao.
- **Vì sao giải được vấn đề:** cho một ứng viên tốt nhất mà không phải thử từng chính sách.
- **Khác (a):** (a) chỉ xét các chính sách cho sẵn, còn (b) dựng ra một chính sách mới.
- **Giới hạn:** Lưu ý ở L03-5-05 nói rằng khi γ > 0, hành động tốt còn tùy trạng thái kế, nên không ghép riêng từng chỗ được nữa.

**(c) Chặn trên rồi đạt cận (L03-5-04)**
- **Ý tưởng:** khi γ = 0, giá trị là trung bình các thưởng theo xác suất chọn, nên không vượt thưởng lớn nhất.
- **Cách làm:**
  - với γ = 0 thì $q_\pi = r$;
  - giá trị ở Mát là trung bình có trọng số của 1 và 2, nên không quá 2; ở Nóng không quá 1;
  - π1 chạm cả hai cận, nên $v_* = (2;1)$.
- **Vì sao giải được vấn đề:** phủ được vô số chính sách ngẫu nhiên bằng một bất đẳng thức, không phải liệt kê.
- **Khác (b):** (b) dựng ứng viên; (c) chứng minh không chính sách nào vượt được ứng viên đó.

### 3. Các công thức chính

- **$v_{\pi_{\mathrm{ch}}}=(r(\mathrm M,\mathrm{ch});\,r(\mathrm N,\mathrm{ch}))=(1;1)$ và hai dòng cùng dạng (L03-5-02).** Mỗi tọa độ là thưởng một bước của hành động mà chính sách chọn ở trạng thái đó. Dòng π1 lấy "nh" ở Mát và "ch" ở Nóng, tức là phép ghép. Kể lại được đủ.
- **π ≥ π′ ⇔ $v_\pi(s)\ge v_{\pi'}(s)$ ở mọi trạng thái xuất phát (L03-5-03).** Vế phải so từng tọa độ, và "mọi trạng thái xuất phát" là lý do so theo từng chỗ. Kể lại được đủ.
- **$v_\pi(s)=\sum_a\pi(a\mid s)\,r(s,a)\le\max_a r(s,a)$ (L03-5-04).**
  - $\pi(a\mid s)$ là trọng số chọn hành động; $r(s,a)$ là thưởng một bước.
  - Dấu ≤ có lời ở dòng Trực quan: "trung bình không vượt lớn nhất".
  - Dòng thay số ở Mát: $\pi(\mathrm{ch}\mid\mathrm M)\cdot1+\pi(\mathrm{nh}\mid\mathrm M)\cdot2\le2$.
  - Chỗ phải ghép: vế giữa có được vì $v_\pi=\sum_a\pi\,q_\pi$ (L03-2-06) cộng với "$q_\pi=r$". Trang chỉ ghi "$q_\pi=r$" ở dòng chữ, không đặt vào chuỗi đẳng thức.
- **$v_*(s)=\sup_{\pi\in\Pi}v_\pi(s)$, $q_*(s,a)=\sup_{\pi\in\Pi}q_\pi(s,a)$ (L03-5-04).**
  - Π: mọi chính sách, kể cả ngẫu nhiên. sup: cận trên đúng, lấy riêng ở từng trạng thái. $q_*$: hành động đầu được ấn định.
  - Bảng "$q_*=r$" có cột $v_*$ = (2; 1) và tô ô lớn nhất mỗi hàng.
  - "π1 đạt cận" cho biết sup ở đây là cực đại. Kể lại được đủ.
- **$v_{\pi_*}=v_*$ ở mọi trạng thái (L03-5-05).** $\pi_*$ phải nằm đúng ngôi sao. Kể lại được đủ.
- **$v_*\ge(\max\{3,2\};\max\{0,2\})=(3;2)$ (L03-5-06).** $v_*$ lấy sup riêng ở từng trạng thái, nên không nhỏ hơn số lớn hơn ở từng tọa độ. Kể lại được đủ.

---

## Đối chiếu với nhận xét lần trước

| Trang | Đề xuất lần trước | Đã làm? | Đánh giá |
|---|---|---|---|
| 5-01 | Câu cuối "π1 không kém cả năm hàng; còn vô số chính sách ngẫu nhiên" | Có | Tốt. Hàng π1 in đậm nay có lý do, và câu này đặt đúng câu hỏi mà L03-6-01 hỏi lại. Tinh chỉnh: "cả năm" gồm cả chính π1. |
| 5-02 | Đổi tiêu đề sang "ghép hành động tốt hơn ở từng trạng thái" | Có | Trang không còn lặp ý của 5-01. |
| 5-02 | Dòng "tính tay được cả chính sách ngẫu nhiên" | Có | Lý do đổi γ nay có trên trang. Đây là sửa quan trọng nhất của vòng này. Còn thiếu: trong mạch chưa có một chính sách ngẫu nhiên nào được tính ra số, nên lời hứa này chưa được thực hiện. |
| 5-02 | Bỏ dòng "π_nh hơn ở Mát…" | Có | Nhãn "nh > ch", "ch > nh" trên hình đã đủ. |
| 5-02 | Thêm "ghép" dưới cột π1 | Có | Hình đọc được một mình. |
| 5-03 | Dấu gãy trên vùng gạch chéo | Có | Đúng (thấy rõ trên ảnh). |
| 5-03 | "Ý nghĩa: không kém dù xuất phát ở đâu" | Viết khác | Gộp vào định nghĩa ("ở mọi trạng thái xuất phát"). Đủ ý, không tốn thêm dòng. |
| 5-04 | Lời cho dấu ≤ | Viết khác | Dòng Trực quan nói bằng chữ trước công thức. Tốt hơn underbrace. |
| 5-04 | Đường ra bảng $q_*$ ($q_\pi=r$) | Có | Ghi cả ở dòng Trực quan lẫn đầu bảng "$q_*=r$". |
| 5-04 | Rút gọn dòng Định nghĩa | Có | |
| 5-04 | Cột $v_*$ trong bảng, câu "π1 đạt cận" | Có | Bảng tự cho thấy $v_*=\max_a q_*$, tức báo trước L03-6-07. |
| 5-04 | Underbrace "chọn đều: 1,5" | Chưa | Xem đề xuất dưới. |
| 5-05 | Rút nhãn thành "trung bình hai thưởng" | Có | Hết vượt trần, nhưng mất vế "mỗi tọa độ". Nhãn nay đứng lơ lửng bên phải hình chữ nhật. |
| 5-05 | Bỏ vế "ghép từng trạng thái là đủ" | Có | |
| 5-05 | "$\pi_*$ vẫn tồn tại (Szepesvári, 2010)" | Có | Đúng ranh giới: dẫn nguồn, không chứng minh. |
| 5-06 | Nhãn phương án khớp "Lời giải: C" | **Chưa** (vòng thứ hai) | Mặt trang vẫn ghi "a. b. c.", còn lời giải ghi "C". |
| 5-06 | Công thức $v_*\ge(\max\{3,2\};\max\{0,2\})$ | Có | |
| 5-06 | Dòng cuối dùng chữ "cận" thay "chặn" | Viết khác | "γ > 0: 'trung bình ≤ lớn nhất' cần cả giá trị kế". Tốt hơn đề xuất, vì gọi đúng tên công cụ và nói vì sao nó hỏng. |
| Điểm trừ dẫn dắt 1 | Lý do đổi γ ½ → 0 | Đã sửa | |
| Điểm trừ dẫn dắt 2 | Nối 5-03 → 5-04 | Một phần | Dòng Trực quan có lời. Nhưng mục tiêu "phủ vô số chính sách" chưa được nhắc lại ngay tại 5-04, và thứ tự ≥ không được dùng lại ở 5-04, 5-05. |

Tóm lại: gần như mọi đề xuất đã được làm, nhiều chỗ làm tốt hơn đề xuất (5-04 Trực quan, dòng cuối 5-06). Còn lại ba việc: một lỗi nhãn chưa sửa (5-06), một nhãn hình mất ngữ cảnh (5-05), và lời hứa "tính tay được cả chính sách ngẫu nhiên" chưa có một con số nào.

---

## Kiểm trình tự NT-RL-14

### Cả bài (chỉ chấm mạch 5)

| Bước | Vị trí | Nhận xét |
|---|---|---|
| 1. Bài toán, giới hạn của Bài 02 | L03-1-05 (ô "?" của chọn đều), L03-1-09 (Kết luận: chuỗi cần thưởng kỳ vọng không đổi) | Đạt |
| 2. Ví dụ chung xe đua | L03-1-06, theo CS188 | Đạt |
| 3. Ứng dụng có nguồn | L03-1-08: Szepesvári (2010), Bertsekas (2020) | Đạt |
| 4. Tính chất | Mạch 2 (Bellman kỳ vọng), mạch 3 (dạng ma trận, nghiệm duy nhất khi γ < 1) | Đạt |
| 5. Ý tưởng kèm một bước tính tay | L03-4-01 | Đạt |
| 6. Listing chia hàm con | L03-4-02, L03-4-03 | Đạt |
| 7. Chạy tay hiện dần | L03-4-04 … L03-4-06 | Đạt |
| 8. Cài đặt, không mã | L03-4-07 | Đạt |
| 9. Hội tụ | L03-4-08 | Đạt |
| 10. Bài tập; bài tổng hợp có lời giải | L03-4-10; L03-6-12, L03-6-13 ở cuối mạch nội dung cuối | Đạt |

Các yêu cầu khác:
- **"Câu hỏi:" ở mỗi mạch nội dung:** L03-2-10, 3-08, 4-09, 5-06, 6-10. Đạt.
- **Ranh giới với Bài 02:** mạch 5 dùng $v_\pi$, $q_\pi$ (nhắc ở L03-1-02) và $r(s,a)$ (L03-2-05), không định nghĩa lại. Đạt.
- **Giả thiết:** γ = 0 và γ = ½ đều nằm trong [0, 1); MDP hữu hạn. Sự tồn tại của $\pi_*$ (L03-5-05) và của nghiệm phương trình tối ưu (L03-6-05) chỉ dẫn nguồn. Đạt.
- **Nhắc nhỏ:** L03-5-04 ghi "Π: mọi chính sách", còn L03-1-02 và L03-7-03 ghi "dừng". Nên thêm chữ "dừng" ở 5-04.
- **Trần deck:** 69 trang giảng, 7 mạch. Các đề xuất dưới đây không thêm trang.

### Trình tự khái niệm của mạch 5

| Bước | Trang | Đánh giá |
|---|---|---|
| Vấn đề | 5-01 | Đạt: hai chỗ khó (vector; vô số chính sách ngẫu nhiên) |
| Trực giác, ví dụ có số | 5-02 | Đạt; lý do đổi γ nay có trên trang |
| Phát biểu thứ tự, vận dụng trên hình | 5-03 | Đạt |
| $v_*$, $q_*$: trực giác → phát biểu → vận dụng | 5-04 | Đạt về thứ tự. **Lệch nhẹ:** mục tiêu "phủ vô số chính sách" của 5-01 không được nhắc ngay tại chỗ |
| $\pi_*$: hình → phát biểu | 5-05 | Đạt về thứ tự. **Lệch nhẹ:** định nghĩa không nối với thứ tự ≥ của 5-03 |
| Kiểm tra | 5-06 | Đạt; nhãn phương án lệch lời giải |

---

## Kiểm mật độ (ước theo luật đếm; nên chạy `deck_lint.py` để xác nhận)

| Trang | Loại | Ước âm tiết | Trần | Ký hiệu nội dòng | Ghi chú |
|---|---|---|---|---|---|
| 5-01 | nội dung | ≈ 26 ngoài bảng; ≈ 46–50 nếu tính chữ và ký hiệu trong ô | 40 | 3 ngoài bảng, 7 trong bảng | Vòng thứ ba chưa rõ lint đếm chữ trong ô thế nào; cần xác nhận |
| 5-02 | có hình | ≈ 16 | 30 | 1 | Còn chỗ |
| 5-03 | có hình | ≈ 28 | 30 | 4 | Sát trần |
| 5-04 | nội dung | ≈ 37 ngoài bảng; ≈ 43 nếu tính chữ trong bảng | 40 | **5** (γ = 0, $q_\pi=r$, Π, $q_*$, π1) | **Vượt trần 4 ký hiệu nội dòng**; âm tiết có thể vượt |
| 5-05 | có hình | ≈ 28–30 | 30 | 4 | Sát trần; nhãn hình đều ≤ 5 âm tiết |
| 5-06 | nội dung | ≈ 39 | 40 | 3 | Sát trần |

---

## Nhận xét và đề xuất theo trang

Mọi đề xuất sửa trong 7 trang hiện có, không thêm trang.

### L03-5-01: Bài toán
- Trang đã làm đúng vai trò "vấn đề". Giữ nguyên.
- Tinh chỉnh, chỉ làm nếu lint còn chỗ: "π1 không kém bốn chính sách kia". Câu hiện tại "cả năm" gồm cả chính π1.

### L03-5-02: Ví dụ γ = 0
- **Cho lời hứa "tính tay được cả chính sách ngẫu nhiên" một con số.** Thêm cột thứ tư "chọn đều π_deu" vào mỗi nhóm của biểu đồ, viền chấm, để khác ba kiểu viền hiện có.
  - Nhóm Mát: cột cao 1,5, nằm giữa 1 và 2, dưới vạch "cao nhất".
  - Nhóm Nóng: cột −4,5, cắt bằng dấu gãy trục như cột −10, nằm dưới vạch "cao nhất" ở mức 1.
  - Số 1,5 và −4,5 sinh viên đã gặp ở L03-1-09 ("chọn đều, một bước: Mát 1,5, Nóng −4,5"), nên đây chỉ là dùng lại số cũ.
  - Nhãn cột ≤ 5 âm tiết nên không tốn âm tiết.
- Lợi ích: một chính sách ngẫu nhiên hiện ra thật trên hình. Hình cũng cho thấy trước ý "trung bình không vượt lớn nhất" của 5-04: cột chọn đều luôn nằm giữa hai cột tất định.

### L03-5-03: Định nghĩa thứ tự
- Hình và định nghĩa đã tốt. Không cần sửa.

### L03-5-04: Giá trị tối ưu
- **Đưa "$q_\pi=r$" vào chuỗi đẳng thức hiển thị**, để vừa trần 4 ký hiệu nội dòng và lộ ra bước suy luận:
  $v_\pi(s)=\sum_a\pi(a\mid s)\,q_\pi(s,a)\overset{\gamma=0}{=}\sum_a\pi(a\mid s)\,r(s,a)\le\max_a r(s,a)$.
  - Dòng Trực quan còn "γ = 0: trung bình không vượt cực đại."
  - Chuỗi này nối thẳng với L03-2-06 ($v$ theo $q$), sinh viên không phải tự ghép.
- **Dòng Mát:** thêm underbrace dưới vế trái, "chọn đều: ½·1 + ½·2 = 1,5". Đây là đường tính cho cột mới ở 5-02. Chữ trong công thức hiển thị không tính âm tiết.
- **Nhắc lại mục tiêu tại chỗ:** underbrace dưới $\pi\in\Pi$ trong định nghĩa ghi "kể cả vô số chính sách ngẫu nhiên". Hoặc đổi dòng định nghĩa thành "Π: mọi chính sách dừng, kể cả ngẫu nhiên". Thêm chữ "dừng" cũng làm khớp L03-1-02 và L03-7-03.
- **Thống nhất thuật ngữ:** đổi "lớn nhất" thành "cực đại", như ở L03-6-02 ("cực đại theo a"), L03-6-06 ("(2) trung bình ≤ cực đại") và L03-7-01. Số âm tiết giữ nguyên, và sinh viên gặp lại đúng cụm chữ này khi học chứng nhận tối ưu.

### L03-5-05: Chính sách tối ưu
- **Nối định nghĩa với thứ tự của 5-03:** đổi nhãn "mọi chính sách" thành "mọi chính sách ≤ π1" (≤ 5 âm tiết, không tính). Hình khi đó nói thẳng: thứ tự chỉ là bộ phận, nhưng π1 lớn hơn hoặc bằng mọi điểm. Nhãn này cũng cùng mẫu với L03-6-08 ("mọi điểm ≤ π1"), nên khi sang mạch 6 sinh viên thấy cùng một hình ở γ = ½.
- **Cho nhãn "trung bình hai thưởng" một chỗ bám:**
  - ghi "chậm" ở vạch v(M) = 1 và "nhanh" ở vạch v(M) = 2 trên trục ngang;
  - ghi "chậm" ở vạch v(N) = 1 và "nhanh" ở vạch v(N) = −10 trên trục đứng;
  - đặt "trung bình hai thưởng" ngay trong hình chữ nhật, dưới "mọi chính sách", hoặc kẻ một đường dẫn tới cạnh hình chữ nhật.
  - Như vậy hình đọc được mà không cần nhìn lại bảng ở 5-04: mỗi tọa độ nằm giữa thưởng của chậm và thưởng của nhanh.

### L03-5-06: Câu hỏi
- **Sửa nhãn (vòng thứ hai).** Đổi kiểu danh sách sang chữ hoa "A. B. C.", hoặc sửa lời giải thành "c". L03-2-10 dùng "(A) (B) (C)", nên chữ hoa thống nhất hơn với cả bài.
- Đổi "lớn nhất" thành "cực đại" ở dòng cuối, như 5-04.
- Tinh chỉnh, chỉ làm nếu lint còn chỗ: lời giải chưa bác thẳng lý do của phương án B ("tổng lớn hơn"). Có thể viết "C: mỗi bên hơn ở một trạng thái xuất phát". Thêm 2 âm tiết, và lời giải dẫn về đúng chữ của định nghĩa ở 5-03.

---

## Điểm trừ của "Mạch dẫn dắt"

1. **L03-5-03 → L03-5-04 → L03-5-05:** thứ tự ≥ vừa định nghĩa không được dùng lại khi định nghĩa $v_*$ và $\pi_*$. Sinh viên không thấy "tối ưu" chính là "≥ mọi chính sách". Sửa bằng nhãn "mọi chính sách ≤ π1" ở 5-05.
2. **L03-5-04:** mục tiêu "phủ vô số chính sách ngẫu nhiên" của 5-01 không được nhắc tại chỗ dựng cận. Sửa bằng underbrace dưới $\pi\in\Pi$ (không tốn âm tiết).

Hai điểm trừ của vòng trước (lý do đổi γ; tiêu đề 5-02 lặp ý 5-01) đã được sửa.

## Câu hỏi cho tác giả

1. **TB25, "một cách tham số hóa":** mạch 5 dùng γ = 0 cho bốn trang (5-02 … 5-05); bài còn dùng γ = 1 ở L03-3-07 và "mỗi thưởng trừ 13" ở L03-6-10. Đổi γ trên cùng ví dụ có được coi là vẫn một cách tham số hóa không? Nếu không, mạch phải dựng lại ở γ = ½ và mất $v_*$ tính tay được. Không trừ điểm vì việc này.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 9 | Mốc 9: 5-01 nêu vấn đề và hai chỗ khó, 5-02 nêu lý do đổi γ, 5-06 nêu chỗ dừng; mục 1 kể lại được từ mặt trang, chỉ còn tinh chỉnh (câu hỏi ở γ = ½ còn mở chưa nói thẳng). |
| Hiểu trực quan thuật toán | 9 | Mốc 9: so theo từng trạng thái, ghép và chặn rồi đạt cận đều kể được ý tưởng, các bước bằng lời và lý do từ 5-02 … 5-05; mục 2 làm được đủ. |
| Mạch dẫn dắt | 8,5 | Mốc 8 (+0,5): trình tự vấn đề → trực giác → phát biểu → kiểm tra đã đúng và chỗ đổi γ có lý do, nhưng thứ tự ≥ của 5-03 không được dùng lại ở 5-04, 5-05. |
| Trực quan hóa | 8,5 | Mốc 8 (+0,5): thứ tự bộ phận, phép ghép và tập mọi chính sách đều được vẽ, nhưng nhãn "trung bình hai thưởng" ở 5-05 phải đọc kèm bảng 5-04, và chưa hình nào vẽ một chính sách ngẫu nhiên cụ thể. |
| Liên kết ví dụ–toán | 9 | Mốc 9: mỗi công thức (5-02, 5-04, 5-05, 5-06) có nghĩa từng thành phần và dòng thay số trên ví dụ; mục 3 làm được đủ; thêm số 1,5 của chọn đều chỉ là tinh chỉnh. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: thứ tự bộ phận có phản ví dụ trên hình, $v_*=(2;1)$ có trực giác (vạch "cao nhất") và dòng chứng minh (trung bình ≤ lớn nhất, π1 đạt cận), sự tồn tại khi γ > 0 dẫn nguồn đúng ranh giới. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8 (+0,5): bảng $q_*$ tô ô cực đại và dòng cuối 5-06 mở sang chứng nhận tối ưu, nhưng "trung bình ≤ lớn nhất" ở đây và "trung bình ≤ cực đại" ở L03-6-06, L03-7-01 là hai cụm chữ khác nhau, làm đứt sợi nối. |
