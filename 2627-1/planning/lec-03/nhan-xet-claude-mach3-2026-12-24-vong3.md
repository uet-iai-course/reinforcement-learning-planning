# Nhận xét của Claude CLI (thay Codex): mạch 3 "Dạng ma trận và nghiệm duy nhất", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html` tại `2467396`; 9 trang (L03-3-00, L03-3-01, L03-3-02, L03-3-03, L03-3-04, L03-3-05, L03-3-06, L03-3-07, L03-3-08).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach3-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 9,0; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 9,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,21).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Dạng ma trận và nghiệm duy nhất" (mạch 3) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html#/3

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
Ảnh đính kèm là 9 trang của phần này, đúng thứ tự trình chiếu (L03-3-00, L03-3-01, L03-3-02, L03-3-03, L03-3-04, L03-3-05, L03-3-06, L03-3-07, L03-3-08), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-3-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
Đã đọc đủ 9 trang, `mach.md`, `cac-mach-khac.md` và nhận xét lần trước. Báo cáo đầy đủ ở dưới.

# Nhận xét mạch 3 "Dạng ma trận và nghiệm duy nhất" (Bài 03), vòng sau chỉnh sửa

## Kể lại như sinh viên

*(Chỉ dựa vào ảnh và chữ trên các trang L03-3-00 … L03-3-08, cộng những gì mạch 1–2 đã dạy.)*

### 1. Ý đồ của phần này

Mạch 2 cho mỗi trạng thái một phương trình Bellman. Với π₁ có hai phương trình, hai ẩn v(M), v(N). Chọn đều cũng cho một hệ cùng dạng, nhưng không cộng chuỗi hình học được vì thưởng kỳ vọng đổi theo bước (L03-1-09, L03-3-01). Một hệ tuyến tính có thể vô nghiệm hoặc vô số nghiệm, khi đó giải hệ không cho v_π. Vì vậy mạch này cần hai thứ: một cách viết hệ cho mọi chính sách, và một điều kiện để hệ có đúng một nghiệm.

Mạch đi như sau:
- hệ hai ẩn của π₁ (3-01);
- đọc P, r từ đồ thị (3-02), rồi định nghĩa tổng quát (3-03);
- dạng ma trận (3-04);
- chuỗi Neumann và định lý nghiệm duy nhất (3-05);
- chứng minh bằng chuẩn cực đại (3-06);
- phản ví dụ γ = 1 (3-07);
- kết luận "γ < 1 nên ô ? có đúng một giá trị" (3-08).

Từ 3-01 và 3-08, sinh viên tự kể lại được ý đồ. Còn hai chỗ chỉ cần tinh chỉnh:
- Trường hợp "vô số nghiệm" nêu ở 3-01 không xuất hiện lại.
- 3-01 không nói rõ dạng ma trận cần cho n trạng thái. Sinh viên phải nhớ sơ đồ ở L03-1-04 mới thấy.

### 2. Các phương pháp xuất hiện

Mạch này là mạch tính chất. Thuật toán ĐÁNH-GIÁ-GIẢI-HỆ nằm ở mạch 4. Ở đây có bốn phương pháp cần kể lại được.

**(a) Lập P_π, r_π từ đồ thị (L03-3-02, L03-3-03)**
- **Ý tưởng:** mỗi cạnh của đồ thị là một ô.
- **Các bước:**
  - Cố định thứ tự (M; N). Bỏ trạng thái kết thúc Q: Q không hàng, không cột.
  - Với mỗi trạng thái, nhân xác suất chính sách chọn hành động với xác suất sang trạng thái kế, rồi cộng vào ô tương ứng.
  - Thưởng lấy trung bình theo cùng trọng số, ghi vào r.
  - Kiểm lại: tổng hàng bằng 1 trừ xác suất kết thúc.
- **Vì sao giải được vấn đề:** cả hệ gói trong một ma trận và một vector, kể cả khi chính sách ngẫu nhiên. Ví dụ chọn đều ở Mát cho hàng (¾; ¼) và r = 1,5.
- **Khác Bài 02:** Bài 02 đi theo từng quỹ đạo, cách này chỉ nhìn một bước.
- **Kết luận:** kể lại được đầy đủ.

