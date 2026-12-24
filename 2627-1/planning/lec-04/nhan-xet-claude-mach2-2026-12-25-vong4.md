# Nhận xét của Claude CLI (thay Codex): mạch 2 "Đánh giá chính sách lặp", Bài 04 (2026-12-25)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html` tại `be1734e` cộng thay đổi chưa commit; 13 trang (L04-2-00, L04-2-01, L04-2-02, L04-2-03, L04-2-04, L04-2-05, L04-2-06, L04-2-07, L04-2-08, L04-2-09, L04-2-10, L04-2-11, L04-2-12).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach2-2026-12-24-vong3.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 9,0; Mạch dẫn dắt 9,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Đánh giá chính sách lặp" (mạch 2) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html#/2

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

Hãy phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14) cho bài này theo mười bước, với hai bài toán, theo các yêu cầu dưới đây.

Mạch mở đầu nêu:
- giới hạn mà Bài 03 để lại: giải hệ tốn $n^3$; phương trình tối ưu phi tuyến, chỉ kiểm được một ứng viên cho sẵn;
- hai bài toán: đánh giá chính sách khi biết mô hình, tìm chính sách tối ưu khi biết mô hình;
- ví dụ chung là xe đua;
- ứng dụng thực tế có nguồn.

Phần lõi gồm hai thuật toán chính, mỗi thuật toán đi vòng đủ các bước 4–8: tính chất → ý tưởng với một cập nhật tính tay → listing → chạy tay hiện dần → cài đặt → hội tụ và chi phí.
- Thuật toán thứ nhất là đánh giá chính sách lặp, cho bài toán 1.
- Thuật toán thứ hai là lặp chính sách, cho bài toán 2.

Các cải tiến đi vòng rút gọn: giới hạn của thuật toán trước, nêu bằng một con số → ý tưởng → chỗ thay đổi → kết quả. Các cải tiến gồm:
- cập nhật tại chỗ và thứ tự quét;
- lặp giá trị;
- lặp chính sách tổng quát;
- quy hoạch động bất đồng bộ.

Mỗi mạch nội dung có một "Câu hỏi:". Bài tập tổng hợp có "Lời giải:" và đặt ở cuối mạch nội dung cuối.

Ranh giới với Bài 02–03:
- Bài 04 chỉ nhắc lại các khái niệm đã có: MDP, $v_\pi$, $q_\pi$, phương trình Bellman, thứ tự chính sách, phương trình tối ưu. Không định nghĩa lại.
- Giả thiết phải đúng như ghi chú: $\gamma<1$, MDP hữu hạn, biết hàm động lực.
- Sự tồn tại của $v_*$ được chứng minh qua lặp chính sách, và không bước nào được giả thiết trước $v_*$ tồn tại.

Chỗ nào lệch trình tự thì nêu như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 13 trang của phần này, đúng thứ tự trình chiếu (L04-2-00, L04-2-01, L04-2-02, L04-2-03, L04-2-04, L04-2-05, L04-2-06, L04-2-07, L04-2-08, L04-2-09, L04-2-10, L04-2-11, L04-2-12), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L04-2-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét bản sửa: mạch 2 "Đánh giá chính sách lặp" (L04-2-00 … L04-2-12)

**Tóm tắt.** Lần sửa này có hai thay đổi trên mặt trang:
- L04-2-10 có thêm câu kết luận về chi phí.
- L04-2-07 có thêm tiền đề $V_1\ge V_0$.

Nhãn hình L04-2-10 đổi thành "chặn: 73 lượt". Các đề xuất 3, 4, 5, 6 của lần trước chưa được làm.

