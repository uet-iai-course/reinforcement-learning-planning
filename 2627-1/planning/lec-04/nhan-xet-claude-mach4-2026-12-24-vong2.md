# Nhận xét của Claude CLI (thay Codex): mạch 4 "Lặp chính sách", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html` tại `db2dfa3` cộng thay đổi chưa commit; 16 trang (L04-4-00, L04-4-01, L04-4-02, L04-4-03, L04-4-04, L04-4-05, L04-4-06, L04-4-07, L04-4-08, L04-4-09, L04-4-10, L04-4-11, L04-4-12, L04-4-13, L04-4-14, L04-4-15).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach4-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 9,0; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,07).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Lặp chính sách" (mạch 4) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html#/4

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
Ảnh đính kèm là 16 trang của phần này, đúng thứ tự trình chiếu (L04-4-00, L04-4-01, L04-4-02, L04-4-03, L04-4-04, L04-4-05, L04-4-06, L04-4-07, L04-4-08, L04-4-09, L04-4-10, L04-4-11, L04-4-12, L04-4-13, L04-4-14, L04-4-15), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L04-4-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét bản sửa: Bài 04, mạch 4 "Lặp chính sách" (L04-4-00 → L04-4-15)

Tôi đã đọc 16 ảnh trang, `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`. Tôi tính lại mọi con số của xe đua trên các trang. Không có số nào sai:
- giá trị của bốn chính sách;
- $d$ và hiệu thật ở L04-4-04, 4-05, 4-08;
- bảng $Q_V$ ở L04-4-06, 4-08, 4-14;
- $v_{\pi_{\mathrm{deu}}}$ ở L04-4-15.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này
Hai mạch trước cho em cách tính giá trị của một chính sách cho sẵn, nhưng việc đó không chỉ ra chính sách nào tốt hơn (L04-4-01). Liệt kê thì không làm nổi: CartPole rời rạc hóa có $2^{324}$ ứng viên (L04-4-03). Phương trình tối ưu thì chưa rõ có nghiệm (L04-4-01).

Mạch đi theo các bước sau:
- đổi hành động ở một bước thì giá trị tăng (L04-4-02);
- định lý cải thiện cho biết khi nào đổi hẳn cũng có lợi (L04-4-04, 4-05);
- chọn tham lam theo giá trị nhìn trước luôn thỏa điều kiện của định lý (L04-4-06);
- lặp "đánh giá, cải thiện" tới khi không ô nào đổi (L04-4-07, 4-08);
- thuật toán dừng sau hữu hạn vòng; chính sách lúc dừng là tối ưu, nên phương trình tối ưu có nghiệm (L04-4-10 → 4-12);
- trên CartPole thuật toán dừng sau 6 vòng (L04-4-13).

### 2. Các phương pháp và thuật toán

**a) Đổi một bước và định lý cải thiện chính sách** (L04-4-02, 4-04, 4-05)
- *Ý tưởng:* nếu ở mọi trạng thái, làm hành động mới một lần rồi quay về chính sách cũ không thiệt, thì theo hẳn chính sách mới cũng không thiệt, và lợi ít nhất bằng lợi của lần đổi đó.
- *Kể bằng lời:*
  - Lấy bảng giá trị của chính sách cũ.
  - Ở mỗi trạng thái, tính "làm hành động mới một bước, sau đó theo chính sách cũ". Cây nhìn trước ở L04-4-02 vẽ đúng phép tính này: lá mang giá trị của luôn nhanh, có thẻ "từ đây: luôn nhanh".
  - Trừ giá trị cũ để được lợi một bước $d(s)$.
  - Nếu không trạng thái nào có $d<0$ thì chính sách mới không thua ở đâu. Chỗ nào $d>0$ thì chính sách mới hơn hẳn ở đó.
- *Vì sao đúng:* lợi $d$ được hưởng lại mỗi khi xe quay về trạng thái đó, mỗi lần nhân thêm $\gamma$. Cột chồng ở L04-4-05 cho thấy $\tfrac43+\tfrac23+\tfrac13+\dots=\tfrac83$. Phần "Lưu ý" ở L04-4-05 cho thấy chỉ cần một chỗ thiệt là giá trị giảm cả ở Nóng, nơi không bị đổi. Vì vậy giả thiết phải đúng "với mọi $s$".
- *Khác mạch trước:* mạch 2–3 giữ chính sách cố định. Ở đây bảng giá trị được dùng để so hai chính sách.

