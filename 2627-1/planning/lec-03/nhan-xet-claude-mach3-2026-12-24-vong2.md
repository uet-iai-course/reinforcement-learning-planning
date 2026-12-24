# Nhận xét của Claude CLI (thay Codex): mạch 3 "Dạng ma trận và nghiệm duy nhất", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html` tại `764dc98` cộng thay đổi chưa commit; 9 trang (L03-3-00, L03-3-01, L03-3-02, L03-3-03, L03-3-04, L03-3-05, L03-3-06, L03-3-07, L03-3-08).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach3-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,50).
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
# Nhận xét mạch 3 "Dạng ma trận và nghiệm duy nhất" (Bài 03), bản đã sửa

## Kể lại như sinh viên

*(Chỉ dựa vào ảnh và chữ trên 9 trang L03-3-00 … L03-3-08, cộng những gì các mạch 1–2 đã dạy.)*

### 1. Ý đồ của phần này

Mạch 2 cho mỗi trạng thái một phương trình Bellman. Với π₁, đó là hệ hai phương trình, hai ẩn v(M), v(N). Chính sách chọn đều cũng cho một hệ như vậy. Nhưng cách cộng chuỗi hình học của Bài 02 không dùng được cho chọn đều, vì thưởng kỳ vọng đổi theo bước (L03-1-09). Ngoài ra, một hệ tuyến tính có thể vô nghiệm hoặc nhiều nghiệm. Vì vậy mạch này cần hai thứ:
- một dạng chung, viết được cho mọi chính sách;
- một điều kiện để hệ có đúng một nghiệm, và nghiệm đó là v_π.

Mạch đi theo trình tự: hệ hai ẩn của π₁ → đọc P, r từ đồ thị → định nghĩa tổng quát, có cả chính sách ngẫu nhiên → dạng ma trận → định lý nghiệm duy nhất và chuỗi Neumann → chứng minh bằng chuẩn cực đại → phản ví dụ γ = 1 → kết luận "ô ? của chọn đều có đúng một giá trị".

- Trường hợp "nhiều nghiệm" nêu ở L03-3-01 không xuất hiện lại ở trang nào của mạch. Sinh viên không biết khi nào nó xảy ra, cũng không biết vì sao nó làm hỏng việc tính v_π. **Không rút ra được từ trang chiếu (L03-3-01, L03-3-07).**

### 2. Các phương pháp xuất hiện

Mạch này không có thuật toán. Thuật toán chính ĐÁNH-GIÁ-GIẢI-HỆ nằm ở mạch 4. Ở đây có năm "phương pháp" cần kể lại được.

**(a) Lập P_π và r_π từ đồ thị (L03-3-02, L03-3-03)**
- **Ý tưởng:** mỗi cạnh của đồ thị là một ô.
- **Cách làm:**
  - Cố định thứ tự trạng thái (M; N), bỏ trạng thái kết thúc Q: Q không có hàng, không có cột.
  - Với mỗi trạng thái hàng: nhân xác suất chính sách chọn hành động với xác suất môi trường đưa sang trạng thái kế, rồi cộng vào ô (hàng, cột trạng thái kế).
  - Thưởng một bước cũng lấy trung bình theo cùng trọng số, ghi vào vector r.
  - Phép kiểm: tổng hàng bằng 1 trừ xác suất kết thúc.
- **Vì sao giải được vấn đề:** cả hệ gói trong một ma trận và một vector, viết được cho mọi chính sách, kể cả chính sách ngẫu nhiên (ví dụ chọn đều ở Mát cho hàng (¾; ¼) và r = 1,5).
- **Khác cách trước:** Bài 02 đi theo từng quỹ đạo. Cách này chỉ nhìn một bước.
- **Kể lại được đầy đủ từ trang.**