**(b) Xếp phương trình thành dạng ma trận (L03-3-04)**
- **Ý tưởng:** mỗi hàng là phương trình Bellman tại một trạng thái.
- **Lý do:** gom các số hạng theo trạng thái kế thì hệ số của v(sⱼ) là (P_π)ᵢⱼ.
- **Dòng thay số:** (3,5; 2,5) = (2; 1) + ½·(3; 3).
- **Kết luận:** kể lại được. Lý do "Quá nhiệt: không cột" (vì v(Q) = 0) phải tự nhớ từ L03-1-06.

**(c) Viết nghiệm thành chuỗi Neumann (L03-3-05)**
- **Ý tưởng:** giá trị là tổng các thưởng kỳ vọng ở từng bước, mỗi số hạng nhân γᵏ.
- **Các bước theo hình:**
  - Lấy hàng M của Pᵏ (phân phối sau k bước).
  - Tính thưởng kỳ vọng: 2; 1,5; 1,5; …
  - Nhân 1; ½; ¼; … rồi chồng các khối thành cột cao 3,5 = v_π₁(M).
  - Hàng chọn đều có cùng các phép tính (1,5; 0; −3/64), nhưng thưởng đổi theo bước nên chưa cộng tay được.
- **Vì sao giải được vấn đề:** chuỗi vẫn dùng được khi thưởng kỳ vọng đổi theo bước. Cộng chuỗi hình học là trường hợp riêng.
- **Không rút ra được từ trang chiếu (L03-3-05):** vì sao hàng của Pᵏ là phân phối sau k bước. Hình chỉ cho thấy điều này qua số. Không có mũi tên hay dòng chữ nói rằng mỗi bước là một lần nhân với P.
- **Không rút ra được từ trang chiếu (L03-3-05, L03-3-06):** vì sao (I − γP)⁻¹ bằng chuỗi ΣγᵏPᵏ, và vì sao chuỗi hội tụ. Trang chứng minh chỉ chứng minh tính khả nghịch.

**(d) Chứng minh nghiệm duy nhất bằng chuẩn cực đại (L03-3-06)**
- **Ý tưởng:** nhân với P không làm tăng thành phần lớn nhất. Nhân thêm γ < 1 thì vector co lại thật sự.
- **Các bước:**
  - Mỗi thành phần của Px là tổng có trọng số ≥ 0, tổng hàng ≤ 1 (nhãn đã có trên hình).
  - Nếu x = γPx thì max ≤ γ·max, nên x = 0. Mũi tên đứt "x = γPx?" từ nhóm |γPx| quay về nhóm |x| cho thấy hai nhóm không thể trùng nhau, trừ khi cả hai bằng 0.
  - Hệ thuần nhất chỉ có nghiệm 0, nên ma trận khả nghịch.
  - v_π là một nghiệm, nên nó là nghiệm duy nhất.
- **Chỗ còn thiếu:** "Lời giải: dòng (2)." không có lý do. Sang 3-07 mới có lý do cụ thể (𝟏 = P𝟏). Lý do trừu tượng (γ = 1 chỉ còn ‖x‖ ≤ ‖x‖) không có trên trang nào.

**(e) Phản ví dụ γ = 1 (L03-3-07)**
- **Luôn chậm:** tổng hàng bằng 1, nên 𝟏 = P𝟏. Đây là một vector khác 0 có x = Px, nên dòng (2) hỏng. Hàng Mát cho v(M) = 1 + v(M), vô nghiệm. Hình ghi "+1 mãi → tổng vô hạn".
- **Luôn nhanh:** ma trận tam giác, đường chéo khác 0, nên có đúng một nghiệm (−6; −10).
- **Kết luận:** chuỗi lập luận đã kể lại được. Chỗ phải đoán: ký hiệu 𝟏 (vector toàn số 1) không được gọi tên. Sinh viên đoán được từ "tổng hàng 1".

### 3. Các công thức chính