**b) Cải thiện tham lam** (L04-4-06; hàm con CẢI-THIỆN-THAM-LAM ở L04-4-07)
- *Ý tưởng:* ở mỗi trạng thái, chọn hành động có giá trị nhìn trước lớn nhất.
- *Kể bằng lời:*
  - Với mỗi trạng thái và mỗi hành động, tính "thưởng của hành động, cộng $\gamma$ nhân giá trị trung bình của ô kế".
  - Nếu hành động đang dùng đã đạt cực đại thì giữ, kể cả khi hòa. Nếu không thì đổi sang một hành động đạt cực đại.
- *Vì sao giải được:* ô đang chọn (ô viền) bằng cột $V$. Ô cực đại (ô vàng) không nhỏ hơn ô đang chọn, nên $d\ge0$ ở mọi trạng thái, tức giả thiết của định lý luôn đúng. Nhãn "ô vàng, ô viền (bằng cột $V$)" giờ đã khớp hình, nên em kể lại được trọn ý này.
- *Khác (a):* (a) kiểm một chính sách mới cho sẵn; ở đây chính sách mới được dựng ra sao cho chắc chắn qua phép kiểm đó.

**c) Lặp chính sách** (L04-4-07 → 4-13)
- *Ý tưởng:* đánh giá chính xác, cải thiện tham lam, lặp tới khi chính sách không đổi.
- *Kể bằng lời:*
  1. Bắt đầu từ một chính sách tất định.
  2. Giải hệ để có đúng giá trị của nó.
  3. Cải thiện tham lam.
  4. Nếu không ô nào đổi thì trả về với nhãn "ổn định".
  5. Nếu có ô đổi thì nhận chính sách mới và lặp lại.
  6. Hết ngân sách vòng thì trả chính sách *đã đánh giá* với nhãn "chưa chứng nhận" (L04-4-09).
- *Vì sao giải được:*
  - Chỗ nào đổi thì $d>0$, nên giá trị tăng chặt ở đó và không quay lại chính sách cũ. Số chính sách tất định là hữu hạn ($2\cdot2=4$), nên thuật toán dừng. Hình mặt phẳng ở L04-4-10 có các thẻ "không quay lại" và "$\pi_2$: không ghé".
  - Lúc dừng, giá trị bằng cực đại của các giá trị nhìn trước, nên thỏa phương trình tối ưu (L04-4-11).
  - Vì sao "thỏa phương trình tối ưu" thì là $v_*$ thì **không rút ra được từ trang chiếu (L04-4-12, dòng (3))**: trang chỉ ghi "Bài 03: nghiệm là $v_*$".
- *Vì sao phải giải hệ chính xác:* L04-4-09 nay ghi rõ "mất cả chứng nhận lẫn bảo đảm dừng", nên câu không còn hai nghĩa. Nhưng **lý do vì sao đánh giá có ngưỡng làm mất bảo đảm dừng vẫn không rút ra được từ trang chiếu (L04-4-09)**. Em chỉ đoán được bằng cách ghép với dòng "làm tròn phá hòa, gây đổi qua lại" ở trên.
- *Khác liệt kê:* xe đua cần 3 lần đánh giá thay vì 4; CartPole cần 6 vòng thay vì $2^{324}$ (L04-4-13).

### 3. Các công thức chính