**(b) Viết hệ dưới dạng ma trận (L03-3-04)**
- **Ý tưởng:** xếp các phương trình Bellman thành hàng. Hàng i là phương trình tại sᵢ.
- **Vì sao đúng:** gom các số hạng theo trạng thái kế thì hệ số của v(sⱼ) đúng là ô (i, j) của P. Dòng thay số (3,5; 2,5) = (2; 1) + ½·(3; 3) kiểm được bằng tay.
- **Kể lại được.** Chỗ nhỏ: vì sao "Q không có cột" (vì v(Q) = 0) thì trang không nói.

**(c) Biểu diễn nghiệm bằng chuỗi Neumann (L03-3-05)**
- **Ý tưởng:** giá trị là tổng thưởng kỳ vọng ở từng bước, nhân γᵏ.
- **Cách làm (theo hình):**
  - Phân phối trạng thái sau k bước, xuất phát ở Mát.
  - Lấy trung bình thưởng theo phân phối đó, được 2; 1,5; 1,5; …
  - Nhân 1; ½; ¼; … rồi xếp chồng thành cột cao 3,5 = v_π₁(M).
- **Vì sao giải được vấn đề:** cách cộng của Bài 02 chỉ là trường hợp thưởng kỳ vọng không đổi từ bước 1. Chuỗi này vẫn dùng được khi thưởng kỳ vọng đổi theo bước.
- **Chỗ phải đoán:**
  - Vì sao hàng của Pᵏ là phân phối sau k bước? Hình chỉ cho thấy điều này qua số liệu, không có dòng lý do. **Không rút ra được từ trang chiếu (L03-3-05).**
  - Hàng "chọn đều" của hình dừng ở 1,5; 0; −3/16, với dấu "?" và nhãn "thưởng trôi". Ngay bên dưới, định lý lại nói nghiệm duy nhất. Sinh viên dễ hiểu sai rằng chuỗi Neumann không dùng được cho chọn đều. Ý đúng là: chuỗi vẫn hội tụ, chỉ không còn là chuỗi hình học. Phải sang L03-3-08 mới rõ.

**(d) Chứng minh nghiệm duy nhất bằng chuẩn cực đại (L03-3-06)**
- **Ý tưởng:** nhân với P không làm tăng thành phần lớn nhất. Nhân thêm γ < 1 thì vector co lại thật sự.
- **Cách làm:**
  - Mỗi thành phần của Px là trung bình có trọng số không âm, nên không vượt max|xᵢ|. Hình minh họa: (1; 0,6) → (0,2; 0,2) → (0,1; 0,1).
  - Nếu x = γPx thì max ≤ γ·max, nên x = 0.
  - Hệ thuần nhất chỉ có nghiệm 0 nên ma trận khả nghịch.
  - v_π thỏa hệ nên nó là nghiệm duy nhất.
- **Chỗ phải đoán:**
  - Hình dùng một vector x *không* phải điểm bất động. Sinh viên phải tự suy ra: nếu x = γPx thì nhóm thanh thứ ba phải trùng nhóm thứ nhất, mà nhóm thứ ba nằm dưới γ·max.
  - Nhãn hình ghi "trọng số ≥ 0" mà thiếu "tổng ≤ 1". Đây chính là điều kiện mà LẬP-HỆ kiểm ở mạch 4.
  - "Lời giải: dòng (2)" không kèm lý do. **Không rút ra được từ trang chiếu (L03-3-06):** vì sao γ = 1 làm hỏng dòng (2), mà không làm hỏng dòng (1).

**(e) Phản ví dụ γ = 1 (L03-3-07)**
- **Ý tưởng:** bỏ γ < 1 thì kết luận có thể sai (luôn chậm) hoặc vẫn đúng (luôn nhanh).
- **Kể lại theo hình:**
  - Luôn chậm không bao giờ tới Q. Hàng Mát thành v(M) = 1 + v(M), nên hệ vô nghiệm.
  - Luôn nhanh luôn tới Q, hệ vẫn cho (−6; −10).
