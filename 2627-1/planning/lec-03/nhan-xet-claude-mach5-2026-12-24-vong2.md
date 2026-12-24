# Nhận xét của Claude CLI (thay Codex): mạch 5 "Thứ tự giữa các chính sách và giá trị tối ưu", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html` tại `764dc98` cộng thay đổi chưa commit; 7 trang (L03-5-00, L03-5-01, L03-5-02, L03-5-03, L03-5-04, L03-5-05, L03-5-06).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach5-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,71).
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
# Nhận xét mạch 5 sau chỉnh sửa: "Thứ tự giữa các chính sách và giá trị tối ưu" (L03-5-00 … L03-5-06)

## Kể lại như sinh viên

### 1. Ý đồ của mạch

Mạch 4 đã cho cách tính $v_\pi$ của mọi chính sách. Bảng năm chính sách ở γ = ½ (L03-5-01) cho thấy giá trị là một vector. Có cặp mà mỗi bên hơn ở một trạng thái: π2 hơn chọn đều ở Mát và kém ở Nóng. Ngoài bảng còn vô số chính sách ngẫu nhiên. Vì vậy cần ba thứ: một quy ước để so hai chính sách, một mức "tốt nhất có thể" ở từng trạng thái, và một định nghĩa cho "chính sách tốt nhất". Mạch đi qua các bước sau:
- bảng năm chính sách;
- ví dụ γ = 0, nơi giá trị chỉ là thưởng một bước;
- thứ tự theo từng trạng thái, vẽ trên mặt phẳng giá trị;
- $v_*$ và $q_*$, kèm cận "giá trị ≤ thưởng lớn nhất";
- $\pi_*$ là điểm ở góc trên–phải của hình chữ nhật "mọi chính sách";
- câu hỏi kiểm tra, và chỗ dừng: γ > 0 thì chưa chặn được.

Chỗ chưa kể lại được:
- **Vì sao chuyển sang γ = 0:** không rút ra được từ trang chiếu (L03-5-02). Trang chỉ nêu hệ quả ("giá trị là thưởng một bước"), không nói lý do. Lý do là ở γ = 0 tính tay được giá trị của cả chính sách ngẫu nhiên, tức trả lời đúng chỗ khó mà L03-5-01 vừa nêu. Hơn nữa, tiêu đề L03-5-02 ("hai chính sách không so sánh được") lặp lại điều L03-5-01 đã chỉ ra ở γ = ½, nên sinh viên càng không thấy vì sao phải đổi γ.
- **Vì sao so theo từng trạng thái mà không so theo tổng:** không rút ra được từ trang chiếu (L03-5-03, L03-5-06). Phương án (b) "vì tổng lớn hơn" bị loại mà không có lý do. Lý do là mỗi trạng thái xuất phát cho một kết luận khác nhau.

### 2. Các phương pháp xuất hiện

Mạch này không có thuật toán mới. Có ba thao tác.

**(a) So hai chính sách theo từng trạng thái (L03-5-01 → L03-5-03).**
- Ý tưởng: mỗi chính sách là một điểm trên mặt phẳng (v(M); v(N)). π không kém π′ khi điểm của π nằm trong góc trên–phải của điểm π′.
- Các bước: chạy ĐÁNH-GIÁ-GIẢI-HỆ cho từng chính sách. So số ở Mát, rồi so số ở Nóng. Nếu không kém ở cả hai thì kết luận "≥". Nếu mỗi bên hơn một trạng thái thì cặp đó không so được.
- Vì sao giải được vấn đề: cho một quy ước rõ ràng khi giá trị là vector. Hình ở L03-5-03 cho thấy ngay có cặp không so được và có điểm (π1) nằm trong góc của cả hai điểm kia.
- Khác mạch trước: mạch 4 tính một vector; ở đây đặt nhiều vector cạnh nhau.

**(b) Chặn trên khi γ = 0 (L03-5-04).**
- Ý tưởng: khi γ = 0, giá trị ở một trạng thái là thưởng trung bình theo xác suất chọn hành động, nên không vượt thưởng lớn nhất ở trạng thái đó.
- Các bước:
  - ở Mát, thưởng là 1 (chậm) và 2 (nhanh), nên mọi chính sách cho giá trị ở Mát không quá 2;
  - ở Nóng, tương tự, không quá 1;
  - π1 đạt đúng hai cận này, nên $v_* = (2; 1)$.
