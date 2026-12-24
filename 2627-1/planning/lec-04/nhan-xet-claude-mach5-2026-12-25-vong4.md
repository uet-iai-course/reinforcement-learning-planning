# Nhận xét của Claude CLI (thay Codex): mạch 5 "Lặp giá trị và các biến thể", Bài 04 (2026-12-25)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html` tại `90c014e` cộng thay đổi chưa commit; 15 trang (L04-5-00, L04-5-01, L04-5-02, L04-5-03, L04-5-04, L04-5-05, L04-5-06, L04-5-07, L04-5-08, L04-5-09, L04-5-10, L04-5-11, L04-5-12, L04-5-13, L04-5-14).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach5-2026-12-24-vong3.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,07).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Lặp giá trị và các biến thể" (mạch 5) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html#/5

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
Ảnh đính kèm là 15 trang của phần này, đúng thứ tự trình chiếu (L04-5-00, L04-5-01, L04-5-02, L04-5-03, L04-5-04, L04-5-05, L04-5-06, L04-5-07, L04-5-08, L04-5-09, L04-5-10, L04-5-11, L04-5-12, L04-5-13, L04-5-14), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L04-5-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét bản sửa: Mạch 5 "Lặp giá trị và các biến thể" (L04-5-00 → L04-5-14)

Tôi đã đọc 15 ảnh, `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`. Tôi tính lại mọi con số mới hoặc vừa chuyển chỗ, và không thấy lỗi tính nào:

- **L04-5-01.** Đánh giá luôn chậm từ $v_{\pi_{nh}}$ có sai số 0,0105 ở lượt 8 và 0,0052 ở lượt 9. Bảng $V_1=(2/3;-5/3)$ cho tham lam ra π₁. Các giá trị 4/3 và 7/4 đúng.
- **L04-5-05.** Cả bảng đúng. Dòng dừng đúng: Δ\*(V₂) = 7/8, sai số thật 7/4, 2γε/(1−γ) = 4.
- **L04-5-08.**
  - Vòng ℓ = 2 viết trong chú thích đúng: luôn chậm, rồi (2/3; −5/3) → (4/3; 3/4), rồi tham lam ra π₁ (Mát: 121/48 > 5/3).
  - Số vòng đúng: ℓ = 2 cần 7 vòng (sai số mỗi vòng nhân ¼), ℓ = 3 cần 5 vòng (nhân ⅛).
  - Chi phí đúng: 13·2 = 26, 7·(2+1) = 21, 5·(2+2) = 20, đơn vị n².
- **L04-5-09.** Ba dải số và các sai số 3/8, 33/128, 43/128 đúng.
- **L04-5-10.** Bậc thang 7/2 → 3/2 → 5/8 (tỉ số ×3/7 và ×5/12) đúng; phản ví dụ 8/3, thiếu 5/6, đúng.
- **L04-5-14.** Lời giải với c = 13 đúng.

Tôi vẫn không kiểm được con số 736 lượt trên CartPole.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Lặp chính sách ở mạch 4 đánh giá mỗi chính sách tới hội tụ. L04-5-01 cho thấy cái giá của việc đó. Ở vòng 2, đánh giá luôn chậm mất 9 lượt quét, trong khi chính sách tham lam đã là π₁ từ lượt 1. Như vậy 8 lượt sau không đổi gì cho chính sách.

Mạch này bớt dần phần đánh giá thừa:
- lặp giá trị: lấy cực đại ngay trong mỗi lượt; tính co của T\* bảo đảm hội tụ và cho chặn sai số;
- so sánh chi phí với lặp chính sách: trên CartPole hai bên gần ngang nhau;
- lặp chính sách tổng quát: mỗi vòng chỉ quét ℓ lượt;
- quy hoạch động bất đồng bộ: thay vì 736 lượt × 324 ô, mỗi bước chỉ gán một ô do lịch chọn.