| Công thức (trang) | Kể lại từng thành phần | Dòng thay số |
|---|---|---|
| Phương trình tối ưu (L04-4-01) | $p$ là trọng số sang $s'$ kèm thưởng $r$; $r+\gamma v(s')$ là thưởng ngay cộng giá trị kế có chiết khấu; $\max_a$ chọn hành động tốt nhất. Nghĩa từng số hạng lấy từ L04-1-02 và L04-2-01. | L04-4-11 |
| $d(s)=\sum_a\pi'(a\mid s)q_\pi(s,a)-v_\pi(s)$ (L04-4-04) | Trọng số là cách $\pi'$ chọn hành động; $q_\pi$ là giá trị làm $a$ rồi theo $\pi$; trừ $v_\pi$ ra lợi một bước ("Diễn giải:"). | $d=(\tfrac43;0)$ |
| $v_{\pi'}-v_\pi\ge d$ (L04-4-04, 4-05) | Lợi thật bằng $d$ cộng phần lợi được hưởng lại sau các bước, mỗi lần nhân $\gamma P_{\pi'}$. Mọi số hạng không âm. | $(\tfrac83;0)\ge(\tfrac43;0)$; cột chồng |
| $Q_V(s,a)$ (L04-4-06) | (1) thưởng của $a$; (2) giá trị kế, chiết khấu; $Q_{v_\pi}=q_\pi$. | $1+\tfrac12(-\tfrac23)=\tfrac23$ |
| $I\le\prod_s\lvert\mathcal A(s)\rvert$, giá trị tăng (L04-4-10) | Số vòng không vượt số chính sách tất định; giá trị không giảm qua các vòng và khác nhau trước vòng cuối. **Phải đoán:** $\pi^{(i)}$ ứng với vòng nào (vòng 1 đánh giá $\pi^{(0)}$), và dòng "$\ge$" không ghi $i$ chạy tới đâu. | Chỉ có hình 4 chấm; không có dòng "$I=3\le4$" |
| Ổn định ⇒ $v_\pi=\max_aQ_{v_\pi}$ (L04-4-11) | Ô đang chọn đạt cực đại, nên giá trị bằng cực đại. | $\max\{\tfrac{11}4,\tfrac72\}=\tfrac72$ |
| $\tfrac23n^3$, $O(n^2m)$ (L04-4-13) | Giải hệ $\approx2{,}3\cdot10^7$; $n=324$ đoán được từ "324 ô". **$m$ không rút ra được từ trang chiếu (L04-4-13)**, và không có tổng chi phí của 6 vòng. | Một nửa |

**Cần sửa trước:**
- L04-4-09: lý do phải đánh giá chính xác;
- L04-4-12 (3): "ổn định ⇒ tối ưu" còn dựa vào Bài 03;
- L04-4-13: ký hiệu $m$ và tổng chi phí;
- L04-4-10: chỉ số $\pi^{(i)}$.

---

## Đề xuất lần trước: đã làm đến đâu

| # | Đề xuất (trang) | Trạng thái | Nhận xét |
|---|---|---|---|
| 1 | Câu nối ở L04-4-03 ("mỗi vòng đổi hàng trăm ô") | Chưa làm | L04-4-03 vẫn cắt ngang câu hỏi "Đổi ở mọi bước: chưa có bảo đảm" của 4-02. |
| 2 | Nêu "lặp tới khi không ô nào đổi" trước listing (L04-4-06) | Chưa làm | Dòng "Trực quan." được viết lại cho $d\ge0$, nhưng chưa nói vì sao phải lặp. |
| 3 | Nhắc lại mốc 43,6 ở L04-4-13 | Đã làm tốt | "Chính sách tìm được: 343,4 bước; mốc: 43,6." |
| 4 | "Ô đậm" lệch hình (L04-4-06) | Đã làm tốt | Nay là "Ô vàng ≥ ô viền (bằng cột $V$)", có thêm cột $V$ vào bảng. Dòng thay số $d$ chưa đặt ở đây, nhưng đã có ở 4-08. |
| 5 | Lý do phải đánh giá chính xác (L04-4-09) | Một nửa | Đã bỏ chỗ đọc được hai nghĩa ("mất cả … lẫn …"), nhưng vẫn chưa có lý do. |
| 6 | Dòng $d$ và hiệu thật ở L04-4-08 | Đã làm tốt | Hiện ở lượt bấm 6. Riêng "V từ bảng mở đầu" chưa đổi tên. |
| 7 | Vẽ vòng đánh giá–cải thiện | Chưa làm | |
| 8 | Đổi chỗ Đầu vào và Đầu ra (L04-4-07) | Đã làm | |
| 9 | Thẻ trên hình L04-4-10; phạm vi chỉ số | Gần đủ | Đã có "không quay lại", "$\pi_2$: không ghé" và "$(i+1<I)$". Dòng "$\ge$" vẫn chưa ghi phạm vi. |
| 10 | Thay số chi phí và vẽ so sánh với mốc (L04-4-13) | Một phần | Có $2{,}3\cdot10^7$. Chưa có $n,m$, tổng 6 vòng, hay hình so sánh. |
| 11 | Đánh số (1)–(3) và số trong phần Lưu ý (L04-4-05) | Đã làm tốt | |
| 12 | Chứng minh "ổn định ⇒ tối ưu" nằm gọn trong mạch (L04-4-12) | Một phần | Dòng chứng minh đã được thêm, nhưng ở Tổng kết (L04-6-03, "Cách khác cho hàng 5"), không ở mạch 4. |
| 13 | Câu bài toán ở L04-4-01 | Một phần | Có thêm "cận trên theo mọi chính sách", nên $v_*$ rõ nghĩa. |
| 14 | Nhãn (2) của $Q_V$ | Đã làm tốt | "(2) giá trị kế, chiết khấu", thống nhất với L04-2-01. |

