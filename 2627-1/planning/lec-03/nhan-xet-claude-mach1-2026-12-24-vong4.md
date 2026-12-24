# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường · Bài 03", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html` tại `2467396` cộng thay đổi chưa commit; 9 trang (L03-1-01, L03-1-02, L03-1-03, L03-1-04, L03-1-05, L03-1-06, L03-1-08, L03-1-09, L03-1-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach1-2026-12-24-vong3.md`.
- Điểm: Ý đồ của mạch 9,0; Hiểu trực quan thuật toán 9,0; Mạch dẫn dắt 9,0; Trực quan hóa 9,0; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 9,0 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,50).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Học tăng cường · Bài 03" (mạch 1) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html#/1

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
Ảnh đính kèm là 9 trang của phần này, đúng thứ tự trình chiếu (L03-1-01, L03-1-02, L03-1-03, L03-1-04, L03-1-05, L03-1-06, L03-1-08, L03-1-09, L03-1-07), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-1-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét mạch 1 (Mở đầu), bản sau chỉnh sửa: Học tăng cường · Bài 03, Phương trình Bellman

Tôi đã đọc 9 ảnh trong `trang/` theo đúng thứ tự trình chiếu, cùng `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`.

---

## Kể lại như sinh viên

*(Vai một sinh viên đã học Bài 02, chỉ đọc 9 trang theo thứ tự 01, 02, 03, 04, 05, 06, 08, 09, 07.)*

### 1. Ý đồ của phần này

Ở Bài 02 em tính được giá trị của π₁ bằng chuỗi hình học, và của "luôn nhanh" bằng liệt kê, vì mọi đường đi đều có dạng "Mát…Mát, Nóng, hết". Riêng "chọn đều" thì cả hai ô vẫn là "?" (L03-1-05). Trang L03-1-09 cho thấy cả hai cách đều vướng ở chọn đều:
- thưởng kỳ vọng mỗi bước trôi (1,5 → 0 → −3/16), nên không cộng thành chuỗi hình học được;
- xe có thể từ Nóng quay về Mát, nên đường đi không còn một dạng để liệt kê.

Vì vậy cần một hệ thức chung. Câu hỏi trung tâm (L03-1-07) là: khi biết hàm động lực, phương trình nào xác định giá trị của một chính sách. Lộ trình ở L03-1-04 đi từ bài toán, qua Bellman kỳ vọng và giải hệ, tới Bellman tối ưu.

### 2. Các phương pháp xuất hiện

**Đặc tả bài toán: đánh giá chính sách (L03-1-05)**
- Biết hàm động lực, chính sách và hệ số chiết khấu, cần tính giá trị ở mọi trạng thái.
- Bảng có ba chính sách. Hai hàng đã có số, hàng thứ ba còn "?".
- Kể được.

**Chuỗi hình học (Bài 02, nhắc ở L03-1-05 và L03-1-09)**
- Ý tưởng: nếu từ một bước nào đó thưởng kỳ vọng mỗi bước không đổi, thì giá trị là tổng của một cấp số nhân.
- Cách làm:
  - theo dõi phân phối Mát/Nóng ở từng bước (các thanh S₀, S₁, S₂);
  - đổi phân phối đó thành thưởng kỳ vọng của bước;
  - nhân thưởng của mỗi bước với hệ số chiết khấu rồi cộng lại.
- Với π₁: phân phối là (½, ½) từ bước 1, nên thưởng luôn là 1,5 (nhãn "không đổi"). Nhãn "v(M) = 2 + 1,5·(½ + ¼ + …) = 3,5" nay cho đủ đường tính.
- Với chọn đều: thưởng 1,5; 0; −3/16 thay đổi theo bước (nhãn "trôi"), nên không có cấp số nhân. Kể được.