Tôi kể được ý đồ từ L04-5-01, L04-5-07 và L04-5-09. Còn hai chỗ chưa trọn:
- **Phải đoán (L04-5-01).** "Quét 9 lượt đánh giá" giả định lặp chính sách đánh giá bằng lượt quét. Lặp chính sách ở mạch 4 lại giải hệ (L04-4-07). Người đọc phải tự hiểu rằng đây là đánh giá kiểu mạch 2, khởi động từ $v_{\pi_{nh}}$.
- **Lợi riêng của lịch tự do: không rút ra được từ trang chiếu (L04-5-09).** Câu "gán trước ô cần" không có gì trên hình minh họa. Hình chỉ cho thấy tại chỗ tốt hơn đồng bộ, còn lịch bất kỳ vẫn hội tụ.

### 2. Các phương pháp

**Lặp giá trị** (L04-5-01 → L04-5-07)

- *Ý tưởng:* trong mỗi lượt, mỗi ô lấy ngay hành động tốt nhất theo bảng hiện có, không theo một chính sách cố định.
- *Các bước:*
  - Tính giá trị nhìn trước cho mọi cặp trạng thái–hành động.
  - Mỗi ô nhận giá trị lớn nhất. Hành động đầu tiên đạt cực đại được ghi làm chính sách tham lam.
  - Đo phần dư: ô thay đổi nhiều nhất là bao nhiêu.
  - Nếu phần dư không quá ngưỡng, trả bảng cũ cùng chính sách tham lam, nhãn "đạt ngưỡng". Nếu hết ngân sách, trả với nhãn "chưa đạt". Nếu không, nhận bảng mới và quét tiếp.
- *Vì sao giải được bài toán:*
  - Lấy cực đại vẫn co γ lần (L04-5-03).
  - $v_*$ tồn tại nhờ chính sách ổn định của mạch 4, và là điểm bất động duy nhất nhờ tính co (L04-5-06a).
  - Do đó bảng tiến về $v_*$, và phần dư nhân 2 chặn được sai số. Hình cột cho thấy chặn khít ở lượt 2.
- *Khác lặp chính sách:* không giải hệ và không đánh giá tới hội tụ. Đổi lại, chính sách trả về "chưa chứng nhận" (L04-5-04, L04-5-07). Trên mặt phẳng, các chấm rỗng là những bảng chưa phải giá trị của chính sách nào.
- **Phải đoán (L04-5-01).** Số 4/3 nay có nhãn "ch", nhưng trang chưa nói đó là giá trị mà đánh giá luôn chậm cho ra. Trang cũng chưa nói lượt 1 của hai cách là trùng nhau, và chúng chỉ tách nhau ở lượt 2.
- **Chặn "‖v\* − v_{π_V}‖ ≤ 2γε/(1−γ)": không rút ra được từ trang chiếu (L04-5-05).**
  - Chặn này xuất hiện lần đầu ngay trên trang chạy tay, ở dạng đã thay số (= 4).
  - Không có phát biểu, lý do hay chỗ đứng ở trang Hội tụ (L04-5-06) và trang So sánh (L04-5-07).
  - Ví dụ duy nhất có π_V = π₁, tức là tối ưu. Vì vậy người đọc không thấy "chưa chứng nhận" có thể dẫn tới điều gì.

**Lặp chính sách tổng quát** (L04-5-08)

- *Ý tưởng:* xen kẽ cải thiện tham lam với ℓ lượt đánh giá theo chính sách vừa chọn. ℓ = 1 là lặp giá trị; ℓ → ∞ là lặp chính sách.
- *Các bước:*
  - Tham lam theo bảng; bước này tính Q, tốn n²m.
  - Lấy cực đại của Q làm lượt đầu, chính là T\*V và dùng lại Q.
  - Quét thêm ℓ − 1 lượt theo π, mỗi lượt tốn n².
  - Lặp K vòng.
