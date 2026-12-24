# Nhận xét của Claude CLI (thay Codex): mạch 5 "Thứ tự giữa các chính sách và giá trị tối ưu", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html` tại `2467396` cộng thay đổi chưa commit; 7 trang (L03-5-00, L03-5-01, L03-5-02, L03-5-03, L03-5-04, L03-5-05, L03-5-06).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach5-2026-12-24-vong3.md`.
- Điểm: Ý đồ của mạch 9,0; Hiểu trực quan thuật toán 9,0; Mạch dẫn dắt 9,0; Trực quan hóa 9,0; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 9,0. Đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,21).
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
Tôi đã đọc xong bảy ảnh trang, `mach.md`, nhận xét lần trước và các mạch khác. Báo cáo đầy đủ ở dưới.

# Nhận xét mạch 5 (vòng 4): "Thứ tự giữa các chính sách và giá trị tối ưu" (L03-5-00 … L03-5-06)

Lưu ý về đầu vào: ảnh L03-5-02 mới hơn `mach.md`. Trên ảnh, mỗi nhóm của biểu đồ đã có cột thứ tư "chọn đều" (Mát 1,5, Nóng −4,5); `mach.md` chưa mô tả cột này. Nhận xét dưới đây đọc theo ảnh.

## Kể lại như sinh viên

### 1. Ý đồ của phần này

- **Bài toán:** mạch 4 tính được giá trị của từng chính sách. Bảng L03-5-01 có năm chính sách ở γ = ½, và câu hỏi mới là chính sách nào tốt nhất.
- **Vì sao khó:** có hai chỗ.
  - Giá trị là một vector, nên có cặp mà mỗi bên hơn ở một trạng thái: π2 hơn chọn đều ở Mát nhưng kém ở Nóng.
  - π1 không kém năm hàng trong bảng, nhưng còn vô số chính sách ngẫu nhiên, không thể giải hệ cho từng cái.
- **Đường đi của mạch:**
  - L03-5-02: hạ γ xuống 0. Khi đó giá trị là thưởng một bước và tính tay được cho mọi chính sách, kể cả chọn đều (cột 1,5 và −4,5).
  - L03-5-03: định nghĩa "π ≥ π′" là không kém ở mọi trạng thái xuất phát. Quan hệ này chỉ là thứ tự bộ phận.
  - L03-5-04: dựng mức trần $v_*$ riêng cho từng trạng thái. Trung bình không vượt cực đại, nên mọi chính sách nằm dưới trần, và π1 chạm trần.
  - L03-5-05: chính sách tối ưu là chính sách ≥ mọi chính sách, tức nằm đúng góc trần. Ở γ = 0 đó là π1.
  - L03-5-06: kiểm tra, rồi chỉ chỗ dừng: khi γ > 0, lý lẽ "trung bình ≤ cực đại" còn cần giá trị kế.

Không có chỗ nào phải ghi "không rút ra được từ trang chiếu". Còn một chỗ sinh viên phải tự ghép: câu hỏi đặt ở γ = ½ (L03-5-01) vẫn còn mở khi hết mạch. Điều này chỉ suy ra được khi đọc Lưu ý ở L03-5-05 cùng dòng cuối L03-5-06; không trang nào nói thẳng.

### 2. Các phương pháp xuất hiện

Mạch không có thuật toán mới. Nó dùng lại ĐÁNH-GIÁ-GIẢI-HỆ (L03-5-01) và có ba thao tác.

**(a) So hai chính sách theo từng trạng thái (L03-5-01, L03-5-03)**
- **Ý tưởng:** π không kém π′ khi xuất phát ở đâu π cũng không kém.
- **Cách làm:**
  - đặt hai vector giá trị cạnh nhau;
  - so số ở Mát, rồi so số ở Nóng;
  - không kém ở cả hai chỗ thì π ≥ π′;
  - mỗi bên hơn một chỗ thì hai chính sách không so sánh được.