- Vì sao giải được vấn đề: cận đúng cho vô số chính sách mà không phải liệt kê từng cái.
- Chỗ phải đoán (L03-5-04):
  - Lý do của dấu ≤ ("trung bình không vượt số lớn nhất") chỉ có ký hiệu. Lời giải thích xuất hiện muộn hơn, ở nhãn hình L03-5-05 ("mỗi tọa độ: trung bình hai thưởng").
  - Vì sao bảng $q_*$ có đúng các số 1, 2, 1, −10: không rút ra được từ trang chiếu. Sinh viên phải tự nhận ra rằng khi γ = 0 thì $q_\pi(s,a)=r(s,a)$ với mọi π, và khớp với các số $r(\cdot,\cdot)$ ở L03-5-02.

**(c) Ghép hành động tốt hơn ở từng trạng thái (L03-5-02, L03-5-05).**
- Ý tưởng: lấy hành động có thưởng cao nhất ở Mát (nhanh) và ở Nóng (chậm), ghép lại thành π1.
- Các bước, đọc trên hình L03-5-05: từ luôn chậm, đổi Mát sang nhanh, đi ngang tới ngôi sao. Từ luôn nhanh, đổi Nóng sang chậm, đi dọc tới ngôi sao. Ngôi sao là giao của hai vạch "cao nhất", và π1 trùng ngôi sao.
- Vì sao giải được vấn đề: điểm này nằm ở góc trên–phải của mọi chính sách, nên nó tối ưu.
- Khác (b): (b) cho mức trần, còn (c) dựng chính sách đạt mức trần đó.
- Giới hạn: Lưu ý nói khi γ > 0, hành động tốt còn phụ thuộc trạng thái kế. Khi đó π\* có còn tồn tại không thì trang không nói (L03-5-05). Mạch 6 trả lời câu này, nên đây có thể là một câu bỏ ngỏ có chủ đích.

### 3. Các công thức chính

- **$v_{\pi_{\mathrm{ch}}} = (r(\mathrm M,\mathrm{ch}); r(\mathrm N,\mathrm{ch})) = (1;1)$ và hai dòng tương tự (L03-5-02).** Mỗi tọa độ là thưởng một bước của hành động mà chính sách chọn ở trạng thái đó. Dòng π1 lấy "nh" ở Mát và "ch" ở Nóng, cho thấy phép ghép. Kể lại đủ.
- **$\pi\ge\pi'$ ⇔ $v_\pi(s)\ge v_{\pi'}(s)$ ở mọi trạng thái (L03-5-03).** Vế trái là ký hiệu mới. Vế phải so từng tọa độ. Hình tô góc phần tư cho thấy "≥" là "nằm trong góc trên–phải". Lý do chọn tiêu chí này thay vì tổng: không rút ra được từ trang chiếu.
- **$v_\pi(s)=\sum_a\pi(a\mid s)\,r(s,a)\le\max_a r(s,a)$, γ = 0 (L03-5-04).**
  - $\pi(a\mid s)$ là trọng số chọn hành động; $r(s,a)$ là thưởng một bước.
  - Dòng thay số ở Mát: $\pi(\mathrm{ch}\mid\mathrm M)\cdot1+\pi(\mathrm{nh}\mid\mathrm M)\cdot2\le2$.
  - Dấu ≤ không có lời ngay trên trang. Không có số cụ thể của một chính sách ngẫu nhiên (ví dụ chọn đều cho 1,5).
- **$v_*(s)=\sup_{\pi\in\Pi}v_\pi(s)$, $q_*(s,a)=\sup_{\pi\in\Pi}q_\pi(s,a)$ (L03-5-04).**
  - Π: mọi chính sách trên trạng thái, kể cả ngẫu nhiên.
  - sup: cận trên đúng, lấy riêng ở từng trạng thái.
  - $q_*$: hành động đầu được ấn định.
  - Kết quả: một vector chuẩn. Bảng $q_*$ tô ô lớn nhất ở mỗi hàng (2 ở Mát, 1 ở Nóng), khớp $v_*=(2;1)$.
  - Hai chỗ phải đoán: vì sao $q_*=r$ khi γ = 0, và vì sao "đạt cận" thì bằng sup.