Tóm lại, các lỗi khớp chữ với hình (4, 8, 11, 14) đã sửa gọn. Các đề xuất chạm vào lý do và cấu trúc (1, 2, 5, 7, 12) phần lớn còn để ngỏ.

---

## Kiểm trình tự NT-RL-14 (mười bước, hai bài toán)

| Bước | Bài toán 1: đánh giá | Bài toán 2: điều khiển |
|---|---|---|
| Mở đầu: giới hạn Bài 03, hai bài toán, xe đua, ứng dụng có nguồn | L04-1-02 (tuyến tính, $n$ ẩn; có $\max$, chỉ kiểm bảng cho sẵn, chưa rõ có nghiệm); L04-1-05 ($\tfrac23n^3$); L04-1-06; L04-1-07 (Golabi, Rust, Simão) ✓ | Như cột trái; nhắc lại trong mạch ở L04-4-01 → 4-03 ✓ |
| 4. Tính chất | L04-2-01 → 2-04 ✓ | L04-4-04, 4-05 ✓ |
| 5. Ý tưởng kèm một cập nhật tính tay | L04-2-05 ✓ | L04-4-06 ✓ |
| 6. Listing, rồi chạy tay hiện dần | L04-2-06, 2-07 ✓ | L04-4-07, 4-08 ✓ |
| 7. Cài đặt | L04-2-08 ✓ | L04-4-09 ✓ (thiếu lý do, xem dưới) |
| 8. Hội tụ, chệch–phương sai, chi phí | L04-2-09, 2-10 ✓ | L04-4-10 → 4-13 ✓; chệch chỉ ngầm trong "Lưu ý" của 4-13, không có dòng phương sai |
| 9. Cải tiến, giới hạn nêu bằng số | Tại chỗ: L04-3-01 ("9 lượt") ✓ | Lặp giá trị L04-5-01 (số trong hình) ✓; tổng quát L04-5-08 (dòng dẫn nêu kết quả, số giới hạn nằm trong hình) ✓; bất đồng bộ L04-5-09 ("736 lượt × 324 ô") ✓ |
| 10. Câu hỏi, bài tập | L04-2-11, 2-12; L04-3-06, 3-07 ✓ | L04-4-14, 4-15 ✓; bài tập tổng hợp có lời giải ở cuối mạch nội dung cuối (L04-5-13, 5-14) ✓ |

**Ranh giới với Bài 02–03:**
- **Khái niệm cũ:** $v_\pi$, $q_\pi$, phương trình tối ưu và nghịch đảo $(I-\gamma P)^{-1}$ chỉ được nhắc lại. Khái niệm mới là $Q_V$ và "chính sách ổn định" ✓.
- **Giả thiết:** $\gamma<1$ và MDP hữu hạn có ở L04-4-04, 4-07, 4-10, 4-11; "biết $p$" là đầu vào ở L04-4-07 ✓.
- **Tồn tại $v_*$:** L04-4-01 định nghĩa $v_*$ là cận trên, không giả thiết có chính sách đạt nó. L04-4-11 (c) suy ra phương trình tối ưu có nghiệm ✓. Còn một mắt xích dựa ra ngoài mạch: L04-4-12 (3) "Bài 03: nghiệm là $v_*$". Trong mạch 4, sinh viên chưa thấy được vì sao bước này không ngầm dùng sự tồn tại của $v_*$.

---

## Góp ý theo trang và điểm trừ

### Mạch dẫn dắt
1. **L04-4-03 (điểm trừ, còn từ lần trước).** Thứ tự bài toán → ví dụ → ứng dụng là đúng luật, nhưng trang ứng dụng không nối với câu hỏi đang mở. Cách sửa không tăng chữ: thay hàng "Cần tìm: chính sách tối ưu" (trùng tiêu đề) bằng hàng "Mỗi vòng: đổi nhiều ô cùng lúc". Câu này dẫn thẳng sang "Từ đổi một bước đến đổi hẳn" ở L04-4-04, và khớp cột 173 ô ở L04-4-13.
2. **L04-4-06 → 4-07 (điểm trừ nhỏ).** Trang ý tưởng kết ở "ra luôn chậm". Sinh viên biết từ L04-1-06 rằng $\pi_1$ mới tối ưu, nhưng trang không nói vì thế phải lặp. Nên thay dòng "Đánh giá, cải thiện, lặp lại." ở L04-4-07 bằng "Một lần tham lam ra luôn chậm, chưa phải $\pi_1$: đánh giá, cải thiện, lặp tới khi không ô nào đổi." Trang listing còn nhiều chỗ trống cho chữ.
3. **L04-4-02 (nit).** Dòng đầu ghi "thử chậm một bước ở Mát", nhưng hình và dòng hiện dần thử ở cả hai ô. Nên đổi thành "thử chậm một bước ở từng ô".