- **Trên hình L03-5-03:** điểm của π phải nằm trong góc trên–phải của điểm π′.
- **Vì sao giải được vấn đề:** cho một quy tắc rõ ràng khi giá trị là vector.
- **Khác mạch trước:** mạch 4 tính từng vector riêng; ở đây các vector được so với nhau.

**(b) Ghép hành động tốt hơn ở từng trạng thái (L03-5-02, L03-5-05)**
- **Ý tưởng:** khi γ = 0, giá trị ở một trạng thái chỉ phụ thuộc hành động chọn tại đó, nên chọn riêng từng chỗ được.
- **Cách làm:**
  - ở Mát, nhanh (2) hơn chậm (1);
  - ở Nóng, chậm (1) hơn nhanh (−10);
  - ghép lại được π1 = (2; 1).
- **Trên hình L03-5-05:** từ luôn chậm, đổi Mát sang nhanh thì đi ngang tới ngôi sao; từ luôn nhanh, đổi Nóng sang chậm thì đi dọc tới ngôi sao.
- **Vì sao giải được vấn đề:** có ngay một ứng viên tốt nhất mà không phải thử từng chính sách.
- **Khác (a):** (a) so các chính sách cho sẵn; (b) dựng ra một chính sách mới.

**(c) Chặn trên rồi đạt cận (L03-5-04, L03-5-05)**
- **Ý tưởng:** khi γ = 0, giá trị là trung bình các thưởng theo xác suất chọn, nên không vượt thưởng cực đại.
- **Cách làm:**
  - ở Mát, mọi chính sách cho trung bình của 1 và 2, nên không quá 2;
  - ở Nóng, không quá 1;
  - π1 chạm cả hai mức, nên $v_*=(2;1)$.
- **Trên hình L03-5-05:** cả hình chữ nhật "mọi chính sách ≤ π1" nằm dưới–trái ngôi sao. Mỗi cạnh có nhãn chậm/nhanh, nên thấy được mỗi tọa độ nằm giữa thưởng của chậm và thưởng của nhanh. Cột chọn đều (1,5) ở L03-5-02 nằm giữa hai cột tất định là một trường hợp cụ thể.
- **Vì sao giải được vấn đề:** phủ vô số chính sách ngẫu nhiên bằng một bất đẳng thức, không phải liệt kê.
- **Khác (b):** (b) dựng ứng viên; (c) chứng tỏ không chính sách nào vượt được ứng viên đó.

### 3. Các công thức chính

- **$v_{\pi_{\mathrm{ch}}}=(r(\mathrm M,\mathrm{ch});r(\mathrm N,\mathrm{ch}))=(1;1)$ và hai dòng cùng dạng (L03-5-02).** Mỗi tọa độ là thưởng một bước của hành động chính sách chọn ở trạng thái đó. Dòng π1 lấy "nh" ở Mát và "ch" ở Nóng, tức là phép ghép. Kể lại được đủ.
  - Riêng hai số 1,5 và −4,5 của cột chọn đều không có đường tính trên trang này. Sinh viên đã gặp chúng ở L03-1-09, L03-3-03 và L03-4-09, nên đây là số nhớ lại, không phải số phải đoán.