- **$v_{\pi_*}=v_*$ ở mọi trạng thái (L03-5-05).** π\* phải nằm đúng ngôi sao. Hình kể được trọn vẹn.
- **$v_*\ge(3;2)$ (L03-5-06).** Lấy số lớn hơn ở từng tọa độ. Lời giải không nêu lý do này.

---

## Đối chiếu với nhận xét lần trước

| Trang | Đề xuất lần trước | Đã làm? | Đánh giá |
|---|---|---|---|
| 5-01 | Thêm hàng chọn đều (1,41; −4,94) | Có | Tốt. Số đúng với L03-4-09. |
| 5-01 | Tô cặp π2 – chọn đều | Có | Tốt. Hai ô vàng (2 và −4,94) chỉ đúng ô thắng ở mỗi cột, khớp câu dưới bảng. |
| 5-01 | Bỏ hai dòng dẫn xuất | Có | Trang gọn hơn. |
| 5-01 | Câu cuối nêu chỗ khó | Có, viết khác | Tốt hơn đề xuất. Trang không còn tự trả lời; "Giá trị là vector" và "vô số chính sách ngẫu nhiên" nêu đúng hai chỗ khó. |
| 5-02 | Thay câu chuyển tự mâu thuẫn | Một phần | Hết mâu thuẫn, nhưng mất vế "tính tay cho mọi chính sách", tức mất lý do đổi γ. |
| 5-02 | Bỏ dòng $v_{\pi_2}$ | Có | |
| 5-02 | Đổi mũi tên "hơn" thành dấu ">" | Có | Nhãn "nh > ch", "ch > nh" đọc được ngay. |
| 5-02 | Câu cuối về π1 | Có | Tách thành hai dòng; ý đủ. |
| 5-03 | Hình góc phần tư | Có | Tốt, đúng mô tả: hai góc tô khác kiểu, nhãn "không so sánh được" có hai mũi tên, π1 nằm trong cả hai góc. |
| 5-03 | "Ý nghĩa: hơn với mọi trạng thái xuất phát" | Chưa | Lý do so theo từng trạng thái vẫn vắng. |
| 5-04 | Trực quan trước định nghĩa | Có | Đúng trình tự trực giác → phát biểu → vận dụng. |
| 5-04 | Dòng thay số ở Mát | Có | |
| 5-04 | Nhãn "trung bình ≤ lớn nhất", số 1,5 của chọn đều | Chưa | Dấu ≤ vẫn chỉ là ký hiệu. |
| 5-04 | Chú thích sup | Một phần | Có "riêng từng trạng thái", không có ý "Π vô hạn". |
| 5-04 | Bảng $q_*$ 2×2 | Có | Tốt, cùng mẫu với L03-6-08, có tô ô lớn nhất. Nhưng đường ra các số (γ = 0 thì $q_\pi=r$) không có trên trang. |
| 5-05 | Hình trước, định nghĩa sau | Có | Định nghĩa hiện ở lượt bấm 3. |
| 5-05 | Một vùng tô "mọi chính sách" và nhãn lý do | Có | Tốt. Nhãn "mỗi tọa độ: trung bình hai thưởng" giải thích hình chữ nhật. |
| 5-05 | Hai mũi tên ghép | Có | Tốt. Đây là chỗ trực quan nhất của mạch. |
| 5-05 | Lưu ý về sự tồn tại của π\* | Viết khác | Câu mới giải thích vì sao cách ghép không mở rộng được cho γ > 0 (tốt), nhưng không nói gì về sự tồn tại. Trang cũng vượt trần âm tiết (xem dưới). |
| 5-06 | Nhãn (A)(B)(C) khớp lời giải | Chưa | Phương án ghi "a. b. c.", lời giải ghi "C". |
| 5-06 | Phương án viết theo ký hiệu | Có | |
| 5-06 | Lời giải có lý do cho $v_*\ge(3;2)$ | Chưa | |
| 5-06 | Dòng cuối nối sang mạch 6 | Có | Dùng chữ "chặn" trong khi L03-5-04 dùng "cận"; nên thống nhất. |

Tóm lại: các đề xuất về trình tự (5-04, 5-05) và về hình (5-02, 5-03, 5-05) đã làm đủ và làm tốt. Các đề xuất còn lại là những dòng lý do bằng lời: vì sao đổi γ, vì sao so theo từng trạng thái, vì sao có dấu ≤, vì sao $v_*\ge(3;2)$. Bốn dòng này hiện vẫn vắng.

---