Mạch vẫn tốt và gọn. Chỗ yếu chính đã đổi tính chất. Trước đây L04-2-10 không có kết luận. Nay trang kết luận rằng trên ví dụ chung, giải hệ rẻ hơn. Nhưng không câu nào nói khi nào lặp có lợi. Vì vậy tiêu đề L04-2-01 hứa "tính $v_\pi$ không giải hệ" mà mặt trang không cho lý do để làm vậy.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Mạch mở đầu đã nêu: muốn có $v_\pi$ thì phải giải hệ $n$ ẩn, tốn $\tfrac23n^3$, và "n gấp 10 thì gấp 1000" (L04-1-05). Mạch này tính $v_\pi$ bằng cách lặp, không giải hệ:
- $v_\pi$ là điểm bất động của toán tử $T_\pi$, tức phép thế một bảng vào vế phải (L04-2-01).
- $T_\pi$ co theo hệ số $\gamma$ (L04-2-02, L04-2-03), nên áp nó lặp lại từ bảng 0 thì bảng tiến về $v_\pi$.
- Phần dư đo được mà không cần biết $v_\pi$, và nó chặn sai số (L04-2-04), nên biết lúc nào dừng.

Mạch đi từ toán tử, qua hai tính chất, tới ý tưởng lặp và thuật toán ĐÁNH-GIÁ-LẶP. Sau đó là chạy tay trên $\pi_1$ (dừng ở $k=9$), tốc độ $\gamma^k$ và chi phí so với giải hệ.

**Không rút ra được từ trang chiếu (L04-2-10): lặp có lợi khi nào.**
- Dòng cuối nay ghi "xe đua $\tfrac23<9$, giải hệ rẻ hơn". Như vậy trên ví dụ chung, lặp thua giải hệ.
- Trang không có câu nào cho trường hợp lặp thắng: $n$ lớn, hoặc đồ thị chuyển thưa.
- Sinh viên chỉ tự suy được nếu nhận ra hai điều. Một là công thức "Số lượt" không chứa $n$. Hai là ngưỡng hòa vốn $\tfrac{2n}{3m}$ tăng theo $n$. Trang không nói ra điều nào.
- Mạch mở đầu có các ứng dụng hàng nghìn trạng thái (L04-1-07), nhưng L04-2-10 không nối về đó.

Kết quả: phần "vì sao cần" của ý đồ phải dựa vào suy luận ngoài trang.

### 2. Thuật toán ĐÁNH-GIÁ-LẶP (hàm con QUÉT-ĐỒNG-BỘ)

**Ý tưởng trong một câu.** Thế bảng hiện có vào vế phải phương trình Bellman của $\pi$ để được bảng mới. Lặp lại tới khi một lượt gần như không đổi bảng.

**Các bước, kể bằng lời:**
1. Bắt đầu từ bảng toàn 0.
2. Quét đồng bộ. Với mỗi trạng thái, lấy trung bình của "thưởng cộng $\gamma$ lần giá trị ô kế". Trọng số là xác suất chọn hành động, rồi xác suất chuyển. Mọi ô đọc giá trị ô kế từ cùng một bảng cũ, bảng này giữ nguyên suốt lượt. Ô kết thúc đọc là 0.
3. Đo thay đổi lớn nhất giữa bảng mới và bảng cũ. Đó là phần dư.
4. Nếu phần dư không quá ngưỡng $(1-\gamma)\varepsilon$: trả bảng cũ với nhãn "đạt ngưỡng". Sai số của bảng này không quá $\varepsilon$.
5. Nếu đã hết ngân sách số lượt: trả bảng với nhãn "hết ngân sách".
6. Nếu chưa dừng: nhận bảng mới làm bảng hiện có rồi quét tiếp.

**Vì sao giải được vấn đề:**
- $v_\pi$ đứng yên dưới $T_\pi$, còn $T_\pi$ co. Vì vậy mỗi lượt sai số giảm ít nhất $\gamma$ lần: $\tfrac72\to\tfrac32\to\tfrac34$ (L04-2-05, hình L04-2-09).
- Phần dư chia cho $1-\gamma$ chặn sai số, nên dừng được mà không cần biết $v_\pi$ (L04-2-04).
- Trên $\pi_1$, thuật toán dừng ở $k=9$ với sai số thật $\tfrac3{512}<0{,}01$ (L04-2-07).

**Khác giải hệ ở đâu:**
- Không đảo ma trận. Kết quả là nghiệm xấp xỉ, sai số chọn trước.
- Mỗi lượt tốn $O(n^2m)$. Số lượt tăng nhanh khi $\gamma\to1$: 9 lượt ở $\gamma=0{,}5$, 157 lượt ở $\gamma=0{,}95$ (L04-2-10).
- Lặp rẻ hơn hay đắt hơn giải hệ: chỉ có câu trả lời cho xe đua là đắt hơn (xem mục 1).