- **Không rút ra được từ trang chiếu (L03-3-07):**
  - (I − P)𝟏 = 𝟎 liên quan gì tới "dòng (2) hỏng"? Ý cần có: tổng hàng bằng 1 nên 𝟏 = P𝟏, tức có x ≠ 0 thỏa x = Px.
  - "Suy biến" chưa được nối với "không khả nghịch" của L03-3-06.
  - Vì sao "từ mọi trạng thái chắc chắn kết thúc thì có đúng một nghiệm"? Lưu ý chỉ khẳng định, không có lý do, không dẫn nguồn.

### 3. Các công thức chính

| Công thức (trang) | Kể lại bằng lời | Chỗ trang chưa đủ |
|---|---|---|
| (P_π)ᵢⱼ = Σ_a π(a\|sᵢ) p(sⱼ\|sᵢ,a) (L03-3-03) | Xác suất chính sách chọn a, nhân xác suất môi trường đưa sang sⱼ, cộng theo a: xác suất đi từ sᵢ sang sⱼ trong một bước. Chỉ tính các sⱼ không kết thúc. Ví dụ chọn đều ở Mát: ½(1; 0) + ½(½; ½) = (¾; ¼). | Đủ |
| (r_π)ᵢ = Σ_a π(a\|sᵢ) r(sᵢ,a) (L03-3-03) | Thưởng một bước, lấy trung bình theo chính sách: ½·1 + ½·2 = 1,5. | Đủ |
| v_π = r_π + γP_π v_π (L03-3-04) | (1) thưởng một bước. (2) γ nhân trung bình giá trị trạng thái kế, ở ví dụ là ½·(3; 3). Hàng i là phương trình Bellman tại sᵢ. | Đủ |
| (I − γP_π)v_π = r_π (L03-3-04) | Chuyển vế để được một hệ tuyến tính chuẩn. | I (ma trận đơn vị) không được gọi tên. Kiến thức nền, chấp nhận được. |
| v_π = (I − γP)⁻¹r = Σ γᵏPᵏr (L03-3-05) | Pᵏr là thưởng kỳ vọng sau k bước, γᵏ là trọng số chiết khấu, cộng lại được giá trị. Hình cho 2 + 0,75 + 0,375 + … = 3,5. | Vì sao Pᵏ là "k bước" chưa có lý do. Hàng chọn đều với "?" mâu thuẫn bề ngoài với định lý. |
| ‖Px‖∞ ≤ ‖x‖∞ (L03-3-06) | Trung bình có trọng số không vượt thành phần lớn nhất. | Thiếu "tổng trọng số ≤ 1" |
| x = γPx ⇒ ‖x‖ ≤ γ‖x‖ ⇒ x = 0 (L03-3-06) | Một vector bằng chính nó sau khi bị co thì phải là 0. | Hình không cho thấy bước "bằng chính nó" |
| (I − P_πch)𝟏 = 𝟎 (L03-3-07) | Có vector khác 0 bị đưa về 0. | Không nói vì sao chọn 𝟏 (tổng hàng bằng 1), không nối với "dòng (2) hỏng" |
| (½ −½; 0 1)v = (2; −10) (L03-3-07) | Hệ của luôn nhanh khi γ = 1, cho v = (−6; −10). | Đủ (γ = 1 đã ghi ở góc hình) |

---

## Đối chiếu với nhận xét lần trước