- *Vì sao có lợi:* lượt theo π rẻ hơn lượt cực đại. Dòng chú thích "26; 21; 20 (×n²)" cho thấy ℓ ở giữa rẻ hơn. Cách cộng ra 3 và 4 phải tự ghép từ hai chú thích n²m và n².
- *Một vòng trên xe đua:* có lại, ở dòng chú thích ℓ = 2. Số 4/3 ở đây trùng với số 4/3 của L04-5-01, nhưng trang không chỉ ra.
- **Khi nào dừng: không rút ra được từ trang chiếu (L04-5-08).**
  - Listing chạy đủ K vòng, không có phép kiểm dừng.
  - Các con số "13, 7, 5 vòng tới 10⁻³" đo bằng khoảng cách tới $v_*$, mà thuật toán không biết $v_*$.
- **Mâu thuẫn bề mặt (L04-5-08).** Hình ghi "tổng gần bằng" dưới 13, 14, 15 lượt, còn chú thích ghi chi phí 26, 21, 20. Người đọc dễ hiểu nhầm là chi phí gần bằng nhau.

**Quy hoạch động bất đồng bộ** (L04-5-09 → L04-5-11)

- *Ý tưởng:* mỗi bước chỉ gán lại một ô σ_t do lịch chọn; các ô khác giữ nguyên.
- *Các bước:* lịch chọn ô. Ô đó nhận giá trị nhìn trước tính từ bảng hiện thời, dạng cực đại hoặc dạng theo π. Sang bước sau.
- *Vì sao giải được bài toán:*
  - Ô vừa gán lệch không quá γ lần độ lệch lớn nhất. Sau một đoạn lịch phủ đủ mọi ô, cả bảng co lại; bậc thang cho tỉ số ×3/7 và ×5/12.
  - Mỗi ô phải được gán vô hạn lần. Phản ví dụ: Nóng giữ 0 thì Mát dừng ở 8/3, thiếu 5/6.
- *Khác lặp giá trị:* không chờ hết một lượt. Cùng 6 lần gán, tại chỗ cho 0,26, đồng bộ cho 0,375. Dải "lịch bất kỳ" có nhãn "vẫn hội tụ", nên nay đọc đúng vai trò.
- **"Gán trước ô cần": không rút ra được từ trang chiếu (L04-5-09)** (xem mục 1).

### 3. Các công thức chính

- **(T\*V)(s) = max_a Q_V(s,a)** (L04-5-02).
  - Q_V là giá trị khi làm a một bước rồi dùng bảng V cho phần còn lại.
  - max chọn hành động tốt nhất; kết quả là giá trị mới của ô.
  - Thay số: T\*V = T_{π_ch}V = (2/3; −5/3). Đọc được trọn.
- **Hai dòng cập nhật** (L04-5-01).
  - Dòng 1, từ V₀: max{2/3, −2/3} = 2/3, chọn chậm.
  - Dòng 2, từ V₁: max{4/3 (ch), 7/4 (nh)}. Dòng này không ghi "= 7/4", và không nói 4/3 là giá trị của đánh giá luôn chậm.
- **Ba dòng co** (L04-5-03).
  - (1): khoảng cách giữa hai cực đại không quá độ lệch lớn nhất theo từng hành động. Lý do ghi bên cạnh, "Hai hàm bất kỳ", chỉ nêu phạm vi. Hình gánh phần lý do: a\* đặt ở chỗ f đạt cực đại, có mũi tên "≤ max g".
  - (2): thưởng triệt tiêu, xác suất cộng lại không quá 1.
  - (3): ghép (1) với (2), rồi lấy cực đại theo s.
  - Chuỗi 13/12 ≤ 29/12 ≤ 25/6 đọc được.
- **Listing** (L04-5-04): Q là nhìn trước; W là cực đại thay tổng có trọng số π; Δ là phần dư Δ\*. Đọc được trọn.
- **Dòng dừng** (L04-5-05).
  - η = 1 cho ε = 2, và sai số ≤ 2·7/8 = 7/4. Đọc được.
  - Dòng thứ hai có 2γε/(1−γ) **không rõ nguồn** (xem mục 2).