**Liệt kê (Bài 02, L03-1-05)**
- Ý tưởng: kể hết các dạng đường đi, rồi cộng xác suất nhân lợi tức.
- Vì sao chạy được với luôn nhanh: ô "Mát…Mát, Nóng, hết" cho thấy chỉ có một dạng đường đi. Vòng tự ở Mát chỉ làm đoạn "Mát…Mát" dài thêm, không đổi dạng.
- Vì sao hỏng với chọn đều: ô ngay bên dưới là "Nóng quay về Mát". Vậy xe có thể đi Mát → Nóng → Mát nhiều lần, các đường đi xen nhau và không còn một mẫu chung. Mũi tên vàng ở L03-1-06 và L03-1-09 khẳng định điều này.
- **Lần trước, chỗ này "không rút ra được"; nay đã rút ra được.** Còn một bước tự nối: "Kết luận" ở L03-1-09 chỉ nêu điều kiện, còn lý do "một dạng" nằm ở ô bảng của L03-1-05.

**Kỳ vọng toàn phần theo bước (L03-1-02, dùng ở L03-1-09)**
- Muốn có thưởng trung bình ở bước 2: chia trường hợp theo trạng thái ở bước 1, lấy trung bình trong từng trường hợp, rồi gộp lại theo xác suất của trường hợp.
- Trọng số ¾, ¼ đọc được trên thanh S₁. Hai giá trị 1,5 và −4,5 có dòng tính "chọn đều, một bước". Kể được.

**Ý tưởng một bước và lộ trình giải hệ (bìa L03-1-01, cây L03-1-08, sơ đồ L03-1-04)**
- Ý tưởng: giá trị nay bằng kỳ vọng, trên các lá, của "lãi + γ · giá trị mai".
- Các bước: giá trị mai cũng là ẩn, nên mỗi trạng thái cho một phương trình. Ta được n phương trình, n ẩn; giải hệ (thuật toán chính); rồi so mọi chính sách.
- Vì sao cách này vượt được hai chỗ vướng: nó chỉ nhìn một bước, nên không cần thưởng không đổi và không cần liệt kê đường đi. Em suy ra được từ cây một bước, dù trang chưa nói thẳng. Điều này đúng NT11: câu trả lời để dành cho các mạch sau.
- Khác cách cũ: cách cũ cộng theo thời gian, cách mới nối giá trị giữa các trạng thái.
- Chỗ em phân vân: cây tồn kho có γ ở lá, còn cây backgammon ghi "giá trị thế kế" không có γ. Em không rõ backgammon có chiết khấu hay không.

### 3. Các công thức chính

- **$G_t=R_{t+1}+\gamma G_{t+1}$ (L03-1-02).** Lợi tức bằng thưởng ngay (màu cam) cộng lợi tức từ bước sau nhân γ (màu xanh lam), tức phần tương lai bị làm nhỏ lại. Kể được nhờ dải chú giải màu.
- **$v_\pi$, $q_\pi$ (L03-1-02).** Lợi tức trung bình khi xuất phát ở $s$ rồi theo π. Với $q_\pi$, hành động đầu được ấn định thêm. Kể được.
- **Kỳ vọng toàn phần (L03-1-02).** $\Pr(Y=y)$ là trọng số của trường hợp, $\mathbb E[X\mid Y=y]$ là trung bình trong trường hợp đó, tổng là trung bình chung. Dòng "Lời giải: $Y=S_1$" ở L03-1-09 nối lại về đây. Kể được.
- **$\mathbb E[R_2]=\tfrac34\cdot1{,}5+\tfrac14\cdot(-4{,}5)=0$ (L03-1-09).** Mỗi số hạng có ngoặc ghi nghĩa. Mỗi số có nguồn trên hình (thanh S₁ và dòng một bước). Kể đủ.
- **$v(\mathrm M)=2+1{,}5\cdot(\tfrac12+\tfrac14+\dots)=3{,}5$ (L03-1-09, mới).** 2 là thưởng bước đầu. 1,5 là thưởng kỳ vọng không đổi từ bước 1. $(\tfrac12+\tfrac14+\dots)$ là γ, γ², … nên tổng bằng 1. Kể được, nhưng γ = ½ phải lấy ở bảng L03-1-05, vì trang 09 không ghi γ.
- **Dòng giả thiết (L03-1-02).** MDP hữu hạn, hàm động lực, chính sách dừng, γ ∈ [0, 1). Cụm "giả thiết chung" in đậm là tên được gọi lại ở các mạch sau. Kể được.
- **Dòng bìa và cây ở L03-1-08.** "Giá trị nay = kỳ vọng ở lá", lá là "lãi + γ · giá trị mai". Cây tồn kho nay khớp từng chữ với dòng bìa. Cây backgammon lệch (thiếu γ).

