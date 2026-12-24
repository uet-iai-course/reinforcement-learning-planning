# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường · Bài 04", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html` tại `db2dfa3` cộng thay đổi chưa commit; 9 trang (L04-1-01, L04-1-02, L04-1-03, L04-1-04, L04-1-05, L04-1-06, L04-1-07, L04-1-08, L04-1-09).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach1-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,38).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Học tăng cường · Bài 04" (mạch 1) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html#/1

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
Ảnh đính kèm là 9 trang của phần này, đúng thứ tự trình chiếu (L04-1-01, L04-1-02, L04-1-03, L04-1-04, L04-1-05, L04-1-06, L04-1-07, L04-1-08, L04-1-09), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L04-1-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo rà soát bản sau chỉnh sửa: Học tăng cường · Bài 04, mạch 1 (Mở đầu), L04-1-01 → L04-1-09

Tóm tắt: bản sửa làm đúng phần lớn các đề xuất nặng của lần trước. Trang 1-05 đã vẽ con đường liệt kê. Trang 1-06 đã ghi γ và nhãn hành động, kết luận đặt sau phép kiểm và có phạm vi. Trang 1-04 bỏ được ký hiệu dùng trước định nghĩa. Còn bốn việc chính:
- 1-07 vẫn chưa có ứng dụng cho bài toán đánh giá, và tự mâu thuẫn ở cột Rust.
- 1-03 có 6 mục tiêu, vượt khung 3–5 dòng.
- Hình 1-06 còn ô vàng không gắn với ý nào, và số 3 trong phép kiểm không có đường tính.
- Sự bùng nổ ở 1-08 vẫn chỉ viết bằng chữ.

---

## Kể lại như sinh viên

*(Chỉ dựa vào 9 ảnh và chữ trên trang. Sinh viên đã học Bài 01–03.)*

### 1. Ý đồ của phần này

Bài 03 để lại hai phương trình Bellman.
- Phương trình kỳ vọng tuyến tính, nên giải được như một hệ $n$ ẩn, tốn $\tfrac23n^3$ phép tính: số trạng thái gấp 10 thì công gấp 1000.
- Phương trình tối ưu có $\max$, nên phi tuyến. Với nó, Bài 03 chỉ kiểm được một bảng cho sẵn, và chưa rõ phương trình có nghiệm.
- Muốn tìm chính sách tối ưu bằng liệt kê thì phải giải $m^n$ hệ. Với CartPole 324 ô, con số đó là $2^{324}$ hệ, tổng cỡ $10^{105}$ phép tính.

Phần này đặt hai bài toán khi biết $p$, MDP hữu hạn và $\gamma<1$: tính $v_\pi$, và tìm $\pi_*$. Mạch đi qua bốn chặng: hai phương trình (1-02), hai bài toán cùng cái giá của cách cũ (1-05), xe đua (1-06) và ứng dụng thật (1-07), bùng nổ trên CartPole (1-08). Điểm đến là câu hỏi trung tâm (1-09): phép lặp nào thay được cho giải hệ và liệt kê.

### 2. Các phương pháp xuất hiện trên trang

**a) Giải hệ để đánh giá chính sách (1-02, 1-05)**
- Ý tưởng: phương trình của $v_\pi$ tuyến tính, nên viết một phương trình cho mỗi trạng thái rồi giải cả hệ.
- Các bước bằng lời: với mỗi trạng thái, viết giá trị của nó bằng trung bình theo chính sách và xác suất chuyển của "thưởng cộng chiết khấu nhân giá trị kế". Gom $n$ phương trình lại và khử.
- Vì sao giải được: không có $\max$, nên chỉ cần một lần giải hệ.
- Giới hạn: chi phí bậc ba ("n gấp 10: gấp 1000").
- Chỗ phải đoán (1-02): "hệ $n$ ẩn" xuất hiện trước khi có $n$. Phải sang 1-05 ("n trạng thái") mới biết $n$ là gì.