- **(b) và (c)** (L04-5-06): có thay số và hình cột. Đọc được trọn.
- **Chi phí CartPole** (L04-5-07): 1,4·10⁸ so với 1,5·10⁸. Ngưỡng ε dùng để ra 736 lượt không có trên trang.
- **V ← T_πV, lặp ℓ − 1 lần** (L04-5-08). Có thay số ℓ = 2; chi phí phải tự ghép (xem mục 2).
- **V_{t+1}(σ_t) ← (TV_t)(σ_t)** (L04-5-09): lưới cho giá trị của từng lần gán. Đọc được.
- **Phản ví dụ** (L04-5-10): 2 + ¼x = x cho x = 8/3. Hệ số ¼ = ½·½ phải tự suy; đây là tinh chỉnh.

---

## Đối chiếu với nhận xét lần trước

| Trang | Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|---|
| L04-5-08 | Thêm phép kiểm dừng theo Δ\* | ✗ | Vẫn "trả (π, V) ▷ sau K vòng". |
| L04-5-08 | Ghi "lượt T_π đầu = một lượt cực đại, dùng lại Q" | ✓ | Dòng "V ← max_a Q ▷ = T\*V, dùng lại Q" làm đúng ý. Với ℓ = 1, listing gần trùng LẶP-GIÁ-TRỊ. |
| L04-5-08 | Hàng chi phí 26 · 21 · 20 | ~ | Có, nhưng nằm trong chú thích listing. Hình vẫn ghi "tổng gần bằng", nên hai chỗ đọc ngược nhau. |
| L04-5-08 | Đưa lại một vòng tính tay ℓ = 2 | ✓ (rút gọn) | Số đúng. Vòng này nằm trong chú thích, không hiện dần, nhưng đủ cho vòng rút gọn. |
| L04-5-04 | Rút chú thích, hết tràn khung | ✓ | "V sai số ≤ ε; π_V chưa chứng nhận" nằm gọn trong khung. |
| L04-5-07 | Ô "Bảo đảm" ghi chặn chính sách, kèm dòng chứng minh | ✗ → chuyển chỗ | Chặn được chuyển sang L04-5-05 ở dạng thay số = 4. Đã có số, nhưng vẫn chưa có phát biểu, chưa có lý do, và lại đứng trước chỗ lẽ ra phát biểu nó. |
| L04-5-07 | Đưa số CartPole vào bảng, ghi ε | ~ | Đã gom thành công thức hiển thị, nên hết vượt trần ký hiệu nội dòng. Ngưỡng ε của 736 lượt vẫn thiếu. |
| L04-5-07 | Nhãn "không là v_π nào" trên mặt phẳng | ✓ | Có chú giải "○ chưa chứng nhận" và nhãn "nửa khoảng cách". Đây là chỗ tốt nhất của lần sửa này. |
| L04-5-13/14 | Câu (d): lặp giá trị với c = 13, η = 1 | ✗ | Mạch vẫn chưa có ví dụ nào mà π_V kém tối ưu. |
| L04-5-14 | Rút câu "Vòng 2: …" | ✗ | |
| L04-5-01 | Ngoặc dưới "luôn chậm: 4/3", "cực đại: 7/4" | ~ | Có chỉ số ch/nh. Vẫn chưa gọi tên 4/3 và chưa ghi "= 7/4". |
| L04-5-01 | Vế trái V₂(M); ngưỡng 10⁻³ | ✗ | Tinh chỉnh. |
| L04-5-09 | Bỏ nhãn "Lợi:" | ✓ | Đã bỏ. Câu thay thế "gán trước ô cần" mất luôn dẫn chứng, nên còn trống hơn trước. |
| L04-5-09 | Dải "lịch bất kỳ", ghi "vẫn hội tụ" | ✓ | Làm đúng. |
| L04-5-09 | "Tại chỗ = mạch 3, với T\*" | ✗ | |
| L04-5-05 | Đưa câu dừng vào công thức hiển thị | ✓ | Làm tốt: ε có tên, số ký hiệu nội dòng còn 3. |
| L04-5-03 | Lý do cho dòng (1) | ✗ | |
| L04-5-10 | Nối "ô vừa gán lệch ≤ γ…" với (2) của tính co | ✗ | |
| L04-5-11 | Lời giải nói thêm về a | ✗ | |
| Bố cục | Đưa tiêu đề lên đầu trang | ✗ | L04-5-05, 11, 12, 13, 14 vẫn có khoảng trống lớn phía trên tiêu đề. |