### Hiểu trực quan thuật toán
4. **L04-4-09 (điểm trừ).** Listing quay lại "giải hệ", chính là chi phí $n^3$ mà mạch 1–2 muốn tránh. Lý do duy nhất nằm ở dòng 2 của L04-4-09, và dòng này không giải thích. Đề xuất gộp hai dòng đầu, giữ số âm tiết: "Sai số đánh giá (làm tròn hay ngưỡng) tạo $d(s)>0$ giả: đổi qua lại, mất chứng nhận và bảo đảm dừng; lệch dưới $\tau=10^{-9}$ coi là hòa."
5. **L04-4-07 (đề xuất).** Ghi chú của ĐÁNH-GIÁ nên cụ thể hơn: "▷ giải hệ $(I-\gamma P_\pi)V=r_\pi$". Chữ trong khối mã giả không bị tính vào trần âm tiết, và ghi chú này nối thẳng với dòng (1) của L04-4-05.

### Trực quan hóa
6. **L04-4-08 (điểm trừ, gộp với mục 7 của lần trước).** Vòng đánh giá–cải thiện có thể vẽ ngay trên bảng chạy tay mà không thêm trang hay chữ:
   - mũi tên cong từ ô "cải thiện: $\pi'$" của vòng $k$ sang ô "$\pi$" của vòng $k+1$, ghi "$\pi\leftarrow\pi'$";
   - dùng đúng quy ước của L04-4-06 trong hai cột $Q_V$: ô cực đại tô vàng, ô của hành động đang chọn có viền. Như vậy $d$ là "vàng − viền" đọc được trên từng hàng. Ở vòng 3, ô vàng trùng ô viền ở cả hai trạng thái, và sinh viên *thấy* điều kiện "ổn định".

   Hiện nay 4-08 dùng chữ đậm cho ô cực đại và tô vàng cột chính sách, tức là khác quy ước của 4-06. Nên sửa thêm "$V$ từ bảng mở đầu" thành "$V$: bảng bốn chính sách (mở đầu)".
7. **L04-4-06 (nit).** Hai ô vàng cũng có khung, nên "ô viền" có thể bị hiểu là cả bốn ô. Nên bỏ khung ở ô vàng, hoặc dùng khung đậm riêng cho ô đang chọn.
8. **L04-4-10 (đề xuất).** Tô nhạt góc phần tư dưới trái của chấm $\pi_1$ và ghi "$\le\pi_1$ ở mọi trạng thái". Ba chấm còn lại đều nằm trong vùng đó. Hình khi ấy cho thấy "tối ưu = trội ở mọi trạng thái" và "cận trên" của L04-4-01, ngay trước định lý ở 4-11.
9. **L04-4-13 (điểm trừ, còn từ lần trước).** Thay dòng chữ "343,4 bước; mốc: 43,6" bằng ba thanh ngang: mốc 43,6, lặp chính sách 343,4, trần 500. Trang bớt chữ, và câu "Lưu ý" giải thích được vì sao chưa đạt 500.

### Liên kết ví dụ–toán
10. **L04-4-13 (điểm trừ).** Sửa dòng đầu thành: "Mỗi vòng, $n=324$ ô, $m=2$ hành động: giải hệ $\approx2{,}3\cdot10^7$, cải thiện $\approx2\cdot10^5$; 6 vòng $\approx1{,}4\cdot10^8$." Con số này khớp L04-5-07 và cho thấy vì sao phần giải hệ áp đảo. Nên đổi thêm "Lưu ý:" thành "Lưu ý: chệch do rời rạc hóa và mô hình từ mẫu: tối ưu cho MDP 324 ô…". Như vậy bước 8 có ý chệch–phương sai mà không cần thêm trang.
11. **L04-4-10 (điểm trừ nhỏ).**
    - Ghi chỉ số lên các chấm của hình: "$\pi^{(0)}$ luôn nhanh", "$\pi^{(1)}$ luôn chậm", "$\pi^{(2)}=\pi_1$".
    - Đổi thẻ "2 · 2 = 4 chính sách" thành "$I=3\le2\cdot2=4$".
    - Thêm "$(i+1\le I-1)$" cho dòng "$\ge$".

    Hai sửa đầu giải luôn chỗ phải đoán "vòng $i$ đánh giá $\pi^{(i-1)}$".