| Công thức (trang) | Kể lại bằng lời | Chỗ trang chưa đủ |
|---|---|---|
| (P_π)ᵢⱼ = Σ_a π(a\|sᵢ)p(sⱼ\|sᵢ,a) (3-03) | Xác suất chính sách chọn a, nhân xác suất sang sⱼ, cộng theo a, chỉ xét sⱼ không kết thúc. Ví dụ ½(1; 0) + ½(½; ½) = (¾; ¼). | Đủ. "Trực quan. π tất định: hàng i là phân phối kế" thu hẹp không cần thiết, vì hàng có thể thiếu phần sang Q. |
| (r_π)ᵢ = Σ_a π(a\|sᵢ)r(sᵢ,a) (3-03) | Thưởng một bước, lấy trung bình theo chính sách: ½·1 + ½·2 = 1,5. | Đủ |
| v_π = r_π + γP_πv_π ⇔ (I − γP_π)v_π = r_π (3-04) | (1) thưởng một bước. (2) γ nhân trung bình giá trị trạng thái kế, ở ví dụ là ½·(3; 3). | Đủ |
| v_π = (I − γP)⁻¹r = ΣγᵏPᵏr (3-05) | Pᵏr là thưởng kỳ vọng sau k bước, γᵏ là chiết khấu, cộng lại được giá trị: 2 + 0,75 + 0,375 + … = 3,5. | Thiếu lý do "Pᵏ = k bước" và lý do dấu "=" thứ hai |
| ‖Px‖∞ ≤ ‖x‖∞; x = γPx ⇒ x = 0 (3-06) | Tổng có trọng số ≥ 0 với tổng hàng ≤ 1 không vượt max. Một vector bằng chính nó sau khi bị co thì phải bằng 0. | Đủ (hình đã có nhãn và mũi tên) |
| (I − P_ch)𝟏 = 𝟎 (3-07) | Có một vector khác 0 bị đưa về 0, nên ma trận suy biến. | 𝟏 chưa được gọi tên |
| (½ −½; 0 1)v = (2; −10) (3-07) | Hệ tam giác của luôn nhanh khi γ = 1: thế ngược được (−6; −10). | Đủ |

---

## Đối chiếu với nhận xét lần trước

| # | Đề xuất lần trước | Đã làm? | Mức độ |
|---|---|---|---|
| 1 | 3-07: cầu nối 𝟏 = P𝟏 → dòng (2) | **Có** | "Luôn chậm: tổng hàng 1, 𝟏 = P𝟏: dòng (2) hỏng." Đúng ý. Còn thiếu tên của 𝟏. |
| 2 | 3-06: lý do cho lời giải; mũi tên "x = γPx?" | Một phần | Mũi tên đứt và nhãn đã có, đọc tốt. Lời giải vẫn chỉ ghi "dòng (2)." |
| 3 | 3-06: nhãn "tổng hàng ≤ 1" | **Có** | Hai nhãn "trọng số ≥ 0", "tổng hàng ≤ 1" dưới nhóm \|Px\|. Khớp LẬP-HỆ ở 4-02. |
| 4 | 3-07: thu hẹp Lưu ý | **Có, đúng chữ** | Hết khẳng định tổng quát ngoài giả thiết |
| 5 | 3-08: kết luận có lý do; rút câu hỏi | **Có** | "Kết luận: γ < 1 nên ô "?" có đúng một giá trị." |
| 6 | 3-05: "đổi theo bước", hàng ×γᵏ, "hàng M của Pᵏ" | **Có, cả ba** | Số đúng (−3/16·¼ = −3/64). Hết nhãn khẩu ngữ "thưởng trôi". |
| 7 | 3-01: "giải hệ không cho v_π"; 3-07: "v + c𝟏" | Một phần | 3-01 đã sửa. "Vô số nghiệm" vẫn không xuất hiện lại. |
| 8 | 3-04: giảm ký hiệu nội dòng, lý do Q không cột | Một phần | Trực quan đã rút gọn (còn 2 ký hiệu nội dòng). Chưa có "vì v(Q) = 0". |
| — | 3-01: gọi đúng tên "cộng chuỗi hình học" | **Có** | |
| — | 3-07: nhãn "+1 mãi: tổng vô hạn" | **Có** | Nhưng làm trang vượt trần âm tiết (điểm trừ 2) |
| — | 3-08: đáp án a./b./c., lời giải "B." | **Chưa** | |