Tóm lại, 7 đề xuất làm đủ, 4 làm một phần hoặc chuyển chỗ, 9 chưa làm. Các chỗ đã làm đều đúng, tốt nhất là mặt phẳng "chưa chứng nhận" ở L04-5-07, dòng "dùng lại Q" ở L04-5-08 và câu dừng ở L04-5-05.

Bản sửa sinh ra hai vấn đề mới:
- L04-5-05 thay số cho một kết quả chưa được phát biểu ở đâu.
- L04-5-08 có hình ("tổng gần bằng") và chú thích (26, 21, 20) nói hai điều khác nhau.

---

## Kiểm trình tự NT-RL-14

**Cả bài (chỉ để định vị, không chấm):**

| Bước | Bài toán 1: đánh giá | Bài toán 2: điều khiển |
|---|---|---|
| Giới hạn Bài 03 | ⅔n³ (L04-1-05) | có max, chỉ kiểm được bảng cho sẵn, chưa rõ có nghiệm (L04-1-02, L04-4-01) |
| Bài toán | L04-1-05 | L04-1-05, L04-4-01 |
| Ví dụ | xe đua (L04-1-06) | đổi một bước trên xe đua (L04-4-02) |
| Ứng dụng có nguồn | Golabi 1982, Rust 1987, Simão 2009 (L04-1-07) | CartPole, notebook (L04-4-03) |
| Tính chất | đơn điệu, co, phần dư (L04-2-02 → 04) | định lý cải thiện (L04-4-04, 05) |
| Ý tưởng + cập nhật tính tay | L04-2-05 | L04-4-06 |
| Listing | L04-2-06 | L04-4-07 |
| Chạy tay hiện dần | L04-2-07 | L04-4-08 |
| Cài đặt | L04-2-08 | L04-4-09 |
| Đánh giá | L04-2-09, 10 | L04-4-10 → 13 |
| Cải tiến | mạch 3: tại chỗ, thứ tự quét | **mạch 5**: lặp giá trị → tổng quát → bất đồng bộ |
| Bài tập | L04-2-12, L04-3-07 | L04-4-15, L04-5-12, tổng hợp L04-5-13/14 |

Thứ tự các cải tiến khớp yêu cầu: tại chỗ → lặp giá trị → tổng quát → bất đồng bộ.

**Vòng rút gọn trong mạch 5:**

| Cải tiến | Giới hạn bằng số | Ý tưởng + tính tay | Chỗ đổi | Một bước chạy tay | Kết quả |
|---|---|---|---|---|---|
| Lặp giá trị | ✓ 9 lượt, tham lam xong từ lượt 1 (01) | ✓ (01, 02) | ✓ hai dòng tô (04) | ✓ hiện dần (05) | ✓ (06, 07) |
| Tổng quát | ~ có n²m so với n² và CartPole 1,4 so với 1,5·10⁸, nhưng không thành một câu giới hạn | ✓ | ✓ dòng tô | ✓ chú thích ℓ = 2 (đã đưa lại) | ~ hình ghi "tổng gần bằng"; listing không có phép dừng |
| Bất đồng bộ | ✓ 736 lượt × 324 ô | ✓ | ✓ công thức σ_t | ✓ lưới | ✓ (10) |

**Các mục khác:**
- "Câu hỏi:": có ở L04-5-11.
- Bài tập không lời giải: có ở L04-5-12 (bài 04.5).
- Bài tập tổng hợp có lời giải, ở cuối mạch nội dung cuối: có ở L04-5-13 và L04-5-14.