**Chỗ phải đoán:**
- **L04-2-07, ô vàng.** Các ô $W$ ở dòng 0 đến 8 và ô "đạt ngưỡng" cùng tô vàng nhưng mang hai nghĩa khác nhau, và không có chú giải. Đọc kỹ thì thấy ô $W$ dòng 9 không tô, nên đoán được "vàng = bảng được nhận". Ô "đạt ngưỡng" vẫn lẫn nghĩa.
- **L04-2-07 và L04-2-10, đếm lượt.** Bảng chạy tay có 10 dòng, dòng nào cũng có một lần quét, kể cả dòng $k=9$. Vậy thuật toán gọi QUÉT-ĐỒNG-BỘ 10 lần. Trong khi đó L04-2-10 và L04-3-01 nói "9 lượt". Sinh viên phải tự hiểu "9 lượt" là số lần quét để có $V_9$, còn lần quét thứ 10 chỉ để đo $\Delta$.
- **L04-2-06 và L04-2-08, Quá nhiệt.** Listing ghi "$V(s')=0$ khi $s'$ kết thúc", tức ô kết thúc không nằm trong bảng. L04-2-08 lại ghi "Quá nhiệt: một ô cố định bằng 0", tức ô này nằm trong bảng. Sinh viên không biết $n$ là 2 hay 3.
- **L04-2-07, dòng cuối** "Cột $V$ tăng từ $V_1\ge V_0$ (đơn điệu (a)), dưới $v_{\pi_1}$":
  - Ngoặc "(đơn điệu (a))" đứng sát "$V_1\ge V_0$", dễ đọc thành "$V_1\ge V_0$ là do (a)". Thật ra $V_1\ge V_0$ đúng vì thưởng của $\pi_1$ dương; (a) chỉ lo phần lan từ cặp đầu ra các cặp sau.
  - Vế "dưới $v_{\pi_1}$" không có lý do. Lý do là $V_0\le v_{\pi_1}$ rồi áp (a).

### 3. Các công thức chính