Tóm lại, gần như mọi đề xuất về hình và về cầu nối đã được làm đúng ý. Ba trang 3-05, 3-06, 3-07 giờ tự đọc được. Hai chỗ còn hở thật sự:
- dấu "=" thứ hai của định lý (nghịch đảo bằng chuỗi Neumann) chưa có lý do;
- lý do "hàng của Pᵏ là phân phối sau k bước" chưa có.

---

## Kiểm trình tự NT-RL-14 (cả bài, bài khái niệm, vòng rút gọn)

| Bước | Trang | Tình trạng |
|---|---|---|
| 1. Bài toán và giới hạn Bài 02 để lại | L03-1-05 (ô "?" của chọn đều), L03-1-09 (chuỗi cần thưởng kỳ vọng không đổi) | Đạt |
| 2. Ví dụ chung xe đua | L03-1-06 | Đạt |
| 3. Ứng dụng có nguồn | L03-1-08 (Szepesvári 2010; Bertsekas 2020) | Đạt |
| 4. Tính chất | Mạch 2; **mạch 3**: tuyến tính, nghiệm duy nhất khi γ < 1, tổng hàng ≤ 1 | Đạt |
| 5. Ý tưởng kèm một bước tính tay | L03-4-01 | Đạt |
| 6. Listing chia hàm con | L03-4-02, L03-4-03 | Đạt |
| 7. Chạy tay hiện dần | L03-4-04 … L03-4-06 | Đạt |
| 8. Trang cài đặt | L03-4-07 | Đạt |
| 9. Hội tụ | L03-4-08 | Đạt |
| 10. Cải tiến, bài tập | Mạch 5–6; bài tổng hợp có lời giải ở L03-6-12/13, cuối mạch nội dung cuối | Đạt |

Xét riêng mạch 3:
- **Trình tự mạch khái niệm:**
  - Vấn đề (3-01) → ví dụ có số (3-02) → phát biểu, có trực quan và thay số (3-03, 3-04).
  - Ví dụ có số trong hình → trực quan → định lý (3-05).
  - Chứng minh (3-06) → vận dụng, phản ví dụ (3-07) → kiểm tra và kết luận (3-08).
  - Đúng trình tự, không có chỗ lệch đáng trừ.
- **Câu hỏi:** có ở 3-06 và 3-08.
- **Ranh giới với Bài 02:** không định nghĩa lại MDP, lợi tức, v_π, q_π. Mệnh đề và định lý đều nêu "Giả thiết chung" (MDP hữu hạn, γ < 1). Trường hợp γ = 1 chỉ là phản ví dụ, có ghi rõ, và Lưu ý đã thu về đúng ma trận trên trang. Đạt.

---

## Điểm mạnh

- **L03-3-05** là trang then chốt tốt:
  - Hình nối thẳng với L03-1-09: cùng phân phối, cùng 2; 1,5; …
  - Hàng chọn đều giờ có đủ phép nhân γᵏ, nhãn "đổi theo bước" rõ nghĩa.
  - Cột chồng 3,5 cho thấy chuỗi Neumann chính là "giá trị = tổng thưởng kỳ vọng có chiết khấu".
- **L03-3-06:** hình ba nhóm thanh, vạch max, vạch γ·max và mũi tên "x = γPx?" kể được cả lập luận mà không cần đọc công thức.
- **L03-3-07:** hai đồ thị cạnh nhau ("không tới Q", "mọi lượt tới Q"). Dòng 𝟏 = P𝟏 nối thẳng với câu hỏi "dòng nào hỏng?" ở 3-06.
- **L03-3-02** đọc được một mình: góc mỗi ô ghi cạnh tương ứng, đường tính r ghi trong ô, Q "không hàng, không cột".
- Số liệu nhất quán cả bài và kiểm lại được: (¾; ¼), 1,5, (3; 3), (3,5; 2,5), −3/64, (−6; −10).

---

## Điểm trừ