## Kiểm trình tự NT-RL-14

### Cả bài (chỉ chấm mạch 5)

| Bước | Vị trí | Nhận xét |
|---|---|---|
| 1. Bài toán, giới hạn của Bài 02 | L03-1-05 (ô "?" của chọn đều); L03-1-09 ("chuỗi hình học cần thưởng kỳ vọng không đổi") | Đạt |
| 2. Ví dụ chung xe đua | L03-1-06, theo CS188 | Đạt |
| 3. Ứng dụng có nguồn | L03-1-08: tồn kho (Szepesvári 2010), backgammon (Bertsekas 2020) | Đạt; "Vấn đề trung tâm" nay đứng cuối mạch 1 |
| 4. Tính chất | Mạch 2 (Bellman kỳ vọng), mạch 3 (dạng ma trận, nghiệm duy nhất khi γ < 1) | Đạt |
| 5. Ý tưởng kèm một bước tính tay | L03-4-01 | Đạt |
| 6. Listing chia hàm con | L03-4-02, 4-03 | Đạt |
| 7. Chạy tay hiện dần | L03-4-04 … 4-06 | Đạt |
| 8. Cài đặt, không mã | L03-4-07 | Đạt |
| 9. Hội tụ | L03-4-08 | Đạt |
| 10. Bài tập; bài tổng hợp có lời giải | L03-4-10; L03-6-12, 6-13 ở cuối mạch nội dung cuối | Đạt |

Các yêu cầu khác:
- Mỗi mạch nội dung có "Câu hỏi:". Ở mạch 5 là L03-5-06.
- Ranh giới với Bài 02 được giữ. Mạch 5 dùng $v_\pi$, $q_\pi$ (nhắc ở L03-1-02) và $r(s,a)$ (đã có ở L03-2-05), không định nghĩa lại.
- Giả thiết: γ = 0 và γ = ½ đều nằm trong [0, 1); MDP hữu hạn. Π là "chính sách trên trạng thái", khớp giả thiết chung ở L03-1-02.
- Sự tồn tại nghiệm của phương trình tối ưu chỉ dẫn nguồn (L03-6-05, L03-7-03), không chứng minh. Đúng như ghi chú.

### Trình tự khái niệm của mạch 5

| Bước | Trang | Đánh giá |
|---|---|---|
| Vấn đề | 5-01 | Đạt: nêu đủ hai chỗ khó (vector; vô số chính sách ngẫu nhiên) |
| Trực giác, ví dụ có số | 5-02 | Đạt về nội dung. **Lệch nhẹ:** chuyển γ = ½ → 0 không có lý do; tiêu đề lặp ý của 5-01 |
| Phát biểu thứ tự, kèm hình | 5-03 | Đạt |
| $v_*$, $q_*$: trực giác → phát biểu → vận dụng | 5-04 | Đạt về thứ tự. Câu chuyển từ "thứ tự" sang "cận trên trên mọi chính sách" chỉ ngầm qua phần Trực quan |
| π\*: hình → phát biểu | 5-05 | Đạt |
| Kiểm tra | 5-06 | Đạt; lời giải thiếu lý do cho vế $v_*$ |

---

## Kiểm mật độ (ước theo luật đếm; nên chạy `deck_lint.py` để xác nhận)

| Trang | Loại | Ước âm tiết | Trần | Ghi chú |
|---|---|---|---|---|
| 5-02 | có hình | ≈ 25 | 30 | Đạt |
| 5-03 | có hình | ≈ 29 | 30 | Sát trần |
| 5-04 | nội dung | ≈ 43 | 40 | **Có thể vượt.** Khoảng 6 ký hiệu nội dòng ($\gamma=0$, Π, $q_*$ ở chú thích, $q_*$ ở đầu bảng, π1, $v_*=(2;1)$), trần là 4 |
| 5-05 | có hình | ≈ 38 (định nghĩa 12, Lưu ý 19, nhãn "mỗi tọa độ: trung bình hai thưởng" 7) | 30 | **Vượt** |
| 5-06 | nội dung | ≈ 40 | 40 | Đúng trần; không còn chỗ thêm chữ |
| 5-01 | nội dung | ≈ 45–49 nếu tính chữ trong ô bảng | 40 | Cần lint xác nhận cách đếm chữ trong ô |

---

## Nhận xét và đề xuất theo trang