| Công thức (trang) | Kể lại bằng lời, chỉ từ mặt trang | Mức |
|---|---|---|
| $T_\pi V$ (L04-2-01) | (1) màu tím: xác suất $\pi$ chọn $a$; $\pi_1$ chọn chắc một hành động. $p$: xác suất chuyển, ở $\pi_1$ là $\tfrac12$. (2) màu cam: thưởng. (3): $\gamma$ nhân giá trị ô kế, lấy từ bảng vào. Kết quả là một ô của bảng ra. Thay số: $(\tfrac72;\tfrac52)=(2+\tfrac12\cdot3;\,1+\tfrac12\cdot3)$, với $3=\tfrac12\cdot\tfrac72+\tfrac12\cdot\tfrac52$. Vậy $v_{\pi_1}$ đứng yên. | Đủ |
| $\lVert U-V\rVert_\infty$ (L04-2-02) | Độ lệch lớn nhất giữa hai bảng, dùng để đo "gần $v_\pi$ hơn". Hình: $(4;0)$ so với $0$ cho độ lệch 4. | Đủ |
| (a) đơn điệu (L04-2-02; dòng (2) ở L04-2-03) | Bảng vào lớn hơn ở mọi ô thì bảng ra lớn hơn ở mọi ô, vì $P_\pi\ge0$. Hình có sẵn $T_{\pi_1}U=(3;2)\ge T_{\pi_1}0=(2;1)$ nhưng không ghi đó là (a). Lần dùng: L04-2-07. | Đủ; phải tự nối |
| (b) co; dòng (1)–(3) ở L04-2-03 | Lấy hiệu thì thưởng triệt tiêu ($r_{\pi_1}=(2;1)$). $P_\pi$ lấy trung bình độ lệch, tổng mỗi hàng không quá 1. Rồi nhân $\gamma$. Thay số: $\tfrac12(\tfrac12\cdot4+\tfrac12\cdot0)(1;1)=(1;1)\le\tfrac12\cdot4$. | Đủ. Chữ "không quá 1" chưa có ví dụ, vì ở $\pi_1$ mỗi hàng có tổng đúng 1. |
| Phần dư chặn sai số (L04-2-04) | (1) $\Delta_\pi(V)$: thay đổi sau một lần áp $T_\pi$, đo được. (2) Chia cho $1-\gamma$, tức nhân 2. Trục số ô Mát: $\Delta=2$; đoạn còn lại $\tfrac32\le\gamma\cdot\tfrac72$; cả đoạn $\tfrac72\le2+\tfrac74$. Bước chuyển vế "$\tfrac72\le2\cdot2=4$" sinh viên phải tự ghép từ "(2) nhân 2". | Đủ; một bước tự ghép |
| $V_{k+1}=T_\pi V_k$ (L04-2-05) | Mọi ô đọc cùng bảng cũ. $V_2(\mathrm M)=2+\tfrac12(\tfrac12\cdot2+\tfrac12\cdot1)=\tfrac{11}4$. | Đủ |
| $\eta=(1-\gamma)\varepsilon$ (L04-2-06, L04-2-07) | Ngưỡng phần dư để sai số không quá $\varepsilon$. Thay số: $0{,}01\Rightarrow0{,}005$. Cột "chặn: $2\Delta$" là $\Delta/(1-\gamma)$, nhưng trang không ghi dạng chung. | Đủ |
| $\gamma^k$ (L04-2-09) | Sau $k$ lượt, sai số không quá $\gamma^k$ lần sai số đầu. Hình tách chặn "cần $v_\pi$" khỏi chặn "đo được", có thẻ "khít". | Đủ |
| $(T_{\pi_{\mathrm{ch}}}V)(\mathrm M)=1+V(\mathrm M)$ (L04-2-09) | $\gamma=1$, luôn chậm ở Mát: không số nào thỏa $x=1+x$, nên không có điểm bất động. | Đủ |
| $\Delta(V_k)\le\gamma^k\Delta(V_0)$; số lượt (L04-2-10) | Phần dư cũng co. Số lượt bằng log của "phần dư đầu chia ngưỡng", chia cho log của $1/\gamma$. Thay số: $\log400/\log2\approx8{,}6$, nên $k=9$. Nhãn "chặn: 73 lượt" phải tự tính: $\gamma=0{,}9$, $\eta=10^{-3}$, $\log2000/\log\tfrac1{0{,}9}\approx72{,}1$. | Đủ; 73 phải tự tính |
| $O(n^2m)$, $\tfrac{2n}{3m}$ (L04-2-10) | $m$ là số hành động. $\tfrac{2n}{3m}$ là số lượt hòa vốn với giải hệ. Xe đua: $\tfrac23<9$, nên giải hệ rẻ hơn. Khi nào lặp rẻ hơn: **không rút ra được từ trang chiếu** (xem mục 1). | Đủ cho ví dụ; thiếu kết luận chung |

---

## Các đề xuất lần trước đã được thực hiện đến đâu

| Đề xuất trước | Đã làm | Đánh giá |
|---|---|---|
| 1. L04-2-10 và L04-2-08: trả lời "lặp có lợi khi nào" | **Làm một phần.** Dòng cuối nay là "xe đua $\tfrac23<9$, giải hệ rẻ hơn". Nhãn hình đổi thành "chặn: 73 lượt". **Chưa làm:** mục "chỉ duyệt $s'$ có $p>0$" ở L04-2-08; ghi chú $O(n^2)$ cho $\pi$ tất định; đổi nhãn "Phương sai"; ghi "10 lần quét" ở hàng Xe đua. Dòng CartPole bị bỏ, chứ không được bổ sung số lượt như đề xuất. | Câu kết luận trung thực, nhưng chỉ trả lời được nửa âm của câu hỏi. Nửa dương (lặp thắng khi $n$ lớn hoặc chuyển thưa) mất hẳn khỏi trang. Đây vẫn là điểm trừ lớn nhất của mạch. |
| 2. L04-2-07: sửa lý do của cột $V$, chú giải ô vàng | **Làm một phần.** Dòng cuối có thêm "$V_1\ge V_0$". Ô vàng vẫn chưa có chú giải. | Lỗi logic đã hết: với chọn đều (L04-2-12), $V_1\not\ge V_0$, nên câu có điều kiện không còn mâu thuẫn. Còn ngoặc "(đơn điệu (a))" đặt sai chỗ, và "dưới $v_{\pi_1}$" chưa có lý do. |
| 3. L04-2-04: "MDP hữu hạn", nhãn $v_{\pi_1}=T_{\pi_1}v_{\pi_1}$, bước chuyển vế | **Chưa làm.** | Giả thiết vẫn ghi "$0\le\gamma<1$". Hình vẫn dừng ở $\tfrac72\le2+\tfrac74$. |
| 4. L04-2-05: bỏ ô "sai số $V_2$: 3/4" | **Chưa làm.** | Ô này vẫn lơ lửng giữa hai cây, trùng với dòng cuối trang. |
| 5. L04-2-01: vẽ "Bảng vào, bảng ra" | **Chưa làm.** | Khái niệm điểm bất động vẫn chỉ có chữ. |
| 6. Tinh chỉnh (Quá nhiệt, nhãn (a), "không quá 1", trả $W$) | **Chưa làm**, trừ một ý: L04-2-08 có câu "Trả $V$, bảng mà chặn phần dư áp dụng". | Câu này trả lời được vì sao trả $V$. Ba tinh chỉnh còn lại vẫn mở. |