---

## Đối chiếu với nhận xét lần trước

| # | Đề xuất lần trước | Trạng thái | Thực hiện tốt đến đâu |
|---|---|---|---|
| 1 | L03-1-05: ô "liệt kê: Mát…Mát, Nóng, hết" | Đã làm | Tốt. Gỡ được chỗ "không rút ra được" lớn nhất. Đặt ngay trên "Nóng quay về Mát", sinh viên tự thấy vì sao liệt kê hỏng. |
| 2 | L03-1-09: đưa 0, −3/16, "trôi", "v(M) = ?" vào bấm 1 | Đã làm | Tốt. Theo `mach.md`, Lớp 1 của hình hiện cùng Lời giải. Câu hỏi nay có tác dụng: trước bấm 1, sinh viên chỉ có ¾, ¼, 1,5 và −4,5 để tự tính. |
| 3 | L03-1-09: "v(M) = 2 + 1,5·(½ + ¼ + …) = 3,5" | Đã làm | Tốt. 3,5 có đường tính, và báo trước hình chuỗi Neumann ở L03-3-05. Còn thiếu "γ = ½" trên trang (xem dưới). |
| 4 | L03-1-09: "không đổi" và "trôi" cùng nằm ở hàng E[Rₜ₊₁] | Làm phần lớn | "không đổi" nay nằm đúng giữa 1,5 và 1,5 của hàng thưởng. "trôi" nằm ở cuối một đường đứt chạy dưới hàng: đường này không đi qua 0 và −3/16, và hướng đi xuống không rõ. |
| 5 | L03-1-08: "giá trị nay = kỳ vọng ở lá" | Đã làm | Tốt, khớp chữ của bìa. |
| 6 | L03-1-08: "lãi + γ · giá trị mai" | Đã làm | Tốt ở cây trái. Nhưng cây phải vẫn ghi "giá trị thế kế" không có γ, nên nay hai cây lệch nhau. |
| 7 | L03-1-08: dàn trang "nước theo mạng nơ-ron", "thưởng 0, đến cuối ván" | Đã làm | Mỗi cụm nay là một nhãn liền. |
| 8 | L03-1-04: nhãn mũi tên 2 → 3 khớp L03-7-01 ("n trạng thái" / "gom n phương trình") | Chưa làm | Ảnh vẫn ghi "n phương trình". Nhãn này lặp chữ của khối 3 ("n phương trình, n ẩn") và không phải một phép biến đổi. `mach.md` lại mô tả nhãn là "mỗi trạng thái, một phương trình", tức ảnh và văn bản nguồn lệch nhau. Cần kiểm bản nào là hiện hành. |
| 9 | L03-1-02: bỏ cụm "giả thiết chung gồm" | Chưa làm, **tôi rút lại đề xuất** | "giả thiết chung" là tên được gọi lại ở L03-2-03, 2-04, 2-06, 2-07, 2-09, 3-04, 3-05, 6-02, 6-05, 6-07. In đậm cụm này đúng vai trò đặt tên, nên không cần sửa. |
| — | Ngoài phạm vi: L03-6-02 thiếu nhãn "Định lý." | Chưa sửa | Ghi lại. |

Tóm lại: 7 trên 9 đề xuất đã làm (6 làm tốt, 1 làm phần lớn), 1 chưa làm, 1 được rút lại. Cả hai điểm trừ chính của vòng trước đều đã được gỡ: cơ chế làm liệt kê hỏng, và đáp số hiện trước câu hỏi.

---

## Kiểm các yêu cầu của mạch mở đầu, ranh giới với Bài 02 và trình tự NT-RL-14