Mọi đề xuất dưới đây sửa trong 7 trang hiện có, không thêm trang.

### L03-5-01: Bài toán
- Trang đã làm đúng vai trò "vấn đề". Đây là thay đổi tốt nhất của bản này.
- Hàng π1 in đậm nhưng không có chữ nói vì sao. Nếu lint còn chỗ, có thể đổi câu cuối thành: "π1 không kém cả năm hàng; còn vô số chính sách ngẫu nhiên." Câu này đặt đúng câu hỏi mà L03-6-01 sẽ hỏi lại ("so π1 với mọi chính sách ngẫu nhiên"). Nếu lint báo trang đã vượt trần thì giữ nguyên.

### L03-5-02: Ví dụ γ = 0
- Đổi tiêu đề theo vai trò mới của trang, ví dụ: "Ví dụ: γ = 0, ghép hành động tốt hơn ở từng trạng thái". Cặp không so được đã có ở 5-01, nên trang này nên chuyển trọng tâm sang phép ghép.
- Dòng đầu: "γ = 0: giá trị là thưởng một bước, tính tay được cả chính sách ngẫu nhiên." Dòng này nối thẳng vào chỗ khó "vô số chính sách" ở 5-01.
- Bỏ dòng "π_nh hơn ở Mát, π_ch hơn ở Nóng". Nhãn "nh > ch", "ch > nh" trên hình đã mang ý này. Như vậy tổng âm tiết còn khoảng 24, dưới trần 30.
- Nhóm cột π1 chưa có tên chữ như hai cột kia. Thêm "ghép" (1 âm tiết) dưới π1 để hình đọc được một mình.

### L03-5-03: Định nghĩa thứ tự
- Hình tốt; giữ nguyên. Tinh chỉnh: vùng gạch chéo "≥ π_nh" vắt qua chỗ gãy trục mà không có dấu gãy. Nên thêm dấu gãy trên viền vùng, như hình chữ nhật ở 5-05.
- Đưa lý do so theo từng trạng thái lên mặt trang, giữ khoảng 30 âm tiết:
  - "Định nghĩa. π ≥ π′ nếu $v_\pi(s)\ge v_{\pi'}(s)$ ở mọi trạng thái."
  - "Ý nghĩa: π không kém π′, dù xuất phát ở đâu."
  - "Đây là thứ tự bộ phận (partial order)."

### L03-5-04: Giá trị tối ưu
- Đưa lời giải thích dấu ≤ vào chính công thức hiển thị. Chữ trong công thức hiển thị không tính âm tiết.
  - Dòng chung: underbrace dưới dấu ≤ ghi "trung bình ≤ lớn nhất".
  - Dòng Mát: underbrace dưới vế trái ghi "chọn đều: 1,5".
- Cho bảng $q_*$ một đường tính: thêm dòng thứ ba vào khối Trực quan, "$q_\pi(s,a)=r(s,a)$ với mọi π". Khối vẫn là một công thức hiển thị, nên trang vẫn có 2. Hoặc đổi đầu bảng thành "$q_*=r$".
- Giảm chữ và ký hiệu nội dòng:
  - "Định nghĩa. Π: mọi chính sách, kể cả ngẫu nhiên:"
  - Thêm cột thứ ba "$v_*$" vào bảng (các ô 2 và 1), rồi thay câu cuối bằng "π1 đạt cận ở cả hai trạng thái."
  - Như vậy bảng tự cho thấy $v_*(s)=\max_a q_*(s,a)$, tức báo trước L03-6-07. Ước khoảng 37 âm tiết.
- Nhắc nhỏ: trang có cả Π, sup, $v_*$, $q_*$. Nếu lint đếm thành hơn một phần tử mới, có thể coi $v_*$, $q_*$ là một cặp định nghĩa, như cặp $v_\pi$, $q_\pi$.

### L03-5-05: Chính sách tối ưu
- Hình đã đạt mục tiêu: đọc được mà không cần chữ ở trang khác.
- Sửa chỗ vượt trần 30:
  - Rút nhãn hình thành "trung bình hai thưởng" (5 âm tiết, không tính).
  - Bỏ vế "γ = 0: ghép từng trạng thái là đủ"; hai mũi tên đã thể hiện ý này.
  - Lưu ý còn: "Lưu ý: γ > 0: hành động tốt còn tùy trạng thái kế."
  - Tổng khoảng 23 âm tiết, còn chỗ cho một vế "π\* vẫn tồn tại (Szepesvári, 2010)". Vế này trả lời câu "π\* có tồn tại không" bằng cách dẫn nguồn, không chứng minh, đúng ranh giới đã nêu.