---

## Kiểm trình tự NT-RL-14

### Bài toán 1: đánh giá chính sách (mạch này)

| Bước | Trang | Kết quả |
|---|---|---|
| Giới hạn của Bài 03 | L04-1-02, L04-1-05 | Đạt. "Trên: tuyến tính; một ẩn mỗi trạng thái"; $\tfrac23n^3$; "Dưới: có max; chỉ kiểm bảng cho sẵn; chưa rõ có nghiệm". |
| 1. Bài toán | L04-1-05 | Đạt. |
| 2. Ví dụ chung | L04-1-06 | Đạt. Xe đua; $v_{\pi_1}=(\tfrac72;\tfrac52)$ dùng xuyên suốt mạch. |
| 3. Ứng dụng có nguồn | L04-1-07 | Đạt: Golabi, Rust, Simão. |
| 4. Tính chất | L04-2-01 → L04-2-04 | Đạt: điểm bất động, đơn điệu và co, phần dư chặn sai số. |
| 5. Ý tưởng, một cập nhật tính tay | L04-2-05 | Đạt: $V_2(\mathrm M)=\tfrac{11}4$. |
| 6. Listing, hàm con có tên | L04-2-06 | Đạt: hai thủ tục, cột trái 12 dòng. |
| 7. Chạy tay hiện dần, ngay sau listing | L04-2-07 | Đạt. Đã kiểm lại $V_8=(3{,}488;2{,}488)$, $\Delta_8=\tfrac3{512}>0{,}005$, $\Delta_9=\tfrac3{1024}\le0{,}005$, $\lVert V_9-v_{\pi_1}\rVert_\infty=\tfrac3{512}$. |
| 8. Cài đặt, không mã | L04-2-08 | Đạt, nhưng trang chỉ có 3 mục và điểm Quá nhiệt lệch listing. |
| 9. Đánh giá | L04-2-09, L04-2-10 | Đạt: điểm bất động, điều kiện hội tụ (phản ví dụ $\gamma=1$), chệch–phương sai, chi phí. Đã kiểm lại các cột 9, 70, 157: sai số thật $1{,}5\cdot0{,}5^{k-1}$, $13{,}5\cdot0{,}9^{k-1}$, $28{,}5\cdot0{,}95^{k-1}$. Đã kiểm chặn 73. |
| 10. Cải tiến | Mạch 3 (L04-3-01 "Đồng bộ, 9 lượt") | Đạt; giới hạn được nêu bằng một con số. |
| Câu hỏi, bài tập | L04-2-11, L04-2-12 | Đạt. Đã kiểm $v_{\pi_{\mathrm{deu}}}=(\tfrac{24}{17};-\tfrac{84}{17})$ thỏa phương trình Bellman. |

### Bài toán 2: điều khiển (đối chiếu, không chấm)