**b) Liệt kê để tìm chính sách tối ưu (1-05, 1-06, 1-08)**
- Ý tưởng: thử mọi cách chọn một hành động cho mỗi trạng thái, đánh giá từng cách, rồi so các bảng.
- Các bước bằng lời: chuỗi hộp ở 1-05 đi "1 hành động/ô" → "$m^n$ hệ" → "so bảng" → "$\pi_*$ ?". Cố định hành động thì phương trình về lại dạng kỳ vọng, tức một hệ tuyến tính. Có $m$ lựa chọn ở mỗi trạng thái và các trạng thái chọn độc lập, nên có $m^n$ hệ. Sau đó so các bảng để tìm bảng lớn nhất ở mọi trạng thái.
- Vì sao giải được: cố định hành động thì bỏ được $\max$.
- Khác (a): phải giải $m^n$ hệ thay vì một.
- Không rút ra được từ trang chiếu (1-06): bảng bốn chính sách chính là phép liệt kê $2^2=4$ hệ của 1-05 trên xe đua, và bốn hàng giá trị được tính ra sao. Trang chỉ ghi "liệt kê" ở đầu cột.
- Câu "nếu không bảng nào thắng ở mọi trạng thái thì sao" được gói đúng trong "$\pi_*$ ?" viền đứt và "chưa rõ tồn tại". Không phải lỗ hổng.

**c) Kiểm một ứng viên bằng phương trình tối ưu (1-02, 1-06)**
- Ý tưởng: thế bảng của ứng viên vào vế phải có $\max$. Nếu nhận lại đúng bảng đó thì ứng viên tối ưu.
- Các bước bằng lời:
  - Ở Mát, tính giá trị nhìn trước của "chậm" và của "nhanh" theo bảng của $\pi_1$. Mỗi giá trị là thưởng cộng một nửa giá trị kế. Lấy giá trị lớn hơn và so với $v_{\pi_1}$ ở Mát.
  - Làm tương tự ở Nóng.
  - Hai lần đều khớp: "vào $v_{\pi_1}$, ra $v_{\pi_1}$".
- Vì sao giải được: chỉ kiểm được, không tìm được ứng viên. Điều này khớp "chỉ kiểm bảng cho sẵn" ở 1-02.
- Khác (b): một phép tính thay cho $m^n$ hệ, nhưng phải có ứng viên trước.
- Không rút ra được từ trang chiếu (1-06): "(Bài 03)" dẫn tới kết quả nào, tức "nghiệm của phương trình tối ưu thì tối ưu". Trang chỉ ghi số bài.

**d) Gợi ý "thế vào vế phải, lặp" (1-05, 1-09)**
- Ý tưởng: không giải hệ. Lấy một bảng, thế vào vế phải, được bảng mới, rồi lặp lại.
- Bản này đã có cầu nối: 1-06 cho thấy một lần thế mà bảng đứng yên ("vào $v_{\pi_1}$, ra $v_{\pi_1}$").
- Bắt đầu từ bảng nào, khi nào dừng, làm gì với $\max$: để dành cho mạch sau là hợp lý.

### 3. Các công thức chính