### Cân bằng trực giác–chứng minh
12. **L04-4-12 dòng (3) (điểm trừ).** Dòng chứng minh tự đủ đã có ở L04-6-03 nhưng nằm sai chỗ: sinh viên gặp nó hai mạch sau, dưới dạng "Cách khác". Đề xuất đưa nó về đây. Không dùng $T_*$, vì ký hiệu này chỉ được định nghĩa ở L04-5-02:

    $v_\pi(s)=\max_aQ_{v_\pi}(s,a)\ \forall s\ \Rightarrow\ \textstyle\sum_a\pi'(a\mid s)q_\pi(s,a)-v_\pi(s)\le0\ \forall\pi'\ \overset{(1)\text{ ở L04-4-05}}{\Rightarrow}\ v_{\pi'}\le v_\pi\ \forall\pi'$

    Ghi chú 3 sửa thành: "Định lý cải thiện, chiều ngược: mọi $\pi'$ có $d\le0$." Như vậy phép chứng minh tồn tại nằm trọn trong mạch, không dựa vào Bài 03. Trang này có trần 50 âm tiết, hiện dùng khoảng 30. L04-6-03 khi đó chỉ cần "Nhắc lại".

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật. Hai câu hỏi dưới đây chỉ để làm rõ và không ảnh hưởng điểm.

1. **L04-4-03, "ứng dụng thực tế có nguồn".** Trang dẫn notebook của học phần. CartPole là bài kiểm chuẩn chứ không phải ứng dụng thực tế. Thầy/cô có chấp nhận nó cho bước "ứng dụng" của bài toán 2 không, khi L04-1-07 đã có ba ứng dụng thực tế (Golabi, Rust, Simão)? Nếu giữ CartPole, nên thêm nguồn gốc bài toán (Barto, Sutton và Anderson, 1983) vào dòng chú thích.
2. **Định lý chứng nhận của Bài 03.** Nếu không làm theo mục 12, xin xác nhận Bài 03 đã chứng minh "nghiệm của phương trình tối ưu là $v_*$" mà không giả thiết có chính sách đạt $v_*$. Nếu không, L04-4-12 (3) dẫn tới một kết quả chưa được chứng minh độc lập.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 9 | Mốc 9: mục đích (tìm chính sách tối ưu không liệt kê) và lý do (đánh giá chưa chỉ ra chính sách tốt hơn, $2^{324}$ ứng viên, phương trình tối ưu chưa rõ có nghiệm) kể lại được từ L04-4-01, 4-03 và các trạm dừng 4-11 (c), 4-13. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: chỗ "tham lam ⇒ $d\ge0$" ở L04-4-06 nay kể lại được, nhưng lý do phải giải hệ chính xác ở L04-4-09 vẫn không có trên trang. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: thứ tự đúng NT-RL-14, nhưng L04-4-03 vẫn cắt ngang câu hỏi mở của 4-02, và lý do phải lặp chưa được nói trước listing (4-06 → 4-07). |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: cây nhìn trước, cột chồng chuỗi $\gamma^k$ và mặt phẳng có thẻ "không quay lại" mang ý chính, nhưng vòng đánh giá–cải thiện chưa được vẽ (4-08 dùng quy ước đánh dấu khác 4-06) và so sánh với mốc trên CartPole vẫn là chữ. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: $d$, chuỗi Neumann, $Q_V$ và điều kiện ổn định đều có dòng thay số xe đua, nhưng $m$ và tổng chi phí ở 4-13 chưa có, và $\pi^{(i)}$ ở 4-10 chưa gắn với các chấm. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: định lý cải thiện và dừng hữu hạn có cả trực giác lẫn ý tưởng chứng minh, nhưng bước "ổn định ⇒ tối ưu" ở 4-12 (3) vẫn chỉ dẫn Bài 03; dòng chứng minh tự đủ nằm ở L04-6-03. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi dòng listing có chú thích nối với một tính chất (giải hệ, thỏa giả thiết định lý, hòa: giữ, đổi: $d>0$, chứng nhận cực đại, ngân sách $\ge\prod_s\lvert\mathcal A(s)\rvert$), và lượt chạy tay khớp từng nhánh. |