| # | Đề xuất lần trước | Đã làm? | Mức độ |
|---|---|---|---|
| 1 | L03-3-01: nêu lý do cần nghiệm duy nhất | Một phần | Đã có "Hệ có thể vô nghiệm hay nhiều nghiệm". Vẫn thiếu vế "khi đó giải hệ không cho v_π". "Nhiều nghiệm" không xuất hiện lại trong mạch. |
| 2 | L03-3-05: chú giải Pᵏr và hình chuỗi Neumann | **Có, tốt** | Hình đúng đề xuất A, số liệu khớp L03-1-09. Còn hai điểm: nhãn "thưởng trôi" mơ hồ thay cho "thưởng đổi theo bước"; hàng chọn đều thiếu phép nhân γᵏ. |
| 3 | L03-3-05: hình → trực quan → định lý | **Có** | Thứ tự hiện đúng |
| 4 | L03-3-08: đóng vòng chọn đều | Một phần | Có dòng "Chọn đều: ô "?" có đúng một giá trị." nhưng không có lý do (γ = ½ < 1), không nhãn, không nối với câu hỏi về dấu. |
| 5 | L03-3-03: "trạng thái không kết thúc" | **Có** | |
| 6 | L03-3-04: ngoặc (3; 3), viết lại chứng minh | **Có** | Chứng minh "Gom theo trạng thái kế…" đọc được. Còn thiếu "vì v(Q) = 0". |
| 7 | L03-3-07: ghi γ = 1, đổi tiêu đề, đổi thứ tự hiện | **Có, cả ba** | |
| 8 | L03-3-07: hình so sánh hai đồ thị | **Có, tốt** | Thiếu chú thích "+1 mãi, tổng không hữu hạn" |
| 9 | L03-3-06: hình co, lý do cho lời giải | Một phần | Có hình. Lời giải vẫn chỉ "dòng (2)". Nhãn hình thiếu "tổng ≤ 1". |
| 10 | L03-3-02: tên hành động, đường tính r, nhãn Q, bỏ khối trùng | **Có, đủ** | Trang này giờ đọc được một mình |
| — | Lưu ý nhỏ: thứ tự Trực quan/Ví dụ ở L03-3-03; bỏ "Ý nghĩa:" ở L03-3-05; từ khóa L03-3-00 | **Có** | |
| — | Lưu ý nhỏ: L03-3-08 đáp án a./b./c. nhưng lời giải ghi "B." | **Chưa** | |
| — | Câu hỏi về Lưu ý tổng quát ở L03-3-07 | **Chưa xử lý** | Nay chuyển thành điểm trừ, vì sửa được trong luật (điểm trừ 4) |

Tóm lại: các đề xuất về hình (A, B, D, E) đều đã thực hiện và thực hiện đúng ý. Chỗ còn yếu là các *dòng lý do ngắn* đi kèm hình: lời giải L03-3-06, lý do ở L03-3-08, cầu nối 𝟏 = P𝟏 ở L03-3-07.

---

## Kiểm trình tự NT-RL-14 (cả bài; vòng rút gọn của bài khái niệm)

| Bước | Trang | Tình trạng |
|---|---|---|
| 1. Bài toán, giới hạn Bài 02 để lại | L03-1-05 (ô "?"), L03-1-09 (Kết luận: chuỗi hình học cần thưởng không đổi) | Đạt |
| 2. Ví dụ chung xe đua | L03-1-06 | Đạt |
| 3. Ứng dụng có nguồn | L03-1-08 (Szepesvári 2010; Bertsekas 2020) | Đạt |
| 4. Tính chất | Mạch 2; **mạch 3** (tuyến tính, nghiệm duy nhất khi γ < 1, tổng hàng ≤ 1) | Đạt |
| 5. Ý tưởng kèm một bước tính tay | L03-4-01 | Đạt |
| 6. Listing chia hàm con | L03-4-02, L03-4-03 | Đạt |
| 7. Chạy tay hiện dần | L03-4-04 … L03-4-06 | Đạt |
| 8. Trang cài đặt | L03-4-07 | Đạt |
| 9. Hội tụ | L03-4-08 | Đạt |
| 10. Cải tiến, bài tập | Mạch 5–6. Bài tổng hợp có lời giải ở L03-6-12/13, cuối mạch nội dung cuối. | Đạt |

Xét riêng mạch 3:
- **Trình tự trong mạch khái niệm:**
  - Vấn đề (3-01) → ví dụ có số (3-02) → phát biểu (3-03) → mệnh đề kèm thay số (3-04).
  - Ví dụ có số và trực quan rồi mới đến định lý (3-05) → ý tưởng chứng minh và câu hỏi (3-06) → vận dụng, phản ví dụ (3-07) → kiểm tra (3-08). Đúng trình tự.
  - Còn một chỗ lệch nhỏ ở bước "vận dụng": chọn đều chỉ nhận một câu khẳng định không lý do (3-08). Xem điểm trừ 5.