| Yêu cầu | Trang | Kết quả |
|---|---|---|
| Giới hạn Bài 02 để lại | L03-1-05 (ô "?"), L03-1-09 | Đạt. Hai cách cũ, hai điều kiện, hai minh chứng trên cùng một hình. |
| Ví dụ chung xe đua | L03-1-06 | Đạt. Có nguồn CS188, một cách tham số hóa (γ = ½). |
| Ứng dụng thực tế có nguồn | L03-1-08 | Đạt (Szepesvári 2010 §2.2; Bertsekas 2020 §1.1). |
| Chỉ nhắc lại MDP, $G_t$, $v_\pi$, $q_\pi$ | L03-1-02 | Đạt. Có nhãn "Nhắc lại: (Bài 02)", không định nghĩa lại. |
| Giả thiết đúng như ghi chú | L03-1-02 | Đạt: MDP hữu hạn, chính sách dừng, γ ∈ [0, 1). |
| "Câu hỏi:" trong mạch | L03-1-09 | Đạt. Đáp số nay hiện sau lượt bấm. |
| Khung mở đầu | 01, 02, 03, 04, 07 | Đạt. Dòng bìa đúng 22 âm tiết; 5 mục tiêu; L03-1-07 chỉ có một hộp (NT11). |
| Thứ tự bài toán → ví dụ → ứng dụng → giới hạn → câu hỏi trung tâm | 05 → 06 → 08 → 09 → 07 | Đạt, không lệch trình tự. |

**Trình tự NT-RL-14 của cả bài** (chỉ để tham khảo; chỉ chấm mạch 1)

| Bước | Trang | Ghi chú |
|---|---|---|
| 1. Bài toán | L03-1-05 | ✓ |
| 2. Ví dụ | L03-1-06 | ✓ |
| 3. Ứng dụng có nguồn | L03-1-08 | ✓ |
| 4. Tính chất (mạch khái niệm) | Mạch 2 (2-01 → 2-10), mạch 3 (3-01 → 3-08) | ✓. Đi đúng thứ tự vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra. |
| 5. Ý tưởng kèm một bước tính tay | L03-4-01 | ✓ (khử Gauss trên π₁) |
| 6. Listing chia hàm con | L03-4-02, L03-4-03 | ✓ |
| 7. Chạy tay hiện dần ngay sau listing | L03-4-04 → L03-4-06 | ✓ |
| 8. Cài đặt (không mã) | L03-4-07 | ✓ (chỉ nêu tên hàm thư viện, không có đoạn mã) |
| 9. Hội tụ | L03-4-08 | ✓ |
| 10. Cải tiến | Mạch 5–6 | Bài khái niệm, không đòi; xem Câu hỏi cho tác giả. |
| Bài tập | L03-4-10; bài tổng hợp có lời giải ở L03-6-12/13 | ✓, ở cuối mạch nội dung cuối |

Mỗi mạch nội dung đều có "Câu hỏi:". Sự tồn tại nghiệm của phương trình tối ưu chỉ dẫn nguồn (L03-5-05, 6-05, 7-03). Cả bài 70 trang kể cả các trang tiêu đề mạch, dưới trần 72. Các đề xuất dưới đây không thêm trang.

Ngoài phạm vi, chỉ ghi lại: L03-7-04 tóm "Cách của Bài 02" thành một hàng "cộng chuỗi". Mạch 1 nay nêu hai cách (chuỗi và liệt kê), nên ô Quy tắc có thể ghi "cộng chuỗi, liệt kê" cho khớp.

---

## Nhận xét và đề xuất theo trang

**L03-1-01, L03-1-02, L03-1-03.** Đạt, không có góp ý.

**L03-1-04: Nội dung.**
- **Nhãn mũi tên 2 → 3.** Đổi "n phương trình" thành **"gom n phương trình"**, hoặc dùng đúng cặp "n trạng thái" (trên) / "gom n phương trình" (dưới) của L03-7-01. Như vậy ba nhãn mũi tên đều là phép biến đổi: tách, gom, so. Nhãn cũng không còn lặp chữ "n phương trình, n ẩn" của khối 3. Mỗi nhãn ≤ 5 âm tiết nên không tính vào số đếm. Đồng thời cho `mach.md` và ảnh về cùng một bản.
- **Dàn trang danh sách mạch.** Mục 5 bị rớt chữ "ưu" xuống dòng riêng, và cột phải bắt đầu cao hơn cột trái. Nên cho cột phải rộng hơn và căn hai cột cùng dòng đầu.