- Mạch 4 đi đủ các bước theo thứ tự L04-4-01 → L04-4-15: bài toán, ví dụ, ứng dụng CartPole, định lý cải thiện, ý tưởng tham lam, listing, chạy tay, cài đặt, hội tụ, chi phí, câu hỏi, bài tập.
- Cải tiến ở mạch 3 và mạch 5. Lặp giá trị mở bằng một con số ("quét 9 lượt … $\pi_1$ từ lượt 1"). Lặp chính sách tổng quát và quy hoạch động bất đồng bộ ("736 lượt × 324 ô") đi vòng rút gọn.
- Bài tập tổng hợp có "Lời giải:" ở L04-5-14, cuối mạch nội dung cuối.
- Sự tồn tại của $v_*$ được chứng minh qua chính sách ổn định (L04-4-11 (c), L04-4-12). Mạch 2 không nhắc $v_*$.

### Ranh giới với Bài 02–03

- Mạch không định nghĩa lại MDP, $v_\pi$ hay phương trình Bellman. Phần tử mới là $T_\pi$ và phần dư.
- Giả thiết khớp ghi chú ở L04-2-02, L04-2-09 và ở Đầu vào của L04-2-06 (hàm động lực).
- **Còn lệch:** L04-2-04 chỉ ghi "$0\le\gamma<1$", thiếu "MDP hữu hạn".

---

## Điểm trừ theo tiêu chí

**Ý đồ của mạch**
- **L04-2-10.** Trang kết luận "giải hệ rẻ hơn" trên ví dụ chung nhưng không nêu điều kiện để lặp có lợi. Mạch mở bằng lời hứa "tính $v_\pi$ không giải hệ" (L04-2-01) và đóng lại mà không có lý do giữ lời hứa đó. Hai ý còn thiếu:
  - Số lượt không phụ thuộc $n$, còn ngưỡng hòa vốn tăng theo $n$.
  - Khi chuyển thưa, mỗi lượt chỉ tốn cỡ số cạnh. Ý này lẽ ra nằm ở L04-2-08.

**Hiểu trực quan thuật toán** (chỉ tinh chỉnh)
- L04-2-07: ô vàng chưa có chú giải; ô "đạt ngưỡng" dùng chung màu với ô "bảng được nhận".
- L04-2-07 và L04-2-10: "$k=9$, 9 lượt" trong khi có 10 lần gọi QUÉT-ĐỒNG-BỘ.
- L04-2-06 và L04-2-08: hai trang mâu thuẫn về việc Quá nhiệt có nằm trong bảng hay không.

**Mạch dẫn dắt**
- Không lệch trình tự.
- Tinh chỉnh: L04-2-03 có tiêu đề "tính co" nhưng dòng (2) chứng minh tính đơn điệu.
- Ranh giới: L04-2-04 thiếu "MDP hữu hạn".

**Trực quan hóa**
- L04-2-01: "Bảng vào, bảng ra; điểm bất động" vẫn chỉ là chữ. Đây là khái niệm nền của cả mạch mà không có hình.
- L04-2-05: ô "sai số $V_2$: 3/4" trùng với dòng cuối trang.
- L04-2-07: ô vàng chưa có chú giải.
- L04-2-10: hai cột tô vàng ($\gamma=0{,}5$ và $\gamma=0{,}9$) không có chú giải. Ngưỡng hòa vốn, ý chính của trang, không xuất hiện trong hình.

**Liên kết ví dụ–toán** (chỉ tinh chỉnh)
- L04-2-04: thiếu dòng "$\tfrac72\le4$".
- L04-2-07: tiêu đề cột "chặn: $2\Delta$" không ghi $\Delta/(1-\gamma)$.
- L04-2-10: $O(n^2m)$ chưa ghi rằng với $\pi$ tất định chỉ còn $O(n^2)$, như L04-5-08 dùng.

**Cân bằng trực giác–chứng minh**
- L04-2-07: ngoặc "(đơn điệu (a))" đặt sát $V_1\ge V_0$, dễ hiểu ngược. Vế "dưới $v_{\pi_1}$" chưa có lý do. Đây là tinh chỉnh, không còn sai.

**Từ lý thuyết đến thuật toán**
- Không có điểm trừ. Mỗi dòng listing gắn với co, phần dư, ngưỡng, bảo đảm dừng hoặc ô kết thúc.

---