- **Câu hỏi:** có ở L03-3-06 và L03-3-08. Đạt.
- **Ranh giới với Bài 02:** không định nghĩa lại MDP, lợi tức, v_π, q_π. Mệnh đề và định lý đều dựa trên "Giả thiết chung" (hữu hạn, γ < 1). Riêng Lưu ý ở L03-3-07 phát biểu một kết quả tổng quát cho γ = 1, không chứng minh, không dẫn nguồn (điểm trừ 4).

---

## Điểm mạnh

- **L03-3-02** đọc được một mình: tên hành động trên cạnh, đường tính ½·2 + ½·2 trong ô r, Q "không hàng, không cột", cột tổng hàng.
- **L03-3-05** giờ là trang then chốt tốt. Hình nối thẳng với L03-1-09 (cùng phân phối, cùng 2; 1,5; …) và cho thấy chuỗi Neumann chỉ là "giá trị = tổng thưởng kỳ vọng có chiết khấu". Thứ tự hình → trực quan → định lý đúng tinh thần NT-RL-14.
- **L03-3-06**: hình ba nhóm thanh với vạch max và γ·max cho thấy phép co một cách trực quan, số liệu đúng ((1; −0,6) → (0,2; 0,2) → (0,1; 0,1)).
- **L03-3-07**: hai đồ thị đặt cạnh nhau cho thấy ngay đâu là chỗ khác (không tới Q / mọi lượt tới Q). Câu hỏi "dòng nào hỏng?" ở 3-06 nối thẳng sang trang này.
- Số liệu nhất quán trong cả bài: (¾; ¼), 1,5, (3,5; 2,5), (3; 3), (−6; −10) đều kiểm lại được.

---

## Điểm trừ