**L03-1-05: Bài toán.**
- Ô "Mát…Mát, Nóng, hết" làm đúng việc.
- Còn một chỗ nghĩa lệch: đầu cột là "Ở Bài 02", nên ở hàng π₁ và luôn nhanh ô ghi *cách tính*, còn ở hàng chọn đều ô ghi *chỗ vướng*. Sinh viên có thể đọc "Nóng quay về Mát" như một cách tính của Bài 02.
- Đề xuất đổi thành **"vướng: Nóng về Mát"**. Số âm tiết không đổi (4), trang vẫn ở khoảng 40.

**L03-1-06: Ví dụ.** Đạt. Cạnh tô vàng có tên, khớp L03-1-05 và L03-1-09.

**L03-1-08: Ứng dụng.** Cây trái nay khớp bìa từng chữ. Còn hai tinh chỉnh, không tốn âm tiết:
- **Cho hai cây cùng dạng.** Đổi lá cây phải "giá trị thế kế" thành **"γ · giá trị thế kế"** (≤ 5 âm tiết). Giữ dòng "thưởng 0, đến cuối ván". Hai cây khi đó đọc cùng một câu "thưởng + γ · giá trị kế" như dòng bìa, và đúng giả thiết γ < 1 ở L03-1-02.
- **Nối với chính sách π.** Tô "đặt theo quy tắc" và "nước theo mạng nơ-ron" bằng màu tím của "chính sách" (dải màu ở L03-1-02). Sinh viên sẽ thấy ngay rằng mỗi ứng dụng là một bài toán đánh giá chính sách với π cho trước, khớp tiêu đề "đánh giá …" và định nghĩa ở L03-1-05.

**L03-1-09: Vì sao cách tính của Bài 02 không đủ.** Câu hỏi, hình và Kết luận nay ăn khớp. Còn ba tinh chỉnh; trang đang ở khoảng 29/30 âm tiết nên cả ba đều chỉ sửa hình:
- **Vẽ "trôi" cho rõ.** Đường đứt nên đi *qua* ba số 1,5 → 0 → −3/16 thành bậc thang đi xuống, có đầu mũi tên, và kết thúc ở nhãn "trôi". Như vậy nó đối xứng với "1,5 ---- không đổi ---- 1,5" ở hàng π₁, và hai nhãn so sánh đọc được bằng mắt.
- **Ghi γ trên hình.** Thêm nhãn ngắn "γ = ½" ở góc trên trái hình (cạnh S₀), và tô ½, ¼ trong "(½ + ¼ + …)" bằng màu xanh lam của γ. Dòng v(M) khi đó đọc được mà không phải lật lại L03-1-05.
- **Gỡ chỗ chen nhãn.** "nhanh ½ → Q" nằm sát ngay dưới "không đổi", giữa hai hàng, nên dễ bị đọc là nhãn của π₁. Nên dời nó lên phía trên cung đứt, sát ô Q ⅛.
- Phụ: dòng Kết luận chạm sát chân trang. Có thể thu khoảng trống giữa hình và Lời giải.

**L03-1-07: Vấn đề trung tâm.** Đúng NT11. Chỗ chuyển từ L03-1-09 sang đây có đủ lý do.

---

## Điểm trừ

Không còn điểm trừ làm hạ tiêu chí nào xuống dưới mốc 9. Các mục dưới đây là tinh chỉnh:

| Tiêu chí | Trang | Tinh chỉnh | Cách sửa (trong luật) |
|---|---|---|---|
| Liên kết ví dụ–toán | L03-1-08 | Lá cây backgammon thiếu γ, lệch với cây tồn kho và với dòng bìa. | "γ · giá trị thế kế" |
| Liên kết ví dụ–toán | L03-1-09 | "(½ + ¼ + …)" phải đọc kèm γ = ½ ở L03-1-05. | Nhãn "γ = ½" trên hình; tô ½, ¼ màu γ |
| Trực quan hóa | L03-1-09 | Đường "trôi" không đi qua ba số thưởng; nhãn "nhanh ½ → Q" chen sát "không đổi". | Đường bậc thang qua 1,5 → 0 → −3/16; dời nhãn |
| Từ lý thuyết đến thuật toán | L03-1-04 | Nhãn mũi tên 2 → 3 không phải phép biến đổi và lệch L03-7-01; ảnh lệch `mach.md`. | "gom n phương trình" |
| Ý đồ của mạch | L03-1-05 | Đầu cột "Ở Bài 02" chứa cả cách tính lẫn chỗ vướng. | "vướng: Nóng về Mát" |
| Cân bằng trực giác–chứng minh | L03-1-05, L03-1-09 | Lý do "liệt kê hỏng" phải nối từ ô bảng ở 05 sang Kết luận ở 09. | Như trên; không cần thêm chữ ở 09 |