**Ranh giới với Bài 02–03 và giả thiết:** đạt.
- T\* là toán tử mới. Q_V có từ L04-4-06. $v_*$ chỉ được nhắc lại.
- Giả thiết "MDP hữu hạn, γ < 1, biết p" có ở L04-5-04, L04-5-06 và L04-5-10.
- $v_*$ tồn tại nhờ chính sách ổn định (L04-5-06a). Chứng minh tính co ở L04-5-03 không dùng $v_*$.

**Lệch trình tự** (tính vào Mạch dẫn dắt):
- L04-5-05: thay số cho chặn chính sách trước khi chặn được phát biểu. Trong mạch, chặn này không được phát biểu ở đâu cả.
- L04-5-08: kết quả của vòng rút gọn ("tổng gần bằng") không khớp với chi phí ghi trong listing.

---

## Góp ý theo trang (ưu tiên các chỗ "không rút ra được")

Theo ước tính của tôi, deck hiện có khoảng 70 trang tính trần. Mọi đề xuất dưới đây sửa trên trang hiện có, không thêm trang.

**1. L04-5-08: phép dừng trong listing, chi phí lên hình**

Sửa listing như sau (11 dòng, dưới trần 14):
```
TỔNG-QUÁT-ℓ(p, γ, V₀, π⁽⁰⁾, ℓ, η, K)
  V ← V₀;  π ← π⁽⁰⁾                       ▷ xe đua: V₀ = v_nh
  với k = 1, …, K:
    (π, Q) ← CẢI-THIỆN-THAM-LAM(V, π)     ▷ Q: n²m
    W ← maxₐ Q;  Δ ← ‖W − V‖∞             ▷ = T*V, dùng lại Q
    nếu Δ ≤ η: trả (π, V), "đạt ngưỡng"   ▷ như LẶP-GIÁ-TRỊ
    V ← W
    lặp ℓ − 1 lần: V ← T_π V              ▷ (tô) n², thay giải hệ
  trả (π, V), "hết ngân sách, chưa đạt ngưỡng"
  ▷ ℓ = 2: luôn chậm, (2/3; −5/3) → (4/3; 3/4); π₁
  ▷ ℓ = 1: lặp giá trị; ℓ → ∞: lặp chính sách
```
- Phép dừng dùng lại chặn (c), đúng với mọi ℓ. Người đọc thấy ngay thuật toán biết khi nào dừng mà không cần $v_*$.
- Trả về cả Q từ CẢI-THIỆN-THAM-LAM, để "dùng lại Q" khớp với giao diện hàm con của mạch 4.
- Chuyển dòng "m = 2: 26; 21; 20" từ listing lên hình:
  - thay hàng "13 lượt · 14 lượt · 15 lượt / tổng gần bằng" bằng hai hàng "lượt: 13 · 14 · 15" và "chi phí (×n², m = 2): 26 · 21 · 20";
  - ngoặc dưới hàng chi phí ghi "ℓ = 3 rẻ nhất trong ba";
  - dưới điểm "giải hệ: 3 vòng" ghi "mỗi vòng ⅔n³ + n²m".
- Tinh chỉnh: cạnh dòng chú thích ℓ = 2, ghi "4/3: như L04-5-01" để nối với trang mở đầu của mạch.

**2. Chặn chính sách: cần chỗ đứng, lý do và một ví dụ có π_V kém tối ưu (L04-5-05, L04-5-07, L04-5-13, L04-5-14)**

- **L04-5-05:** bỏ dòng hiển thị thứ hai. π_V = π₁ đã có ở cột "tham lam". Trang chạy tay khi đó không phải mang một kết quả chưa phát biểu.
- **L04-5-07** (trang "So sánh", trần 60, hiện có một công thức hiển thị):
  - đổi ô "Bảo đảm" của lặp giá trị thành "bảng sai số ≤ ε; chính sách kém ≤ 2γε/(1−γ)";
  - thêm một công thức hiển thị làm dòng chứng minh: `T_{π_V}V = T_*V:\ ‖v_*−v_{π_V}‖ ≤ γ‖v_*−V‖ + γ‖V−v_{π_V}‖ ≤ 2γε + γ‖v_*−v_{π_V}‖`.
  - Dòng này chỉ dùng tính tham lam và tính co, cả hai đều đã có ở L04-5-02 và L04-5-03.