**Phương trình Bellman kỳ vọng (1-02)**
- $v_\pi(s)$ (lục): giá trị cần tính ở $s$.
- $\sum_a\pi(a\mid s)$ (tím, tô vàng): lấy trung bình theo xác suất chính sách chọn $a$.
- $p(s',r\mid s,a)$: xác suất sang $s'$ và nhận thưởng $r$.
- $r$ (cam): thưởng ngay.
- $\gamma\,v_\pi(s')$ (lam nhân lục): giá trị kế, đã chiết khấu.
- Kể lại được nhờ dòng chú giải màu.

**Phương trình tối ưu (1-02)**
- Chỉ phần tô vàng đổi: trung bình theo $\pi$ thành $\max_a$, tức chọn hành động tốt nhất.
- $v$ không có chỉ số, đúng ý "chưa rõ có nghiệm".
- Kể lại được.

**$\tfrac23n^3$ (1-05)**
- Số phép tính để giải hệ $n$ ẩn, với $n$ là số trạng thái.
- "n gấp 10: gấp 1000" cho thấy ý nghĩa của mũ 3.
- Kể lại được.

**$m^n$ (1-05)**
- Số chính sách tất định, cũng là số hệ phải giải khi liệt kê.
- $m$ là số hành động mỗi "ô". Chữ "ô" lệch với "n trạng thái" ngay bên trái.
- Kể lại được.

**Hai dòng kiểm trên xe đua (1-06)**
- Mỗi số hạng có dạng thưởng (cam) + $\tfrac12$ (lam, là $\gamma$, đã ghi đầu dòng) × giá trị kế (lục). Chỉ số dưới ch/nh cho biết hành động.
- $\tfrac72$ trong số hạng "chậm" ở Mát: chậm thì ở lại Mát với xác suất 1.
- $0$ trong "nhanh" ở Nóng: Quá nhiệt có $v=0$ (đọc được trên đồ thị).
- Không rút ra được từ trang chiếu (1-06):
  - Số $3$ trong "$2+\tfrac12\cdot3$" và "$1+\tfrac12\cdot3$". Sinh viên phải tự dò đồ thị để ra $\tfrac12\cdot\tfrac72+\tfrac12\cdot\tfrac52$.
  - Ý nghĩa của khung chữ nhật: là hành động của $\pi_1$, chỉ đoán được khi đối chiếu bảng.
  - Ô vàng "Nóng, chậm: về Mát" trên đồ thị nhấn điều gì.

**$2^{324}\approx3{,}4\cdot10^{97}$, $\tfrac23\cdot324^3\approx2{,}3\cdot10^7$, tổng cỡ $10^{105}$ (1-08)**
- Lần lượt là số hệ, chi phí một hệ và tổng chi phí. Đã kiểm lại các số, đều đúng.
- Có thể suy ra đây là $m^n$ với $m=2$, $n=324$, nhưng trang không viết $m^n$.
- Nguồn gốc 324 ô chỉ dựa vào "CartPole của Bài 03".

---

## Đối chiếu với nhận xét trước

| Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|
| 1-01: dòng bìa "Lặp phép nhìn trước một bước thay cho giải hệ và liệt kê" | Đã làm | Tốt: 13 âm tiết, không khẳng định trước có nghiệm |
| 1-02: chuyển $\tfrac23n^3$ sang 1-05 | Đã làm | Tốt. Còn "hệ $n$ ẩn" dùng $n$ trước định nghĩa |
| 1-02: thay "Trên:/Dưới:" bằng thẻ cạnh từng phương trình | Chưa làm | Ảnh hưởng nhỏ, không bắt buộc |
| 1-04: ghi bằng lời thay cho $T_\pi$, $T_*$; khối 5 đủ ba thẻ | Đã làm | Tốt: "lặp vế phải", "vế phải có max"; ba thẻ lặp giá trị, tổng quát, bất đồng bộ |
| 1-05: chuỗi hộp liệt kê; nhãn $n$, $m$; bỏ $\prod$ không chỉ số | Đã làm | Tốt nhất trong các sửa đổi. Còn dùng "ô" thay "trạng thái" |
| 1-06: ghi $\gamma=\tfrac12$ | Đã làm | Ghi ở đầu dòng công thức, đọc được |
| 1-06: nhãn ch/nh dưới từng số hạng | Đã làm | Tốt. Khung chữ nhật chưa có chú thích |
| 1-06: tô cạnh của $\pi_1$, bỏ ô vàng | Chưa làm | Ô vàng vẫn không gắn với ý nào; hình và công thức dùng hai mã nhấn khác nhau |
| 1-06: thẻ "liệt kê: 4 hệ 2 ẩn" | Chưa làm | Bảng chưa nối với $m^n$ |
| 1-06: kết luận đặt sau phép kiểm, có phạm vi "ở xe đua", có "vào…, ra…" | Đã làm | Tốt. Thiếu "cần ứng viên có sẵn" và lời nêu kết quả của Bài 03 |
| 1-06: bỏ dòng nguồn để vừa trần | Đã làm | Trang vẫn ước tính khoảng 33–35 âm tiết, vượt trần 30 (xem 1-06) |
| 1-07: thẻ bài toán 1/2 cho từng cột | Làm một phần | Có câu "cả ba cần điều khiển", nhưng bài toán 1 vẫn không có ứng dụng, và mâu thuẫn với "tham số chi phí" (Rust) |
| 1-07: "quy mô" thành "số trạng thái $n$"; đổi chú giải | Chưa làm | Hàng quy mô vẫn trộn dặm, động cơ, tài xế; chú giải "viền: nghiệm Bellman" dễ hiểu sai |
| 1-08: dòng giới thiệu CartPole | Làm một phần | "CartPole của Bài 03"; lời giải có $3{,}4\cdot10^{97}$ và tổng $10^{105}$ |
| 1-08: biểu đồ cột trục log | Chưa làm | Độ lớn vẫn chỉ viết bằng chữ |
| 1-03: mục tiêu 4 thành "chứng minh chính sách ổn định là tối ưu" | Chưa làm | Còn lỗi mới phát hiện: 6 mục tiêu, vượt khung 3–5 dòng |

---

## Kiểm trình tự NT-RL-14 cho cả bài (mười bước, hai bài toán)

| Bước | Bài toán 1: đánh giá | Bài toán 2: điều khiển | Nhận xét |
|---|---|---|---|
| 1. Bài toán | 1-05 | 1-05, nêu lại ở 4-01 | Đúng |
| 2. Ví dụ | 1-06 (bảng giá trị) | 1-06 (kiểm $\pi_1$), 4-02 | Đúng; xe đua là ví dụ chung |
| 3. Ứng dụng có nguồn | Không có. 1-07 ghi "cả ba cần điều khiển" | 1-07 (Golabi, Rust, Simão); 4-03 CartPole qua notebook | **Lệch (1-07):** bài toán 1 bỏ qua bước 3 |
| 4. Tính chất | 2-01 → 2-04 | 4-04, 4-05 | Đúng |
| 5. Ý tưởng kèm một cập nhật tính tay | 2-05 | 4-06 | Đúng |
| 6. Listing, hàm con có tên | 2-06 (QUÉT-ĐỒNG-BỘ) | 4-07 (CẢI-THIỆN-THAM-LAM) | Đúng |
| 7. Chạy tay hiện dần | 2-07 | 4-08 | Đúng |
| 8. Cài đặt | 2-08 | 4-09 | Đúng |
| 9. Hội tụ, chi phí | 2-09, 2-10 | 4-10 → 4-13 | Đúng; sự tồn tại ở 4-11 (c), 4-12 |
| 10. Cải tiến (vòng rút gọn) | Mạch 3: tại chỗ (giới hạn bằng số "9 lượt" ở 3-01), thứ tự quét (3-05) | Mạch 5: lặp giá trị (5-01), tổng quát (5-08), bất đồng bộ (5-09, "736 lượt × 324 ô") | Đúng. Ngoài phạm vi chấm: 5-08 không tự nêu giới hạn bằng một con số |
| Câu hỏi, bài tập | 1-08; 2-11, 2-12; 3-06, 3-07 | 4-14, 4-15; 5-11, 5-12; bài tập tổng hợp có lời giải ở 5-13, 5-14, cuối mạch nội dung cuối | Đúng |

**Khung mở đầu.** Thứ tự đúng: bìa (1-01), tiên quyết và quy ước màu (1-02), mục tiêu (1-03), nội dung (1-04), …, vấn đề trung tâm (1-09). Riêng 1-03 có 6 dòng, trái NT-RL-13 (3–5 dòng).

**Ranh giới với Bài 02–03 (mạch 1):**
- 1-02 chỉ "Nhắc lại", không định nghĩa lại khái niệm nào.
- Giả thiết khớp ghi chú: MDP hữu hạn, biết $p$, $\gamma<1$.
- Không bước nào giả thiết trước $v_*$ tồn tại:
  - phương trình tối ưu viết bằng $v$, không phải $v_*$;
  - $\pi_*$ vẽ viền đứt, có dấu "?";
  - kết luận ở 1-06 có phạm vi "ở xe đua" và là chứng nhận đủ (nghiệm thì tối ưu), không phải khẳng định tồn tại chung.
- Bìa không còn khẳng định có nghiệm. Đạt.

---

## Nhận xét và đề xuất theo trang (ưu tiên giảm dần)

### L04-1-06: Ví dụ xe đua

**Vấn đề:**
1. Ô vàng "Nóng, chậm: về Mát" vẫn nằm trên đồ thị và không gắn với ý nào. Trong công thức, hành động của $\pi_1$ được đóng khung, còn trên đồ thị lại nhấn một cạnh khác. Sinh viên thấy hai mã nhấn không khớp nhau.
2. Số $3$ không có đường tính. Đây là bước then chốt của phép nhìn trước: lấy trung bình giá trị kế theo $p$.
3. Khung chữ nhật quanh số hạng của $\pi_1$ không có chú thích.
4. Bảng "liệt kê" chưa nối với $m^n$ của 1-05 ($2^2=4$ hệ). Cũng không nói bốn hàng được tính bằng cách giải hệ hai ẩn.
5. "(Bài 03)" chỉ dẫn số bài, không nêu kết quả đã dùng.
6. Số âm tiết ước tính 33–35 (chữ trong ô bảng và dòng kết luận), vượt trần 30 của trang có hình. Dòng kết luận có 3 ký hiệu nội dòng, cộng bốn ký hiệu ở đầu bảng là sát hoặc vượt trần 4. Cần chạy `deck_lint`.
7. Mô tả hình trong `mach.md` ghi "γ = 1/2 và 2 · 2 = 4 chính sách" dưới hai nút, nhưng ảnh không có. Văn bản thay thế và hình đang lệch nhau.

**Đề xuất:**
- **Đồ thị:**
  - Bỏ ô vàng. Tô màu tím (màu "chính sách") bốn cạnh của $\pi_1$: hai cạnh "nhanh" đi ra từ Mát, hai cạnh "chậm" đi ra từ Nóng.
  - Đặt thẻ "$\pi_1$" cạnh các cạnh đó. Chú thích một dòng "khung: hành động của $\pi_1$" ở cạnh công thức, hoặc tô viền khung cùng màu tím.
  - Như vậy hình và công thức dùng chung một mã.
- **Số 3:** thêm ngoặc dưới số $3$ đầu tiên, ghi $\tfrac12\cdot\tfrac72+\tfrac12\cdot\tfrac52$. Ngoặc nằm trong cùng công thức hiển thị nên không thêm công thức.
- **Bảng:** đổi đầu cột "liệt kê" thành "liệt kê: $2^2=4$ hệ". Bảng khi đó là phép thay số của chuỗi hộp ở 1-05.
- **Kết luận:** viết "Kết luận: $v_{\pi_1}$ thỏa phương trình tối ưu, nên ở xe đua $\pi_1$ tối ưu (Bài 03)." Câu này nêu đúng kết quả đã dùng và bớt một ký hiệu nội dòng.
  - Muốn giữ cầu nối với 1-05, đặt nhãn "thế $v_{\pi_1}$ vào vế phải:" ở đầu dòng công thức.
  - Khi đó chuyển "$\gamma=\tfrac12$" thành thẻ trên đồ thị, như mô tả hình đã ghi.
- **Nếu `deck_lint` báo vượt trần:** tách thành hai trang. Trang một "Ví dụ: xe đua" gồm đồ thị và bảng liệt kê. Trang hai "Ví dụ: kiểm $\pi_1$ bằng phép nhìn trước một bước" gồm hai dòng kiểm và kết luận. Deck đang có 70 trang, thêm một trang là 71, vẫn dưới trần 72.

### L04-1-07: Ứng dụng

**Vấn đề:**
1. Câu "cả ba cần điều khiển" xác nhận bài toán 1 không có ứng dụng (lệch bước 3).
2. Hàng "bài toán" ở cột Rust ghi "tham số chi phí", tức ước lượng, mâu thuẫn với "cả ba cần điều khiển". Mô tả hình trong `mach.md` ghi "Cần tìm", ảnh ghi "bài toán", nên hình và văn bản thay thế cũng lệch.
3. Hàng "quy mô" trộn ba đơn vị (dặm, "từng động cơ", tài xế), không so được với $n$ và $\tfrac23n^3$ của 1-05.
4. Chú giải "viền: nghiệm Bellman" chỉ gắn cho Rust. Nhưng quy hoạch tuyến tính của Golabi cũng cho nghiệm phương trình tối ưu, nên sinh viên dễ hiểu sai rằng quy hoạch tuyến tính không cho nghiệm Bellman.

**Đề xuất:**
- Đổi nhãn hàng thành "cần tìm". Ô Rust ghi "chính sách thay máy", kèm dòng nhỏ "để ước lượng chi phí".
- Thêm một hàng "đánh giá dùng để" cho ít nhất một cột có nguồn. Ví dụ ở Golabi: "so chi phí chính sách cũ và mới", nếu bài báo có phép so này. Tác giả cần kiểm lại theo nguồn.
- Đổi "quy mô" thành "số trạng thái", lấy số từ bài báo. Nếu không có số, bỏ hàng này: vừa bớt âm tiết, vừa không gây so sánh sai.
- Đổi chú giải thành "viền: lặp điểm bất động (bài này)". Có thể bỏ dòng nguồn ở cuối trang vì từng thẻ đã ghi tác giả và năm, lấy chỗ cho hàng mới.

### L04-1-03: Mục tiêu học tập

**Vấn đề:** 6 dòng, vượt khung 3–5 dòng (NT-RL-13). Mục tiêu 4 vẫn ghi "chứng minh tối ưu" chung chung.

**Đề xuất (5 dòng):**
1. Giải thích tính co của toán tử Bellman.
2. Thực hiện đánh giá lặp và tại chỗ.
3. Giải thích định lý cải thiện chính sách.
4. Thực hiện lặp chính sách; chứng minh chính sách ổn định là tối ưu.
5. Thực hiện lặp giá trị; so sánh chi phí, hội tụ với lặp chính sách.

### L04-1-08: Câu hỏi CartPole

**Vấn đề:**
- Độ lớn $10^{105}$ chỉ viết bằng chữ.
- Lời giải không viết $m^n$, nên không nối thẳng về chuỗi hộp ở 1-05.
- Nguồn của "324 ô": trang ghi "CartPole của Bài 03", còn 4-03 ghi "Notebook thực hành Bài 04".

**Đề xuất:**
- Lời giải viết "$m^n=2^{324}\approx3{,}4\cdot10^{97}$ hệ, vì mỗi ô chọn độc lập."
- Thay dòng "Một hệ …" bằng một biểu đồ cột ngang, trục log, tiêu đề trục "số phép tính", gồm:
  - "xe đua, liệt kê": 4 hệ, cỡ $10^1$;
  - "CartPole, 1 hệ": $2{,}3\cdot10^7$;
  - "CartPole, liệt kê": $10^{105}$, cột tô cam;
  - một vạch đứt "$10^{9}$ phép/giây × một năm $\approx3\cdot10^{16}$" để có cảm nhận về độ lớn.
- Mỗi nhãn cột ≤ 5 âm tiết để vừa trần 30 của trang có hình.

### L04-1-05: Hai bài toán

**Vấn đề:**
- Nhãn "1 hành động/ô" và "m hành động/ô" dùng "ô" (khẩu ngữ, gốc từ CartPole rời rạc hóa), trong khi cùng hình ghi "n trạng thái".
- Số âm tiết ước tính sát trần 30: nhãn "n gấp 10: gấp 1000" dài hơn 5 âm tiết nên được tính.

**Đề xuất:**
- Đổi hộp đầu chuỗi thành "cố định hành động". Nhãn dưới ô Điều khiển ghi "m hành động mỗi trạng thái".
- Nếu cần bớt âm tiết, rút câu "có giá trị lớn nhất ở mọi trạng thái" thành "lớn nhất ở mọi trạng thái".

### L04-1-02: Tiên quyết

- "Trên: tuyến tính; hệ $n$ ẩn": đổi thành "Trên: tuyến tính; một ẩn mỗi trạng thái". $n$ khi đó xuất hiện lần đầu ở 1-05 cùng định nghĩa.
- Có thể ghi "Dưới: có max; Bài 03 chỉ kiểm bảng cho sẵn; chưa rõ có nghiệm" để thấy giới hạn là do Bài 03 để lại.

### L04-1-04, L04-1-01, L04-1-09

- **1-04:** đạt. Tinh chỉnh: "một bảng V" thành "một bảng giá trị", vì $V$ chỉ có từ 2-01.
- **1-01, 1-09:** đạt, không còn góp ý.

---

## Điểm trừ (trang · tiêu chí · cách sửa)

1. **L04-1-07 · Mạch dẫn dắt (lệch trình tự, bước 3 của bài toán 1):** bài toán đánh giá không có ứng dụng có nguồn. "Cả ba cần điều khiển" mâu thuẫn với "tham số chi phí". Sửa: hàng "cần tìm", hàng "đánh giá dùng để" có nguồn, sửa ô Rust.
2. **L04-1-03 · Mạch dẫn dắt (khung mở đầu, NT-RL-13):** 6 mục tiêu. Sửa: gộp thành 5 dòng như trên.
3. **L04-1-06 · Liên kết ví dụ–toán:** số 3 không có đường tính; khung chưa có chú thích; bảng chưa nối với $m^n$. Sửa: ngoặc dưới $\tfrac12\cdot\tfrac72+\tfrac12\cdot\tfrac52$, chú thích khung, đầu cột "liệt kê: $2^2=4$ hệ".
4. **L04-1-06 · Trực quan hóa:** ô vàng không gắn với ý nào; cạnh của $\pi_1$ chưa tô; trang ước tính vượt trần 30. Sửa: tô cạnh của $\pi_1$, bỏ ô vàng. Nếu vẫn vượt trần, tách trang (deck 70 lên 71).
5. **L04-1-06 · Cân bằng trực giác–chứng minh:** "(Bài 03)" không nêu kết quả đã dùng. Sửa: "$v_{\pi_1}$ thỏa phương trình tối ưu, nên … tối ưu (Bài 03)".
6. **L04-1-08 · Trực quan hóa:** sự bùng nổ chỉ viết bằng chữ. Sửa: biểu đồ cột trục log thay dòng thứ hai.
7. **L04-1-07 · Liên kết ví dụ–toán:** hàng "quy mô" không đọc được như $n$; chú giải "nghiệm Bellman" dễ hiểu sai. Sửa: "số trạng thái" (hoặc bỏ hàng); chú giải "lặp điểm bất động".
8. **L04-1-05 · Hiểu trực quan thuật toán (nhỏ):** "ô" và "trạng thái" lẫn nhau trong cùng hình. Sửa: "cố định hành động", "m hành động mỗi trạng thái".
9. **L04-1-02 · Mạch dẫn dắt (nhỏ):** $n$ dùng trước định nghĩa. Sửa: "một ẩn mỗi trạng thái".

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Còn bốn điều cần tác giả xác nhận:

- **Văn bản thay thế lệch hình:**
  - 1-05: `mach.md` còn tả "vào π, ra v_π; liệt kê tích các |A(s)| hệ", trong khi ảnh đã có chuỗi $m^n$.
  - 1-06: mô tả có "γ = 1/2 và 2 · 2 = 4 chính sách", ảnh không có.
  - 1-07: mô tả ghi "Cần tìm", ảnh ghi "bài toán".
  - Cần dựng lại hình hoặc cập nhật mô tả. Bản nào là ý định cuối?
- **1-07:** nguồn nào trong ba bài (Golabi 1982, Rust 1987, Simão 2009) có bước đánh giá một chính sách cho trước, để gắn làm ứng dụng của bài toán 1? Có số trạng thái thật của từng mô hình không?
- **1-08 và 4-03:** CartPole rời rạc hóa 324 ô được dạy ở Bài 03, hay chỉ có trong notebook Bài 04? Hai trang đang ghi khác nhau.
- **1-06:** nếu `deck_lint` báo vượt trần, có đồng ý tách thành hai trang không (deck 70 lên 71)?

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8 (giữa 8 và 9): giới hạn của Bài 03, hai bài toán, bùng nổ liệt kê và câu hỏi trung tâm đều kể lại được từ trang, nhưng mục Kể lại còn chỗ không rút ra được (vai trò của 1-07 với bài toán 1, kết quả Bài 03 ở 1-06) nên chưa đạt 9. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8 (giữa 8 và 9): chuỗi hộp ở 1-05 làm rõ liệt kê, nhãn ch/nh làm rõ phép kiểm, nhưng bước trung bình giá trị kế (số 3) và lý do "nghiệm thì tối ưu" ở 1-06 vẫn phải đoán. |
| Mạch dẫn dắt | 8 | Mốc 8: thứ tự trang đã hợp lý và hết ký hiệu dùng trước định nghĩa, nhưng còn một chỗ lệch trình tự (1-07 không có ứng dụng cho bài toán 1, tự mâu thuẫn ở cột Rust) và khung mục tiêu 6 dòng ở 1-03. |
| Trực quan hóa | 8 | Mốc 8: hình ở 1-04 và 1-05 mang ý chính, nhưng ô vàng ở 1-06 không gắn với ý nào và sự bùng nổ ở 1-08 vẫn viết bằng chữ. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8 (giữa 8 và 9): γ, thưởng, hành động đã nối được với từng số hạng, còn số 3 không có đường tính và bảng liệt kê chưa nối với $m^n$ ở 1-06. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8 (giữa 8 và 9): chi phí có trực giác "gấp 10 thì gấp 1000" và "mỗi ô chọn độc lập", nhưng kết luận "π₁ tối ưu" chỉ dẫn "(Bài 03)" mà không nêu kết quả. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8 (giữa 8 và 9): "thế vào vế phải, lặp" ở 1-05 đã có cầu nối "vào $v_{\pi_1}$, ra $v_{\pi_1}$" ở 1-06, nhưng cầu nối chưa dùng chữ "vế phải" nên sinh viên còn phải tự ghép. |