---

## Câu hỏi cho tác giả

1. **Nhãn "cải tiến" của khối Bellman tối ưu** (L03-1-04, L03-7-01). Sơ đồ neo theo TB32/NT-RL-14 buộc dùng chuỗi bài toán → thuật toán chính → cải tiến. Ở Bài 03, khối 4 là mở rộng bài toán (so mọi chính sách), chứ không phải một cách tính $v_\pi$ tốt hơn, nên sinh viên có thể chờ một thuật toán mới. Đổi thành "mở rộng" thì trái khung. Tác giả có muốn một ngoại lệ cho bài khái niệm không? Không trừ điểm.
2. **Cách đếm ký hiệu nội dòng trong ô bảng** (L03-1-05). Dòng định nghĩa có 4 ký hiệu; đầu bảng có thêm $\gamma=\tfrac12$, $v(\mathrm M)$, $v(\mathrm N)$, π₁. Nếu `deck_lint` tính cả ký hiệu trong ô bảng thì trang có 8. Muốn hạ thì phải thay ký hiệu bằng chữ, mà trang đã ở trần 40 âm tiết. Xin chốt quy ước. Không trừ điểm.
3. **"Bìa một dòng"** (L03-1-01). Câu bìa đúng 22 âm tiết nhưng ở cỡ chữ hiện tại xuống hai dòng. Muốn vừa một dòng thì phải thu nhỏ chữ (trái luật) hoặc rút câu, mà rút câu sẽ mất "chiết khấu" hay "trạng thái kế". Luật "một dòng" có nghĩa là "một câu" không? Không trừ điểm.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 9 | Mốc 9: mục đích và lý do kể lại được từ L03-1-05, 09, 07, kể cả cơ chế làm liệt kê hỏng (ô "Mát…Mát, Nóng, hết"); chỉ còn tinh chỉnh đầu cột "Ở Bài 02". |
| Hiểu trực quan thuật toán | 9 | Mốc 9: đặc tả bài toán, hai chỗ vướng của cách cũ và lộ trình một bước → n phương trình → giải hệ kể được bằng lời chỉ từ mặt trang; mục Kể lại không còn chỗ "không rút ra được". |
| Mạch dẫn dắt | 9 | Mốc 9: trình tự bài toán → ví dụ → ứng dụng → giới hạn → câu hỏi trung tâm đúng NT-RL-14, Câu hỏi ở L03-1-09 nay hiện đáp số sau lượt bấm, không có chỗ chuyển thiếu lý do. |
| Trực quan hóa | 9 | Mốc 9: đồ thị xe đua, sơ đồ neo, cây gốc–lá và hình phân phối theo bước mang ý chính; chỉ còn tinh chỉnh đường "trôi" và một nhãn chen ở L03-1-09. |
| Liên kết ví dụ–toán | 9 | Mốc 9: mọi số hạng của E[R₂] và của v(M) = 3,5 có nghĩa và có đường tính, cây tồn kho khớp bìa; còn tinh chỉnh γ trên L03-1-09 và γ ở lá backgammon. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: cả hai nhận định "chuỗi hỏng" và "liệt kê hỏng" đều có minh chứng trên ví dụ (dòng tính, ô mẫu đường đi, mũi tên Nóng về Mát). |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: đầu vào (p, π, γ) và đầu ra ($v_\pi$ mọi trạng thái) ở L03-1-05 khớp listing ở mạch 4, lộ trình ở L03-1-04 khớp Tổng kết; còn tinh chỉnh nhãn mũi tên 2 → 3. |