| # | Trang | Tiêu chí | Vấn đề | Cách sửa (trong luật) |
|---|---|---|---|---|
| 1 | L03-3-05, L03-3-06 | Cân bằng trực giác–chứng minh; Hiểu trực quan thuật toán | Dấu "=" thứ hai của định lý, (I − γP)⁻¹ = Σγᵏ Pᵏ, chỉ có trực giác (hình), không có dòng chứng minh. Đây là một kết quả chính: 3-08 dùng nó, 6-06 dùng nó. Trang 3-06 chỉ chứng minh tính khả nghịch. | Thêm dòng (3) vào khối công thức hiển thị của 3-06, dùng lại (1), không thêm ký hiệu mới: ‖(γP)ᵏx‖∞ ≤ γᵏ‖x‖∞, và (I − γP)Σ_{k<K}(γP)ᵏ = I − (γP)ᴷ → I. Thêm mục danh sách: "Lặp (1): chuỗi Neumann hội tụ." (khoảng 7 âm tiết; trang từ khoảng 29 lên 36, dưới trần 40; vừa 4 mục danh sách). |
| 2 | L03-3-07 | Trực quan hóa (mật độ) | Trang có hình, trần 30, nhưng ước khoảng 34 âm tiết: dòng luôn chậm 9, "vô nghiệm" 3, Lưu ý 15, nhãn hình "+1 mãi → tổng vô hạn → vô nghiệm" 7. | Rút Lưu ý thành "Lưu ý: luôn nhanh: ma trận tam giác: một nghiệm." (10). Rút nhãn hình thành "+1 mãi: vô hạn" (≤ 5 âm tiết, không tính). Còn khoảng 22, đủ chỗ cho điểm trừ 4. |
| 3 | L03-3-05 | Trực quan hóa; Liên kết ví dụ–toán | "Hàng M của Pᵏ" là phân phối sau k bước, nhưng hình không cho thấy vì sao. Quá trình lan một bước chỉ hiện qua số. | Giữa các ô phân phối k → k+1 thêm mũi tên nhỏ, nhãn "×P_π₁". Nhãn ≤ 5 âm tiết, không tính, trang vẫn ở 30. Có thể tô mũi tên k = 0 → 1: "(1; 0) × P = (½; ½)". |
| 4 | L03-3-07, L03-3-01 | Liên kết ví dụ–toán; Ý đồ của mạch | Ký hiệu 𝟏 không được gọi tên. "Vô số nghiệm" nêu ở 3-01 không xuất hiện lại. | Viết công thức nội dòng thành 𝟏 = (1; 1) = P𝟏 (vẫn một ký hiệu). Thêm cuối dòng luôn chậm: "có nghiệm thì có vô số nghiệm (cộng thêm c𝟏)" (khoảng 7 âm tiết, vừa trần nhờ điểm trừ 2). |
| 5 | L03-3-06 | Cân bằng trực giác–chứng minh | "Lời giải: dòng (2)." không có lý do trên trang. Danh sách đánh số 1.–3. dễ lẫn với nhãn công thức (1), (2). | "Lời giải: dòng (2): còn ‖x‖ ≤ ‖x‖." (+3 âm tiết, vẫn ≤ 40 khi đã sửa điểm trừ 1). Đổi danh sách sang gạch đầu dòng. |

**Lưu ý nhỏ (không trừ điểm):**
- **L03-3-04:** "Quá nhiệt: không cột" → "v(Q) = 0: không cột". Thêm lý do mà còn bớt 1 âm tiết; trang đang sát trần 40.
- **L03-3-03:** "Trực quan. π tất định: hàng i là phân phối kế" → "Trực quan. Hàng i: xác suất sang từng trạng thái sau một bước." Như vậy đúng cả khi hàng thiếu phần sang Q, và khớp ví dụ chọn đều ngay dưới.
- **L03-3-08:** đáp án ghi a./b./c. mà lời giải ghi "B.". Sửa thành "b.". Trang khoảng 40 âm tiết nên không thêm lý do; phương án b đã tự mang lý do.
- **L03-3-01:** có thể sửa dòng bấm 1 thành "Chọn đều, hay n trạng thái: hệ cùng dạng; cộng chuỗi hình học không dùng được." để sinh viên thấy vì sao cần dạng ma trận.
- **L03-3-04:** có thể tô hàng M của dòng thay số cùng màu với phương trình v(M) ở 3-01, để "mỗi hàng: Bellman tại một trạng thái" được nhìn thấy chứ không chỉ đọc.