- **π ≥ π′ ⇔ $v_\pi(s)\ge v_{\pi'}(s)$ ở mọi trạng thái xuất phát (L03-5-03).** Vế phải so từng tọa độ. Hình góc phần tư cho thấy luôn chậm và luôn nhanh không so sánh được, còn π1 nằm trong cả hai góc. Kể lại được đủ.
- **$v_\pi(s)=\sum_a\pi(a\mid s)\,r(s,a)\le\max_a r(s,a)$ và dòng Mát (L03-5-04).**
  - $\pi(a\mid s)$ là trọng số chọn hành động; $r(s,a)$ là thưởng một bước.
  - Dấu ≤ có lời ở dòng Trực quan: "trung bình không vượt cực đại".
  - Dòng thay số: $\pi(\mathrm{ch}\mid\mathrm M)\cdot1+\pi(\mathrm{nh}\mid\mathrm M)\cdot2\le2$.
  - Chỗ phải tự ghép: vế giữa có được nhờ $v_\pi=\sum_a\pi\,q_\pi$ (L03-2-06) cộng với "$q_\pi=r$". Trang chỉ ghi "$q_\pi=r$" ở dòng chữ, không đặt vào chuỗi đẳng thức.
- **$v_*(s)=\sup_{\pi\in\Pi}v_\pi(s)$, $q_*(s,a)=\sup_{\pi\in\Pi}q_\pi(s,a)$ (L03-5-04).**
  - Π: mọi chính sách, kể cả ngẫu nhiên. sup: cận trên đúng, lấy riêng ở từng trạng thái. $q_*$: hành động đầu được ấn định.
  - Bảng "$q_*=r$" tô ô cực đại mỗi hàng, có cột $v_*=(2;1)$. Câu "π1 đạt cận" cho biết sup ở đây đạt được. Kể lại được đủ.
- **$v_{\pi_*}=v_*$ (L03-5-05).** $\pi_*$ phải nằm đúng ngôi sao, tức "tốt hơn hoặc bằng mọi chính sách". Nhãn "mọi chính sách ≤ π1" nối định nghĩa này với thứ tự ở L03-5-03. Kể lại được đủ.
- **$v_*\ge(\max\{3,2\};\max\{0,2\})=(3;2)$ (L03-5-06).** $v_*$ lấy sup riêng ở từng trạng thái, nên không nhỏ hơn số lớn hơn ở mỗi tọa độ, kể cả khi hai chính sách không so sánh được. Kể lại được đủ.

---

## Đối chiếu với nhận xét lần trước

| Trang | Đề xuất lần trước | Đã làm? | Đánh giá |
|---|---|---|---|
| 5-01 | "π1 không kém bốn chính sách kia" thay "cả năm" | Chưa | Chỉ là tinh chỉnh. |
| 5-02 | Thêm cột chọn đều, viền chấm, Mát 1,5, Nóng −4,5 | **Có** | Sửa tốt nhất của vòng này. Lời hứa "tính tay được cả chính sách ngẫu nhiên" nay có số thật. Cột chọn đều nằm dưới vạch "cao nhất", nên báo trước "trung bình ≤ cực đại" của 5-04. Còn thiếu: dưới cột không có ký hiệu $\pi_{\mathrm{deu}}$ như ba cột kia; trang chưa có đường tính hai số này. |
| 5-03 | Không cần sửa | — | Giữ nguyên. |
| 5-04 | Đưa "$q_\pi=r$" vào chuỗi đẳng thức hiển thị | **Chưa** | Trang vẫn vượt trần 4 ký hiệu nội dòng (xem mục mật độ), và bước $v=\sum\pi q$ vẫn phải tự ghép. |
| 5-04 | Underbrace "chọn đều: 1,5" dưới dòng Mát | Chưa | Nay ít cần hơn vì 5-02 đã có cột. Vẫn có ích làm đường tính cho số 1,5. |
| 5-04 | "Π: mọi chính sách **dừng**, kể cả ngẫu nhiên" | Chưa | Vẫn lệch với L03-1-02 ("chính sách dừng") và L03-7-03 ("Π: dừng, kể cả ngẫu nhiên"). |
| 5-04 | "lớn nhất" → "cực đại" | **Có** | Nay khớp L03-6-06 ("(2) trung bình ≤ cực đại") và L03-7-01. |
| 5-05 | Nhãn "mọi chính sách ≤ π1" | **Có** | Tốt. Thứ tự ≥ của 5-03 nay được dùng lại, và nhãn cùng mẫu với L03-6-08 ("mọi điểm ≤ π1"). |
| 5-05 | Ghi chậm/nhanh trên vạch trục; đặt "trung bình hai thưởng" trong hình chữ nhật | **Có** | Tốt. Hình đọc được một mình: mỗi tọa độ nằm giữa vạch "chậm" và vạch "nhanh". |
| 5-06 | Nhãn phương án khớp "Lời giải: C" | **Chưa (vòng thứ ba)** | Mặt trang vẫn ghi "a. b. c.", lời giải vẫn ghi "C". |
| 5-06 | "lớn nhất" → "cực đại" ở dòng cuối | **Có** | |
| 5-06 | "mỗi bên hơn ở một trạng thái xuất phát" | Chưa | Tinh chỉnh; trang đã sát trần. |
| Điểm trừ dẫn dắt 1 | Thứ tự ≥ không được dùng lại ở 5-04, 5-05 | **Đã sửa** | Bằng nhãn "mọi chính sách ≤ π1". |
| Điểm trừ dẫn dắt 2 | Mục tiêu "phủ vô số chính sách" không nhắc tại 5-04 | Đã sửa theo cách khác | 5-04 không đổi. Nhưng cột chọn đều ở 5-02 và hình chữ nhật "mọi chính sách ≤ π1" ở 5-05 nay làm việc này, nên không còn chỗ chuyển thiếu lý do. |

Tóm lại: các đề xuất về hình (5-02, 5-05) và thuật ngữ đều đã làm, và làm đúng ý. Còn bốn việc chưa làm, đều nhỏ:
- đưa "$q_\pi=r$" vào chuỗi đẳng thức ở 5-04 (đồng thời là cách vừa trần mật độ);
- thêm chữ "dừng" ở 5-04;
- sửa nhãn phương án ở 5-06 (đây là vòng thứ ba);
- thêm ký hiệu $\pi_{\mathrm{deu}}$ dưới cột mới ở 5-02.

---

## Kiểm trình tự NT-RL-14

### Cả bài (chỉ chấm mạch 5)

| Bước | Vị trí | Nhận xét |
|---|---|---|
| 1. Bài toán, giới hạn của Bài 02 | L03-1-05 (ô "?" của chọn đều), L03-1-09 (Kết luận: chuỗi cần thưởng kỳ vọng không đổi) | Đạt |
| 2. Ví dụ chung xe đua | L03-1-06 (theo CS188) | Đạt |
| 3. Ứng dụng có nguồn | L03-1-08: Szepesvári (2010), Bertsekas (2020) | Đạt |
| 4. Tính chất | Mạch 2 (Bellman kỳ vọng); mạch 3 (dạng ma trận, nghiệm duy nhất khi γ < 1) | Đạt |
| 5. Ý tưởng kèm một bước tính tay | L03-4-01 | Đạt |
| 6. Listing chia hàm con | L03-4-02, L03-4-03 | Đạt |
| 7. Chạy tay hiện dần | L03-4-04 … L03-4-06 | Đạt |
| 8. Cài đặt, không mã | L03-4-07 | Đạt |
| 9. Hội tụ | L03-4-08 | Đạt |
| 10. Bài tập; bài tổng hợp có lời giải | L03-4-10; L03-6-12, L03-6-13 ở cuối mạch nội dung cuối | Đạt |

Các yêu cầu khác:
- **"Câu hỏi:" ở mỗi mạch nội dung:** L03-2-10, 3-08, 4-09, 5-06, 6-10. Đạt.
- **Mạch 5 không có trang "Bài tập: …":** đúng luật, vì đây là mạch khái niệm, không phải mạch thuật toán.
- **Ranh giới với Bài 02:** mạch 5 dùng $v_\pi$, $q_\pi$ (nhắc ở L03-1-02) và $r(s,a)$ (L03-2-05), không định nghĩa lại. Đạt.
- **Giả thiết:**
  - γ = 0 và γ = ½ đều nằm trong [0, 1); MDP hữu hạn.
  - Sự tồn tại của $\pi_*$ (L03-5-05) chỉ dẫn nguồn, đúng ranh giới.
  - Tinh chỉnh: "Π" ở 5-04 nên ghi "dừng" cho khớp giả thiết chung.

### Trình tự khái niệm của mạch 5

| Bước | Trang | Đánh giá |
|---|---|---|
| Vấn đề | 5-01 | Đạt: hai chỗ khó (giá trị là vector; vô số chính sách ngẫu nhiên) |
| Trực giác, ví dụ có số | 5-02 | Đạt: lý do đổi γ có trên trang; nay có cả một chính sách ngẫu nhiên |
| Phát biểu thứ tự, vận dụng trên hình | 5-03 | Đạt |
| $v_*$, $q_*$: trực giác → phát biểu → vận dụng (bảng) | 5-04 | Đạt |
| $\pi_*$: hình → phát biểu, nối với ≥ | 5-05 | Đạt |
| Kiểm tra, mở sang mạch sau | 5-06 | Đạt; nhãn phương án lệch lời giải |

Không còn chỗ lệch trình tự.

---

## Kiểm mật độ

Số dưới đây là ước lượng theo luật đếm; nên chạy `deck_lint.py` để xác nhận.

| Trang | Loại | Ước âm tiết | Trần | Ký hiệu nội dòng | Ghi chú |
|---|---|---|---|---|---|
| 5-01 | nội dung | ≈ 27 ngoài bảng; ≈ 40 nếu tính chữ trong ô | 40 | 3 ngoài bảng | Cần lint xác nhận cách đếm chữ trong ô |
| 5-02 | có hình | ≈ 16 | 30 | 1 | Còn chỗ |
| 5-03 | có hình | ≈ 30 | 30 | 4 | Đúng trần |
| 5-04 | nội dung | ≈ 38 ngoài bảng; ≈ 42 nếu tính chữ trong bảng | 40 | **5 ngoài bảng** ($\gamma=0$, $q_\pi=r$, Π, $q_*$, π1); 7 nếu tính đầu bảng | **Vượt trần 4 ký hiệu nội dòng** (vòng thứ hai); âm tiết có thể vượt |
| 5-05 | có hình | ≈ 30 | 30 | 4 | Đúng trần; mọi nhãn hình ≤ 5 âm tiết |
| 5-06 | nội dung | ≈ 38–41 | 40 | 3 | Sát trần; không thêm chữ |

---

## Nhận xét và đề xuất theo trang

Mọi đề xuất đều sửa trong 7 trang hiện có, không thêm trang.

### L03-5-01: Bài toán
- Trang làm đúng vai trò "vấn đề". Giữ nguyên.
- Tinh chỉnh, nếu lint còn chỗ:
  - viết "π1 không kém bốn chính sách kia", vì "cả năm" gồm cả chính π1;
  - hai ô tô vàng (2 của π2, −4,94 của chọn đều) nằm ở hai hàng khác nhau, sinh viên phải tự tìm ô đối chứng. Có thể tô nhạt hai ô thua (1,41 và −10), hoặc nối bốn ô bằng một khung chung quanh hai hàng π2 và $\pi_{\mathrm{deu}}$.

### L03-5-02: Ví dụ γ = 0
- **Ghi $\pi_{\mathrm{deu}}$ dưới nhãn "chọn đều"** ở cả hai nhóm, như ba cột còn lại.
- **Cho hai số 1,5 và −4,5 một đường tính, không tốn trang:** đổi dòng bên phải thành "$\gamma=0$: $v_\pi=r_\pi$, thưởng một bước; tính tay được cả chính sách ngẫu nhiên."
  - $r_\pi$ đã định nghĩa ở L03-3-03 kèm đúng số "½·1 + ½·2 = 1,5", và L03-4-09 đã ra $r_{\mathrm N}=-4{,}5$. Đây chỉ là thay γ = 0 vào dạng ma trận $v_\pi=r_\pi+\gamma P_\pi v_\pi$ đã học ở L03-3-04, không phải phần tử mới.
  - Lợi thêm: lý do "tính tay được" nay có công thức. Ma trận $P_\pi$ biến mất, chỉ còn thưởng một bước.
  - Trang có 1 ký hiệu nội dòng, khoảng 16 âm tiết, nên còn chỗ.

### L03-5-03: Định nghĩa thứ tự
- Hình và định nghĩa đã tốt. Trang đúng trần, không thêm chữ.

### L03-5-04: Giá trị tối ưu
Đây là việc cần làm trước nhất của vòng này. Viết lại trang như sau để vừa trần và lộ bước suy luận:
- **Dòng Trực quan:** "Trực quan. Trung bình không vượt cực đại." Bỏ "γ = 0" và "$q_\pi=r$" khỏi dòng chữ.
- **Công thức hiển thị thứ nhất,** dòng trên:
  $v_\pi(s)=\sum_a\pi(a\mid s)\,q_\pi(s,a)\overset{\gamma=0}{=}\sum_a\pi(a\mid s)\,r(s,a)\le\max_a r(s,a)$.
  Dòng dưới (Mát) giữ nguyên. Nếu muốn có đường tính cho cột 5-02, thêm underbrace dưới vế trái: "chọn đều: 1,5".
  - Chuỗi này nối thẳng với L03-2-06, nên sinh viên không phải tự ghép.
- **Dòng Định nghĩa:** "Π: mọi chính sách dừng, kể cả ngẫu nhiên". Thêm 1 âm tiết, khớp L03-1-02 và L03-7-03.
- **Dòng ghi chú "sup: … · $q_*$: …"** chuyển thành hai underbrace trong công thức hiển thị thứ hai: dưới "sup" ghi "cận trên đúng, từng trạng thái", dưới $(s,a)$ của $q_*$ ghi "a đầu ấn định". Chữ trong công thức hiển thị không tính âm tiết.
- **Kết quả:**
  - ký hiệu nội dòng còn Π, π1, cùng $q_*=r$ và $v_*$ ở đầu bảng, tổng 4;
  - âm tiết còn khoảng 26;
  - số công thức hiển thị vẫn là 2.

### L03-5-05: Chính sách tối ưu
- Hình đã đạt: đọc được một mình, nối thứ tự ≥ với định nghĩa tối ưu. Trang đúng trần, không thêm chữ.
- **Tinh chỉnh hình (không tốn âm tiết):** chấm thêm điểm chọn đều (1,5; −4,5), vòng tròn rỗng, nhãn "chọn đều", có mũi tên mảnh tới ngôi sao.
  - Muốn vậy phải dời gãy trục đứng xuống giữa −5 và −9, để mức −4,5 hiện trên trục.
  - Điểm này nối cột mới ở 5-02 với hình chữ nhật: một chính sách ngẫu nhiên cụ thể nằm trong vùng "≤ π1".
  - Hình cũng báo trước L03-6-08, nơi chọn đều ở tâm hình vuông có mũi tên "≤ π1" tới ngôi sao, nên sinh viên gặp lại đúng hình ảnh ở γ = ½.

### L03-5-06: Câu hỏi
- **Sửa nhãn (vòng thứ ba).** Đổi kiểu danh sách sang "(A) (B) (C)", cho thống nhất với L03-2-10, hoặc sửa lời giải thành "c". Đổi này không thêm âm tiết.
- Không thêm chữ, vì trang sát trần.
- Nếu muốn nói rõ câu hỏi ở γ = ½ còn mở: đổi dòng cuối thành "γ > 0: 'trung bình ≤ cực đại' cần cả giá trị kế; π1 ở γ = ½ chưa kiểm". Chỉ làm khi lint còn chỗ, hoặc đổi chữ tương đương ở dòng đó.

---

## Điểm trừ của "Mạch dẫn dắt"

Không còn điểm trừ. Hai điểm trừ của vòng trước đã được xử lý:
- thứ tự ≥ của 5-03 nay được dùng lại qua nhãn "mọi chính sách ≤ π1" ở 5-05;
- mục tiêu "vô số chính sách ngẫu nhiên" nay hiện trên hình, qua cột chọn đều ở 5-02 và hình chữ nhật ở 5-05.

Chỗ duy nhất còn ngầm là câu hỏi ở γ = ½ còn mở (xem đề xuất ở 5-06). Đây là tinh chỉnh, không phải chỗ chuyển thiếu lý do.

## Câu hỏi cho tác giả

1. **TB25, "một cách tham số hóa":** câu hỏi của vòng trước, nhắc lại vì chưa có trả lời. Mạch 5 dùng γ = 0 cho bốn trang (5-02 … 5-05). Đổi γ trên cùng ví dụ xe đua có được coi là vẫn một cách tham số hóa không? Nếu không, mạch phải dựng lại ở γ = ½ và mất $v_*$ tính tay được. Không trừ điểm vì việc này.
2. **"≤ 1 phần tử mới" ở L03-5-04:** trang định nghĩa cùng lúc $v_*$ và $q_*$. Có tính cặp này là một phần tử, như cặp $v_\pi$, $q_\pi$ của Bài 02, không? Quyết định đã chốt chỉ nói tới cặp khái niệm đối lập. Nếu tính là hai, cách sửa trong luật là chuyển $q_*$ sang L03-5-05 hoặc L03-6-07, nhưng khi đó bảng "$q_*=r$" ở 5-04 mất chỗ đứng. Không trừ điểm vì việc này.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 9 | Mốc 9: 5-01 nêu bài toán và hai chỗ khó, 5-02 nêu lý do đổi γ, 5-06 nêu chỗ dừng; mục 1 kể lại được đủ từ mặt trang, chỉ còn tinh chỉnh (câu hỏi ở γ = ½ còn mở chưa nói thẳng). |
| Hiểu trực quan thuật toán | 9 | Mốc 9: ba thao tác (so từng trạng thái, ghép, chặn rồi đạt cận) đều kể được ý tưởng, các bước bằng lời và lý do từ hình 5-02, 5-03, 5-05; cột chọn đều nay cho thấy một chính sách ngẫu nhiên thật. |
| Mạch dẫn dắt | 9 | Mốc 9: trình tự vấn đề → ví dụ → phát biểu → vận dụng → kiểm tra đúng; hai chỗ chuyển thiếu lý do của vòng trước đã được nối bằng hình; không còn trang thừa. |
| Trực quan hóa | 9 | Mốc 9: phép ghép, thứ tự bộ phận, tập mọi chính sách và mức trần đều được vẽ; hình 5-05 nay đọc được một mình nhờ nhãn chậm/nhanh trên trục; điểm chọn đều trên 5-05 chỉ là tinh chỉnh. |
| Liên kết ví dụ–toán | 9 | Mốc 9: mỗi công thức (5-02, 5-03, 5-04, 5-05, 5-06) có nghĩa từng thành phần và dòng thay số; mục 3 làm được đủ; đưa "$q_\pi=r$" vào chuỗi và ghi "$v_\pi=r_\pi$" là tinh chỉnh. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: thứ tự bộ phận có phản ví dụ trên hình; $v_*=(2;1)$ có trực giác (vạch "cao nhất", cột chọn đều giữa hai cột) và dòng chứng minh (trung bình ≤ cực đại, π1 đạt cận); sự tồn tại khi γ > 0 dẫn nguồn đúng ranh giới. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: cụm "trung bình ≤ cực đại" nay trùng chữ với L03-6-06 và L03-7-01; bảng $q_*$ tô ô cực đại mỗi hàng báo trước chính sách tham lam và $v_*=\max_a q_*$; dòng cuối 5-06 mở đúng sang chứng nhận tối ưu. |