## Đề xuất (theo thứ tự ưu tiên, không thêm trang)

### 1. L04-2-10 và L04-2-08: trả lời "lặp có lợi khi nào"

**L04-2-10, hàng "Số lượt":** thêm ba âm tiết "không chứa $n$" sau công thức.

**L04-2-10, dòng cuối:** đổi thành
> Hòa vốn $\tfrac{2n}{3m}$ lượt, tăng theo $n$: $n$ lớn thì lặp rẻ hơn; xe đua $\tfrac23<9$: giải hệ rẻ hơn.

**Hình L04-2-10:** thêm một vạch ngang nét gạch ở mức 108, ghi "hòa vốn khi $n=324$, $m=2$" (cỡ CartPole đã nêu ở L04-1-08).
- Các cột 9, 12, 18, 30, 70 nằm dưới vạch, cột 157 vượt vạch.
- Sinh viên nhìn một lần là thấy: dưới vạch thì lặp rẻ hơn, $\gamma$ sát 1 thì vượt vạch.
- Thêm chú giải một dòng: "vàng: xe đua ($\gamma=\tfrac12$) và chặn".

**Hàng "Mỗi lượt":** ghi "$O(n^2m)$; $\pi$ tất định: $O(n^2)$" cho khớp L04-5-08.

**Nếu trang vượt trần 30 âm tiết** (trang có hình): đổi nhãn hàng "Phương sai" thành "Chệch, phương sai" để không phải thêm dòng. Gộp hàng "Phần dư" vào hàng "Số lượt" thành "vì (b): $\Delta$ giảm $\gamma$ lần mỗi lượt". Hàng "Xe đua" là dòng thay số, nên giữ.

**L04-2-08:** trang mới có 3 mục, còn chỗ cho mục thứ tư:
> Chỉ duyệt $s'$ có $p>0$: mỗi lượt cỡ số cạnh; xe đua 6 cạnh.

Đồng thời sửa mục đầu cho khớp listing:
> Quá nhiệt: không nằm trong bảng, luôn đọc 0.

### 2. L04-2-07: sửa dòng cuối và chú giải ô vàng

**Dòng cuối** đổi thành:
> $V_1=(2;1)\ge V_0$, rồi (a): cột $V$ tăng; $V_0\le v_{\pi_1}$, rồi (a): cột $V$ dưới $v_{\pi_1}$.

Dòng này đủ 4 ký hiệu nội dòng. Phần "$\lVert V_9-v_{\pi_1}\rVert_\infty=\tfrac3{512}$" chuyển vào ô "đạt ngưỡng" thành "đạt ngưỡng; sai số thật $\tfrac3{512}$".

**Ô vàng:**
- Thêm mũi tên chéo nhỏ từ ô $W$ dòng $k$ sang ô $V$ dòng $k+1$, ghi "nhận bảng". Dòng 9 không có mũi tên.
- Ô "đạt ngưỡng" đổi sang viền lục, không nền vàng.

**Đếm lượt:** ở hàng "Xe đua" của L04-2-10 ghi "$k=9$; lần quét thứ 10 chỉ đo $\Delta$".

### 3. L04-2-04: hoàn tất hình trục số và giả thiết

- Đổi "$0\le\gamma<1$:" thành "MDP hữu hạn, $\gamma<1$:".
- Nhãn vạch $\tfrac72$ ghi "$v_{\pi_1}=T_{\pi_1}v_{\pi_1}$".
- Ngoặc dưới ghi "$\tfrac72\le2+\tfrac74\Rightarrow\tfrac72\le2\cdot2$". Hình khi đó mang đủ ba bước của "Ý tưởng chứng minh": chèn, tính co, chuyển vế.

### 4. L04-2-01: vẽ "bảng vào, bảng ra"

Thay câu "Trực quan." (khoảng 13 âm tiết) bằng một hình nhỏ cạnh dòng thay số, để trang có hình vẫn dưới trần 30:
- Hai hàng, mỗi hàng gồm một bảng hai ô (Mát, Nóng) → mũi tên $T_{\pi_1}$ → một bảng hai ô.
- Hàng trên: $(0;0)\to(2;1)$.
- Hàng dưới: $(\tfrac72;\tfrac52)\to(\tfrac72;\tfrac52)$, có mũi tên vòng ghi "điểm bất động (fixed point)".