- **L04-5-13:** thêm câu "d. Lặp giá trị từ bảng 0, η = 1: dừng ở lượt nào, trả chính sách nào, kém $v_*$ bao nhiêu?". Trang lên 4 mục, dưới trần 60.
- **L04-5-14:** rút câu "Vòng 2: …" thành "Vòng 2: V = T\*V". Thêm một công thức hiển thị hiện dần:
  `(d)\ Δ_*(V_3)=23/16>1,\ Δ_*(V_4)=23/32≤1:\ trả\ V_4,\ π_V=π_1≠ luôn nhanh;\ v_*−v_{π_1}=(1/6;1/2)≤4`
- Tôi đã kiểm các số của câu (d):
  - V₁ = (−11; −12), V₂ = (−67/4; −71/4), V₃ = (−157/8; −165/8), V₄ = (−337/16; −353/16);
  - tham lam theo V₄: Mát chọn nhanh, Nóng chọn chậm (−22,78 > −23), tức π₁;
  - sai số của V₄ là 61/48 ≤ ε = 2.
- Câu (d) cho người đọc ví dụ duy nhất của bài mà lặp giá trị đạt ngưỡng nhưng trả chính sách kém tối ưu. Lặp chính sách ở vòng 2 của cùng bài thì chứng nhận được luôn nhanh. Như vậy "chưa chứng nhận" có một hệ quả cụ thể, và bài tổng hợp dùng được công cụ của mạch 5.

**3. L04-5-09: chỉ khẳng định điều hình cho thấy**

- Thay "Mỗi ô gán vô hạn lần: hội tụ; gán trước ô cần." bằng "Ý nghĩa: không chờ hết lượt; tại chỗ của mạch 3 là một lịch. Mỗi ô vô hạn lần: hội tụ."
- Khi đó mỗi vế đều có trên hình: dải tại chỗ cho 0,26 so với 0,375 của dải đồng bộ, và dải lịch bất kỳ có nhãn "vẫn hội tụ".
- Thay đổi này bớt khoảng 4 âm tiết. Theo ước tính của tôi, trang hiện sát trần 30.

**4. L04-5-01: chỉ ra chỗ hai cách tách nhau**

Trong công thức hiển thị thứ hai (không tính âm tiết):
- đặt ngoặc dưới số hạng đầu, ghi "luôn chậm: 4/3";
- ghi thêm "= 7/4" ở cuối;
- đổi tiền tố thành "V₂(M) từ V₁ = (2/3; −5/3)".

Sau đó người đọc thấy được rằng lượt 1 của hai cách trùng nhau và lượt 2 tách nhau. Tinh chỉnh thêm: ở hình, ghi "đánh giá bằng quét" cạnh trục ngang.

**5. L04-5-03:** thay "1. Hai hàm bất kỳ." bằng "a\* đạt max f: max f − max g ≤ f(a\*) − g(a\*); đổi vai." Trên hình, ghi "a\* của g: chậm" để thấy hành động đạt cực đại đổi giữa hai bảng, đúng như câu Trực quan.

**6. L04-5-10:** sửa thành "Ô vừa gán lệch ≤ γ lần lệch lớn nhất, như (2) của tính co; đoạn phủ đủ: cả bảng."

**7. L04-5-11:** thêm vào lời giải "a: thưa nhưng vô hạn lần, vẫn thỏa".

**8. L04-5-07:** ghi ngưỡng của 736 lượt, ví dụ "736 lượt (ε = …)".

**9. Bố cục:** đưa tiêu đề lên đầu trang ở L04-5-05, 11, 12, 13, 14.

**10. Tinh chỉnh L04-5-05:** gộp kiểm dừng vào cột Δ\* thành "25/3: tiếp", "29/12: tiếp", "7/8: dừng", giống bảng chạy tay của mạch 2 và mạch 4.