| # | Trang | Tiêu chí | Vấn đề | Cách sửa (trong luật) |
|---|---|---|---|---|
| 1 | L03-3-07 | Hiểu trực quan thuật toán; Liên kết ví dụ–toán; Mạch dẫn dắt | Từ "(I − P)𝟏 = 𝟎" sang "dòng (2) hỏng" và "suy biến" là một bước nhảy. Không nói vì sao chọn 𝟏, không nối với "khả nghịch" của 3-06. | Thêm dưới khối ma trận một dòng: "Không tới Q: tổng hàng bằng 1, nên 𝟏 = P𝟏: dòng (2) không ép về 0." Bù lại số âm tiết bằng cách rút Lưu ý (điểm trừ 4). |
| 2 | L03-3-06 | Cân bằng trực giác–chứng minh; Hiểu trực quan thuật toán | "Lời giải: dòng (2)." không có lý do. Hình không cho thấy bước "x bằng chính nó sau khi co". | Lời giải: "dòng (2): γ = 1 chỉ còn ‖x‖ ≤ ‖x‖." (khoảng +4 âm tiết; trang đang khoảng 29/40). Trên hình thêm mũi tên đứt từ nhóm \|γPx\| quay về nhóm \|x\|, nhãn "x = γPx?" (≤ 5 âm tiết, không tính). |
| 3 | L03-3-06 | Từ lý thuyết đến thuật toán | Nhãn hình "trung bình, trọng số ≥ 0" thiếu "tổng ≤ 1". Đây là điều kiện mà LẬP-HỆ kiểm ("tổng hàng > 1 + η: báo lỗi") và chú thích "duy nhất: γ < 1, tổng hàng ≤ 1" ở L03-4-02 dựa vào. | Tách thành hai nhãn ngắn dưới nhóm \|Px\|: "trọng số ≥ 0" và "tổng hàng ≤ 1". |
| 4 | L03-3-07 | Cân bằng trực giác–chứng minh (ranh giới giả thiết) | Lưu ý "từ mọi trạng thái lượt chắc chắn kết thúc … có đúng một nghiệm" là kết quả tổng quát ngoài giả thiết chung γ < 1, không chứng minh, không dẫn nguồn. | Thu hẹp về điều thấy được trên trang: "Lưu ý: luôn nhanh: ma trận tam giác, đường chéo khác 0: đúng một nghiệm." Dạng tổng quát để ở ghi chú bài giảng. Nếu giữ trên trang thì dẫn nguồn (Bertsekas, 2020). |
| 5 | L03-3-08 | Mạch dẫn dắt (bước "vận dụng"); Ý đồ của mạch | "Chọn đều: ô "?" có đúng một giá trị." đứng lơ lửng: không nhãn, không lý do, không nối với hàng "?" ở 3-05. | "Kết luận: γ = ½ < 1 nên ô "?" của chọn đều có đúng một giá trị." Rút câu hỏi thành "Câu hỏi: r_π ≥ 0 thì v_π có thể âm?" để trang giữ dưới 40. |
| 6 | L03-3-05 | Trực quan hóa; Liên kết ví dụ–toán | Hàng chọn đều có "?" và nhãn "thưởng trôi" (mơ hồ, gần khẩu ngữ) ngay trên định lý "nghiệm duy nhất", dễ hiểu sai thành "chuỗi Neumann không dùng được". Hàng này thiếu phép nhân γᵏ. Hàng "phân phối" không nói đó là hàng của Pᵏ. | Thay nhãn bằng "? đổi theo bước". Thêm hàng ×γᵏ cho chọn đều: 1,5; 0; −3/64. Nhãn hàng "phân phối" đổi thành "hàng M của Pᵏ". Tất cả là nhãn ≤ 5 âm tiết hoặc số, nên trang vẫn ≤ 30. |
| 7 | L03-3-01 | Ý đồ của mạch | Trường hợp "nhiều nghiệm" được nêu nhưng không bao giờ xuất hiện, cũng không nói vì sao nó làm hỏng việc tính v_π. | Viết lại: "Hệ có thể vô nghiệm hay vô số nghiệm: khi đó giải hệ không cho v_π." Ở 3-07, sau 𝟏 = P𝟏, thêm "(nếu v là nghiệm thì v + c𝟏 cũng là nghiệm)" để cả hai trường hợp đều có mặt, không cần thêm tham số mới. |
| 8 | L03-3-04 | Trực quan hóa (mật độ trang) | Trang có 5 ký hiệu nội dòng (i, sᵢ, v(sⱼ), (P_π)ᵢⱼ, Q), quá trần 4. Chứng minh không nói vì sao Q không có cột. | "Trực quan. Mỗi hàng: phương trình Bellman tại một trạng thái." "Chứng minh. … Q kết thúc, giá trị 0: không có cột." |

**Lưu ý nhỏ (không trừ điểm):**
- L03-3-08: đáp án ghi a., b., c. nhưng lời giải ghi "B.". Nên thống nhất, và thêm lý do: "b: mọi số hạng γᵏPᵏr ≥ 0".
- L03-3-01, bấm 1: "cách cũ" nên gọi đúng tên: "cộng chuỗi hình học không dùng được".
- L03-3-07: chú thích dưới Q bên trái có thể thêm "+1 mãi: tổng không hữu hạn" (6 âm tiết, có tính vào số đếm). Thêm được sau khi rút Lưu ý.

---

## Đề xuất trình bày (theo thứ tự ưu tiên; không thêm trang)

**A. L03-3-07: nối phản ví dụ với dòng (2)**
- **Cột trái:**
  - Giữ ma trận I − P_ch.
  - Thay "(I − P)𝟏 = 𝟎" bằng dòng chữ "Không tới Q: tổng hàng bằng 1, nên 𝟏 = P𝟏: dòng (2) không ép về 0."
  - Giữ dòng "v(M) = 1 + v(M): vô nghiệm".
- **Hình trái:** dưới Q thêm "+1 mãi: tổng không hữu hạn".
- **Cột phải:** Lưu ý thu hẹp như điểm trừ 4, giữ ma trận của luôn nhanh.
- **Tác dụng:** sinh viên tự kể được "γ = 1 và không bao giờ kết thúc ⇒ vector 𝟏 là điểm bất động của P ⇒ lập luận co mất tác dụng ⇒ hệ suy biến".