Hàng trên chính là $V_1$ của L04-2-05, nên hình này mở sẵn trang ý tưởng.

### 5. L04-2-05: bỏ ô "sai số $V_2$: 3/4"

Dòng "Sai số $\tfrac72\to\tfrac32\to\tfrac34$: tính co" đã đủ. Nếu muốn giữ con số trong hình, ghi "$\tfrac34$" nhỏ ngay dưới mỗi thẻ $V_2$.

### 6. Tinh chỉnh

- **L04-2-02:** thêm nhãn trong hình "$(3;2)\ge(2;1)$: (a)", để (a) có trực giác ngay trên trang phát biểu.
- **L04-2-03:** cạnh mục 3, ghi "hàng có cạnh vào Quá nhiệt: tổng $<1$", để giải thích chữ "không quá".
- **L04-2-07:** đổi tiêu đề cột "chặn: $2\Delta$" thành "chặn: $\Delta/(1-\gamma)=2\Delta$".

---

## Câu hỏi cho tác giả

1. **`deck_lint.py` đếm chữ trong ô bảng ở L04-2-10 thế nào?** Đếm tay, trang này đã cỡ 35–40 âm tiết, trên trần 30 của trang có hình. Nếu không gộp được như đề xuất 1 thì phải tách trang. Deck hiện có 70 trang, kể cả "Tài liệu tham khảo", nên còn chỗ cho 2 trang. Tôi không trừ điểm vì việc này.
2. **Chuẩn $\lVert\cdot\rVert_\infty$ đã có ở Bài 03 chưa?** Câu hỏi còn mở từ các vòng trước. Nếu chưa, L04-2-02 có hai phần tử mới. Tôi không trừ điểm.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa 8 và 9: mục đích và cơ chế (co, phần dư) kể lại được từ trang, nhưng L04-2-10 chỉ kết luận "xe đua: giải hệ rẻ hơn"; lặp có lợi khi nào phải suy ngoài trang. |
| Hiểu trực quan thuật toán | 9 | 9: ý tưởng, các bước, lý do hội tụ (L04-2-05) và lý do dừng (L04-2-04) kể được bằng lời, khớp listing và chạy tay; ô vàng, cách đếm lượt và Quá nhiệt chỉ là tinh chỉnh. |
| Mạch dẫn dắt | 9 | 9: đủ mười bước NT-RL-14 đúng thứ tự, mỗi trang đẩy câu hỏi thêm một bước; chỉ còn thiếu "MDP hữu hạn" ở L04-2-04 và tiêu đề L04-2-03 hẹp hơn nội dung. |
| Trực quan hóa | 8,5 | Giữa 8 và 9: trục số, cây một bước, cột sai số và cột số lượt mang ý chính; khái niệm điểm bất động (L04-2-01) vẫn chỉ là chữ, ngưỡng hòa vốn không có trong hình L04-2-10, ô vàng L04-2-07 chưa có chú giải. |
| Liên kết ví dụ–toán | 9 | 9: mọi công thức chính có số hạng mang nghĩa và dòng thay số xe đua, kể cả nay có kết luận $\tfrac23<9$; còn lại là tinh chỉnh ($\tfrac72\le4$, $2\Delta=\Delta/(1-\gamma)$, $O(n^2)$ cho $\pi$ tất định). |
| Cân bằng trực giác–chứng minh | 9 | 9: co, phần dư, hội tụ $\gamma^k$ và phản ví dụ $\gamma=1$ đều có trực giác trên ví dụ và ý tưởng chứng minh; tiền đề $V_1\ge V_0$ đã thêm, chỉ còn ngoặc "(a)" đặt sai chỗ và vế "dưới $v_{\pi_1}$" chưa có lý do. |
| Từ lý thuyết đến thuật toán | 9 | 9: mỗi dòng của ĐÁNH-GIÁ-LẶP và QUÉT-ĐỒNG-BỘ gắn với tính co, phần dư, ngưỡng $\eta=(1-\gamma)\varepsilon$, bảo đảm dừng hoặc ô kết thúc, và L04-2-08 giải thích vì sao trả $V$. |