### L03-5-06: Câu hỏi
- Thống nhất nhãn: đổi phương án thành "A. B. C." để khớp "Lời giải: C".
- Lý do cho $v_*\ge(3;2)$: thêm một công thức hiển thị sau Lời giải (trang mới có 1 công thức hiển thị), $v_*\ge(\max\{3,2\};\ \max\{0,2\})=(3;2)$. Không tốn âm tiết.
- Dòng cuối: đổi "chưa chặn được" thành "chưa có cận trên cho vô số chính sách", để cùng chữ "cận" như 5-04.

---

## Điểm trừ của "Mạch dẫn dắt"

1. **L03-5-01 → L03-5-02:** chuyển từ γ = ½ sang γ = 0 không có lý do trên trang. Tiêu đề 5-02 lặp ý "không so sánh được" mà 5-01 đã chỉ ra. Sửa bằng dòng "tính tay được cả chính sách ngẫu nhiên" và đổi tiêu đề.
2. **L03-5-03 → L03-5-04:** từ "thứ tự bộ phận, có cặp không so được" sang "cận trên trên mọi chính sách", câu nối chỉ ngầm qua phần Trực quan. Nhẹ hơn lần trước; các nhãn "trung bình ≤ lớn nhất" và cột $v_*$ đề xuất ở trên sẽ làm rõ.

Các điểm trừ lần trước về thứ tự phát biểu–trực giác (5-04, 5-05), về trang vấn đề tự trả lời (5-01) và về câu chuyển tự mâu thuẫn (5-02) đã được sửa.

## Câu hỏi cho tác giả

1. **TB25, "một cách tham số hóa":** mạch 5 dùng γ = 0 cho bốn trang (5-02 … 5-05), trong khi ví dụ chung chạy ở γ = ½. Đổi γ trên cùng ví dụ có được coi là vẫn một cách tham số hóa không? Nếu không, mạch phải dựng lại ở γ = ½ và mất $v_*$ tính tay được. Không trừ điểm vì việc này.
2. **Π chỉ gồm chính sách dừng trên trạng thái** (khớp L03-1-02). Định nghĩa chuẩn của $v_*$ lấy sup trên cả chính sách phụ thuộc lịch sử. Có cần một dòng dẫn nguồn (Szepesvári, 2010) rằng hạn chế này không làm mất tính tổng quát không?

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: 5-01 nêu rõ hai chỗ khó và kể lại được đường đi của mạch, nhưng lý do đổi sang γ = 0 (5-02) và lý do so theo từng trạng thái (5-03, 5-06) không có trên trang. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: phép ghép đọc trọn trên hình 5-05 và cận có lời ở nhãn "trung bình hai thưởng", nhưng ngay tại 5-04 dấu ≤ chỉ là ký hiệu và các số của $q_*$ không có đường ra. |
| Mạch dẫn dắt | 8 | Mốc 8: thứ tự trực giác → phát biểu đã đúng ở 5-04 và 5-05, còn chỗ chuyển γ = ½ → 0 ở 5-02 thiếu lý do và tiêu đề 5-02 lặp ý của 5-01. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: thứ tự bộ phận (5-03), phép ghép và tập mọi chính sách (5-05) đều được vẽ và đọc được một mình, chỉ phép chặn ở 5-04 còn là công thức. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: 5-02 và dòng Mát ở 5-04 thay số đủ, nhưng các ô của bảng $q_*$ chưa có nghĩa trên trang ($q_\pi=r$ khi γ = 0) và $v_*\ge(3;2)$ ở 5-06 không có lý do. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: $v_*=(2;1)$ có trực giác (cột "cao nhất") và lập luận chặn rồi đạt; bước "đạt cận thì bằng sup" phải tự suy, và sự tồn tại π\* khi γ > 0 không được nhắc, kể cả dẫn nguồn. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: mạch dùng ĐÁNH-GIÁ-GIẢI-HỆ (5-01), có bảng $q_*$ tô cực đại và dòng cuối 5-06 mở sang mạch 6, nhưng chưa gọi tên "trung bình ≤ lớn nhất" là mầm của chứng nhận tối ưu. |