---

## Đề xuất trình bày (theo thứ tự ưu tiên; không thêm trang)

**A. L03-3-05: cho thấy Pᵏ là k bước**
- **Thêm vào hình:** mũi tên "×P_π₁" giữa các ô phân phối.
- **Tác dụng:** sinh viên tự kể được "mỗi bước nhân phân phối với P; lấy trung bình r theo phân phối đó được thưởng kỳ vọng bước k; nhân γᵏ rồi cộng".

**B. L03-3-06: đủ hai nửa của định lý**
- **Khối công thức:** dòng (3) như điểm trừ 1.
- **Danh sách** (gạch đầu dòng):
  - trung bình không tăng chuẩn cực đại;
  - chỉ có nghiệm 0: khả nghịch;
  - lặp (1): chuỗi Neumann hội tụ;
  - v_π là nghiệm.
- **Lời giải:** có lý do ngắn như điểm trừ 5.

**C. L03-3-07: về trần, gọi tên 𝟏, đóng nhánh "vô số nghiệm"**
- Áp các điểm trừ 2 và 4.

**D. Lưu ý nhỏ ở 3-03, 3-04, 3-08.**

---

## Câu hỏi cho tác giả

- Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định.
- **L03-3-03 (câu hỏi từ vòng trước, chưa có trả lời):** trang định nghĩa cùng lúc P_π và r_π. Tác giả có tính cặp này là một phần tử mới ("hệ của π") không? Không trừ điểm vì chỗ này.
- **L03-3-06:** dòng (3) đề xuất ở điểm trừ 1 chỉ lặp lại bất đẳng thức (1), nên được coi là vận dụng chứ không phải phần tử mới. Nếu tác giả tính nó là phần tử mới thứ hai, có thể tách thành một trang "Ý tưởng chứng minh: chuỗi Neumann". Deck hiện khoảng 69 trang, dưới trần 72.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 9 | Mốc 9: kể lại được vấn đề (hệ cho mọi chính sách, cần đúng một nghiệm) và lý do (chuỗi hình học hỏng, hệ có thể suy biến) từ 3-01 và kết luận ở 3-08; nhánh "vô số nghiệm" chỉ còn là tinh chỉnh. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: lập P, r, dạng ma trận, phép co và phản ví dụ đều kể được bằng lời nhờ hình, nhưng bước "Pᵏ là k bước" và "nghịch đảo bằng chuỗi Neumann" chỉ có công thức hoặc khẳng định (3-05, 3-06). |
| Mạch dẫn dắt | 9 | Mốc 9: trình tự vấn đề → ví dụ → phát biểu → trực quan → định lý → chứng minh → phản ví dụ → kiểm tra đúng; 3-06 nối sang 3-07 qua 𝟏 = P𝟏; không có trang thừa. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: mọi quá trình chính đã có hình đọc được một mình, còn quá trình nhân P từng bước ở 3-05 chỉ hiện qua số và 3-07 vượt trần âm tiết của trang có hình. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mỗi công thức có dòng thay số từ xe đua, còn ký hiệu 𝟏 ở 3-07 chưa được gọi tên và "hàng của Pᵏ" chưa có đường tính. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: nghiệm duy nhất có trực giác, ý tưởng chứng minh và phản ví dụ, nhưng dấu "=" chuỗi Neumann (dùng ở 3-08, 6-06) chỉ có trực giác, chưa có dòng chứng minh. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi bước của LẬP-HỆ, GIẢI-TUYẾN-TÍNH, KIỂM-PHẦN-DƯ gắn với một tính chất của mạch (mỗi cạnh một ô, Q không cột, A = I − γP, duy nhất khi γ < 1 và tổng hàng ≤ 1, chuẩn cực đại). |