---

## Điểm trừ theo tiêu chí

- **Ý đồ của mạch**
  - L04-5-09: lợi riêng của lịch tự do ("gán trước ô cần") không rút ra được từ trang.
  - L04-5-01: "quét 9 lượt" phải tự nối với cách đánh giá của mạch 2.
- **Hiểu trực quan thuật toán**
  - L04-5-08: không thấy thuật toán dừng khi nào.
  - L04-5-05: chặn chính sách không có nguồn.
- **Mạch dẫn dắt**
  - L04-5-05: thay số cho một kết quả chưa phát biểu.
  - L04-5-08: hình và chú thích kết luận ngược nhau ("tổng gần bằng" so với 26, 21, 20).
- **Trực quan hóa**
  - L04-5-08: hình chưa mang chi phí; "rẻ hơn" chỉ nằm trong chú thích mã giả.
- **Liên kết ví dụ–toán**
  - L04-5-05: số hạng 2γε/(1−γ) chưa có nghĩa trên trang.
  - L04-5-08: thừa số 3 và 4 của dòng chi phí phải tự ghép.
  - L04-5-01: 4/3 chưa được gọi tên.
- **Cân bằng trực giác–chứng minh**
  - Chặn chính sách thiếu lý do, và không có ví dụ nào π_V kém tối ưu (L04-5-05, L04-5-14).
  - L04-5-03: dòng (1) chỉ có hình gánh.
- **Từ lý thuyết đến thuật toán**
  - L04-5-08: listing không gắn với chặn (c) qua phép kiểm dừng.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật.

Câu hỏi nhắc lại, chưa thấy trả lời: theo TB25, biến thể γ = 0,9 (L04-5-12) và biến thể chi phí c = 13 (L04-5-13/14, có tính tay đầy đủ) có được xem là "một cách tham số hóa" của xe đua không? Câu (d) ở góp ý 2 dùng lại đúng biến thể c = 13, không thêm biến thể mới.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8 (+0,5): vấn đề và lý do của cả mạch kể lại được từ L04-5-01, L04-5-07 và L04-5-09; lợi riêng của lịch tự do ("gán trước ô cần", L04-5-09) chưa rút ra được nên mục Kể lại chưa trọn. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8 (+0,5): lặp giá trị và bất đồng bộ kể lại được trọn, tổng quát nay có vòng tính tay và "dùng lại Q"; còn thiếu phép dừng ở L04-5-08 và nguồn của chặn chính sách ở L04-5-05. |
| Mạch dẫn dắt | 8,5 | Mốc 8 (+0,5): vòng rút gọn của tổng quát đã đủ bước chạy tay; còn L04-5-05 thay số trước khi phát biểu, và hình L04-5-08 kết luận ngược với chú thích chi phí. |
| Trực quan hóa | 8,5 | Mốc 8 (+0,5): mặt phẳng "chưa chứng nhận", hình cột ba chặn, lưới và bậc thang đều mang ý chính; chi phí của tổng quát vẫn chỉ nằm trong mã giả, chưa lên hình (L04-5-08). |
| Liên kết ví dụ–toán | 8,5 | Mốc 8 (+0,5): T\*, ba dòng co, (b), (c), σ_t và phản ví dụ đều có thay số xe đua; 2γε/(1−γ) chưa có nghĩa trên trang (L04-5-05) và thừa số của dòng chi phí L04-5-08 phải tự ghép. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8 (+0,5): tính co, hội tụ lặp giá trị và bất đồng bộ có cả trực giác lẫn ý tưởng chứng minh; chặn chính sách thiếu dòng chứng minh và thiếu ví dụ π_V kém tối ưu. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8 (+0,5): mọi dòng của LẶP-GIÁ-TRỊ gắn với nhìn trước, T\* hay chặn (c), và TỔNG-QUÁT-ℓ đã nối lượt đầu với T\*; listing tổng quát vẫn chưa có phép kiểm dừng theo Δ\*. |