**B. L03-3-06: hình nói đủ lập luận**
- **Nhóm \|Px\|:** hai nhãn "trọng số ≥ 0", "tổng hàng ≤ 1".
- **Nhóm \|γPx\|:** mũi tên đứt quay về nhóm \|x\|, nhãn "x = γPx?". Vạch γ·max nằm dưới vạch max cho thấy hai nhóm không thể trùng nhau, trừ khi cả hai bằng 0.
- **Lời giải:** "dòng (2): γ = 1 chỉ còn ‖x‖ ≤ ‖x‖."
- **Ngân sách âm tiết:** khoảng 29 + 4, vẫn dưới trần 40.

**C. L03-3-05: hàng chọn đều không gây hiểu lầm**
- Hàng chọn đều có đủ ba dòng số như π₁: thưởng kỳ vọng 1,5; 0; −3/16. Nhân γᵏ được 1,5; 0; −3/64; …
- Cột tổng ghi "?", nhãn "đổi theo bước".
- Nhãn hàng trên cùng: "hàng M của Pᵏ".
- Nếu còn chỗ trong hình, ghi nhỏ "½·2 + ½·1" dưới số 1,5 ở k = 1, cùng kiểu với ô r ở 3-02.

**D. L03-3-08: đóng vòng chọn đều**
- Câu hỏi rút gọn.
- Đáp án và lời giải dùng cùng một kiểu chữ cái, lời giải kèm lý do "mọi số hạng không âm".
- Dòng cuối thành "Kết luận: …" như điểm trừ 5.

**E. L03-3-01 và L03-3-04:** sửa chữ như điểm trừ 7 và 8.

---

## Câu hỏi cho tác giả

- Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định.
- **Phần tử mới ở L03-3-03:** trang định nghĩa cùng lúc P_π và r_π. Tác giả có tính cặp (P_π, r_π) là *một* phần tử mới, tức "hệ của π"? Nếu không, tách trang sẽ thêm một trang (deck đang dưới trần 72). Không trừ điểm vì chỗ này.
- **Lưu ý ở L03-3-07:** tác giả muốn thu hẹp về luôn nhanh, hay giữ dạng tổng quát cho γ = 1 kèm nguồn? Dạng tổng quát mở đường cho bài toán theo lượt với γ = 1 ở các bài sau.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích và lý do kể lại được từ 3-01 và 3-08, nhưng "nhiều nghiệm" không xuất hiện lại và kết luận cho chọn đều thiếu lý do (L03-3-01, L03-3-08). |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: cách lập P, r, chuỗi Neumann và phép co đều kể được bằng lời nhờ hình, còn bước "𝟏 = P𝟏 nên dòng (2) hỏng" phải đoán (L03-3-06, L03-3-07). |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: đã sửa thứ tự hình → trực quan → định lý ở 3-05 và thứ tự hiện ở 3-07; còn chỗ chuyển 3-07 thiếu cầu nối và bước vận dụng ở 3-08 chưa có lý do. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: mọi quá trình chính đã có hình, nhưng hàng chọn đều ở 3-05 dễ hiểu sai và hình 3-06 chưa cho thấy bước điểm bất động. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi công thức có dòng thay số từ xe đua, còn vector 𝟏 ở 3-07 chưa có nghĩa trên trang và "hàng của Pᵏ là phân phối k bước" chỉ thấy qua số. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: định lý có trực giác, ý tưởng chứng minh và phản ví dụ, nhưng lời giải "dòng (2)" thiếu lý do và Lưu ý ở 3-07 khẳng định ngoài giả thiết mà không có nguồn. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: Q không có cột, khả nghịch khi γ < 1, chuẩn cực đại đều gắn với LẬP-HỆ, GIẢI-TUYẾN-TÍNH, KIỂM-PHẦN-DƯ, nhưng điều kiện "tổng hàng ≤ 1" mà LẬP-HỆ kiểm lại vắng trong hình chứng minh 3-06. |
