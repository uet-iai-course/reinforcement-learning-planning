# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường · Bài 04", Bài 04 (2026-12-25)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html` tại `be1734e` cộng thay đổi chưa commit; 9 trang (L04-1-01, L04-1-02, L04-1-03, L04-1-04, L04-1-05, L04-1-06, L04-1-07, L04-1-08, L04-1-09).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach1-2026-12-24-vong3.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 9,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng -0,12).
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
# Nhận xét bản sau chỉnh sửa: Học tăng cường · Bài 04, mạch 1 (Mở đầu), L04-1-01 đến L04-1-09

**Tóm tắt.** Tôi đọc 9 ảnh, `mach.md` để lấy công thức, `nhan-xet-truoc.md`, và `cac-mach-khac.md` để kiểm trình tự cả bài. Ảnh mới hơn `mach.md` ở ba trang L04-1-05, L04-1-06, L04-1-07, nên báo cáo theo ảnh.

**Đã làm tốt:**
- **L04-1-05:** chuỗi hộp đã sửa thành "liệt kê → ($m^n$ lần) → giải hệ → so bảng → $\pi_*$ ?". Mũi tên $p$ giờ đi vào đúng hai hộp "giải". Sinh viên thấy ngay liệt kê là gọi đánh giá $m^n$ lần.
- **L04-1-06:** hai ô $v(\mathrm M)$, $v(\mathrm N)$ của hàng $\pi_1$ được tô vàng và đóng khung. Bước "so bảng" giờ nhìn thấy được.
- **L04-1-07:** có thêm hàng "bài toán" và chú giải "tìm chính sách / ước lượng". Thuật ngữ "điểm bất động" (chưa định nghĩa ở mạch này) đã bỏ.

**Còn lại:**
- **L04-1-07:** bài toán 1 vẫn không có ứng dụng. Ô Rust mới ghi "cần $v_*$", có viền mà chú giải gọi là "nghiệm Bellman". Như vậy trang ngầm khẳng định phương trình tối ưu có nghiệm, trong khi L04-1-02 và L04-1-05 vừa nói "chưa rõ".
- **L04-1-03:** vẫn 6 mục tiêu.
- **L04-1-06:** vẫn chưa gọi hai dòng kiểm là "vế phải".
- **L04-1-08:** độ lớn $10^{105}$ vẫn chỉ viết bằng chữ.

---

## Kể lại như sinh viên

*(Chỉ dựa vào 9 ảnh và chữ trên trang; sinh viên đã học Bài 01–03.)*

### 1. Ý đồ của phần này

Bài 03 để lại hai phương trình Bellman (L04-1-02).
- **Phương trình kỳ vọng** tuyến tính, mỗi trạng thái một ẩn. Giải nó như một hệ tốn $\tfrac23n^3$ phép tính: số trạng thái gấp 10 thì công gấp 1000 (L04-1-05).
- **Phương trình tối ưu** có $\max$ nên phi tuyến. Với nó chỉ kiểm được một bảng cho sẵn, và chưa rõ nó có nghiệm.
- **Cách thô để tìm chính sách tối ưu** là liệt kê: giải $m^n$ hệ rồi so bảng. Xe đua cần 4 hệ (L04-1-06), CartPole cần $2^{324}$ hệ (L04-1-08).

Phần này đặt hai bài toán, với giả thiết biết $p$, MDP hữu hạn, $\gamma<1$: đánh giá một chính sách cho sẵn, và điều khiển (tìm $\pi_*$). Mạch đi từ giới hạn của Bài 03, qua ví dụ xe đua và ứng dụng thật, tới câu hỏi "phép lặp nào tính $v_\pi$ và tìm $\pi_*$" (L04-1-09). Gợi ý trả lời đã có sẵn: "thế vào vế phải, lặp" (L04-1-05) và "lặp phép nhìn trước một bước" (L04-1-01). Lộ trình năm khối ở L04-1-04 ghi trên mỗi mũi tên giới hạn đẩy sang khối sau.

- **Không rút ra được từ trang chiếu (L04-1-07):**
  - Vì sao ước lượng "tham số chi phí" của Rust lại "cần $v_*$". Trang không nói rằng mỗi lần thử tham số phải giải phương trình tối ưu một lần.
  - Cột nào minh họa bài toán đánh giá. Hàng "bài toán" chỉ có "tìm chính sách" và "ước lượng". Chữ "ước lượng" còn dễ bị đọc nhầm thành "đánh giá".

### 2. Các phương pháp xuất hiện trên trang

**a) Giải hệ để đánh giá (L04-1-02, L04-1-05)**
- Ý tưởng: phương trình của $v_\pi$ tuyến tính, nên viết mỗi trạng thái một phương trình rồi khử cả hệ.
- Các bước bằng lời: ở mỗi trạng thái, giá trị bằng trung bình (theo chính sách, rồi theo xác suất chuyển) của "thưởng cộng chiết khấu nhân giá trị kế". Gom $n$ phương trình rồi khử.
- Vì sao giải được: không có $\max$, hệ tuyến tính có cách khử chuẩn.
- Giới hạn: chi phí bậc ba.
- Kể lại được.

**b) Liệt kê để điều khiển (L04-1-05, L04-1-06, L04-1-08)**
- Ý tưởng: thử mọi cách gán một hành động cho mỗi trạng thái, đánh giá từng cách, rồi so các bảng.
- Các bước bằng lời, theo chuỗi hộp ở L04-1-05:
  - liệt kê các cách gán;
  - với mỗi cách, giải một hệ (mũi tên "$m^n$ lần", cùng $p$ đi vào như hộp "giải" bên trái);
  - so các bảng;
  - được $\pi_*$, nếu có.
- Trên xe đua: bảng "liệt kê $2^2$ hệ" có bốn hàng. Hai ô vàng cho thấy $\pi_1$ lớn nhất ở cả hai cột.
- Vì sao giải được: cố định hành động thì bỏ được $\max$, mỗi cách gán chỉ còn một hệ tuyến tính.
- Khác (a): giải $m^n$ hệ thay vì một.
- Kể lại được. Còn ba chỗ tinh chỉnh:
  - Ô vàng không có nhãn. Sinh viên phải tự hiểu "vàng = lớn nhất mỗi cột". Trong cùng mạch, màu vàng ở L04-1-02 lại có nghĩa "phần đổi giữa hai phương trình", và ở L04-1-07 có nghĩa "bảng quá lớn".
  - Hộp "$\pi_*$ ?" và dòng "chưa rõ tồn tại" chưa được nối với tình huống cụ thể: không hàng nào lớn nhất ở mọi cột.
  - Chữ "ô" trong "m hành động/ô" lệch với "n trạng thái" ngay bên trái.

**c) Kiểm một ứng viên bằng phép nhìn trước một bước (L04-1-06)**
- Ý tưởng: thế bảng của ứng viên vào vế phải có $\max$. Nếu nhận lại đúng bảng đó thì ứng viên tối ưu.
- Các bước bằng lời:
  - Ở Mát, với từng hành động, tính thưởng cộng một nửa giá trị kế. Giá trị kế lấy từ bảng của $\pi_1$, trung bình theo xác suất trên đồ thị (đó là số $3$).
  - Lấy số lớn hơn và so với $\tfrac72$.
  - Làm tương tự ở Nóng.
  - Hai trạng thái đều khớp, nên $v_{\pi_1}$ là nghiệm phương trình tối ưu và $\pi_1$ tối ưu (Bài 03).
- Vì sao giải được: chỉ một phép thế, nhưng phải có ứng viên trước. Điều này khớp với "chỉ kiểm bảng cho sẵn" ở L04-1-02.
- Khác (b): rẻ hơn nhiều, nhưng không tự tìm ra ứng viên.
- Chỗ phải đoán (L04-1-06):
  - Trang không gọi hai dòng kiểm là "vế phải" của phương trình dưới ở L04-1-02. Sinh viên phải ghép nhờ mã màu.
  - Trang không đặt cạnh nhau cái giá của hai cách: liệt kê tốn 4 hệ, kiểm tốn một phép thế.

**d) Gợi ý "thế vào vế phải, lặp" (L04-1-05, L04-1-01, L04-1-04, L04-1-09)**
- Ý tưởng: lấy một bảng, thế vào vế phải, được bảng mới, rồi lặp. Không giải hệ, không liệt kê.
- L04-1-04 cho biết sẽ có hai loại vế phải: "lặp vế phải" (không $\max$) và "vế phải có max".
- Bắt đầu từ bảng nào, dừng khi nào: để dành cho mạch 2. Hợp lý.

### 3. Các công thức chính

**Phương trình Bellman kỳ vọng (L04-1-02)**
- $v_\pi(s)$ (lục): giá trị cần tính.
- $\sum_a\pi(a\mid s)$ (tím, nền vàng): trung bình theo xác suất chính sách chọn $a$.
- $p(s',r\mid s,a)$: xác suất sang $s'$ với thưởng $r$, biết từ giả thiết.
- $r$ (cam): thưởng ngay.
- $\gamma\,v_\pi(s')$ (lam nhân lục): giá trị kế đã chiết khấu.
- Kể lại được nhờ dòng chú giải màu.

**Phương trình tối ưu (L04-1-02)**
- Chỉ phần nền vàng đổi: trung bình theo $\pi$ thành $\max_a$.
- Ẩn viết là $v$, không có chỉ số, khớp với "chưa rõ có nghiệm".
- Kể lại được.

**$\tfrac23n^3$ (L04-1-05) và $\tfrac23\cdot324^3$ (L04-1-08)**
- Số phép tính để giải hệ $n$ ẩn. "n gấp 10: gấp 1000" cho thấy ý nghĩa của mũ 3.
- Có dòng thay số. Kể lại được.

**$m^n$ (L04-1-05), $2^2$ (L04-1-06), $2^{324}$ (L04-1-08)**
- Số cách gán, cũng là số lần giải hệ (mũi tên "$m^n$ lần").
- "Vì mỗi ô chọn độc lập" giải thích dạng lũy thừa.
- Kể lại được.

**Hai dòng kiểm và dòng $3=\tfrac12\cdot\tfrac72+\tfrac12\cdot\tfrac52$ (L04-1-06)**
- Mỗi số hạng = thưởng (cam) + $\tfrac12$ (lam; chip $\gamma=1/2$ trên hình) × giá trị kế (lục).
- Khung kèm "nh: $\pi_1$", "ch: $\pi_1$" chỉ hành động của $\pi_1$.
- $\tfrac72$ ở nhánh "chậm" từ Mát: chậm thì về Mát với xác suất 1.
- $0$ ở nhánh "nhanh" từ Nóng: Quá nhiệt có $v=0$.
- Kể lại được đủ. Dòng "$3=\dots$" vẫn đứng riêng, chưa có dấu nối vào số hạng dùng nó (tinh chỉnh).

**"cần $v_*$" (L04-1-07)**
- $v_*$ xuất hiện lần đầu trong mạch mà không được nhắc lại.
- Ô có viền, và chú giải gọi viền là "nghiệm Bellman". Sinh viên sẽ hiểu $v_*$ là nghiệm của phương trình tối ưu, trong khi ba trang trước vừa nói "chưa rõ có nghiệm" và "chưa rõ tồn tại". **Mâu thuẫn trên mặt trang (L04-1-07).**

---

## Đối chiếu với nhận xét trước

| Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|
| L04-1-07: hàng "cần tìm"/vai trò bài toán | Làm một phần | Có hàng "bài toán" và hai nền màu "tìm chính sách / ước lượng". Nhờ đó thấy Rust không tìm chính sách. Nhưng bài toán 1 vẫn không có cột; hai nền màu rất nhạt, gần như không phân biệt được |
| L04-1-07: ô Rust nối với nghiệm Bellman | Làm một phần, sinh lỗi mới | "điểm bất động Bellman" thành "cần $v_*$". Bỏ được thuật ngữ chưa định nghĩa, nhưng đưa vào $v_*$ cùng chú giải "nghiệm Bellman", nên ngầm khẳng định tồn tại nghiệm |
| L04-1-07: "quy mô" thành "số trạng thái" | Chưa làm | Vẫn trộn dặm, "từng động cơ", tài xế |
| L04-1-07: bỏ dòng nguồn trùng chân thẻ | Chưa làm | — |
| L04-1-07: chú giải "viền: lặp vế phải" | Chưa làm | — |
| L04-1-03: gộp còn 5 dòng | Chưa làm | Lần thứ hai không sửa; vẫn trái NT-RL-13 |
| L04-1-06: kết luận "vế phải trả lại đúng $v_{\pi_1}$" | Chưa làm | Cầu nối với "thế vào vế phải, lặp" vẫn chỉ dựa vào màu |
| L04-1-06: ngoặc dưới số $3$ | Chưa làm | Dòng $3=\dots$ đã dời sang phải, gần dòng M hơn, nhưng vẫn đứng riêng |
| L04-1-06: đánh dấu "so bảng" | Đã làm (tô vàng, đóng khung hai ô $\pi_1$) | Tốt. Thiếu nhãn cho nghĩa của màu vàng |
| L04-1-05: mũi tên $p$ vào hộp "giải"; "$m^n$ lần" | Đã làm | Tốt: chuỗi "liệt kê → $m^n$ lần → giải hệ" cho thấy liệt kê gọi đánh giá |
| L04-1-05: "ô" thành "trạng thái" | Chưa làm | Tinh chỉnh |
| L04-1-08: biểu đồ cột trục log | Chưa làm | — |
| L04-1-02: "Trên:/Dưới:" không thuộc danh sách nhãn | Chưa làm | Văn phong, nhỏ |
| L04-1-04, L04-1-01: "đánh giá tới hội tụ", "thay cho giải hệ" | Chưa làm | Tùy chọn (xem dưới) |
| Mô tả hình trong `mach.md` khớp ảnh | Chưa khớp | L04-1-05 ("1 hành động mỗi ô, mⁿ hệ") và L04-1-07 ("Cần tìm", "điểm bất động Bellman") còn theo bản cũ |

---

## Kiểm trình tự NT-RL-14 cho cả bài (mười bước, hai bài toán)

| Bước | Bài toán 1: đánh giá | Bài toán 2: điều khiển | Nhận xét |
|---|---|---|---|
| 1. Bài toán | L04-1-05 | L04-1-05; nêu lại ở L04-4-01 | Đúng |
| 2. Ví dụ (xe đua) | L04-1-06 (bảng bốn chính sách) | L04-1-06 (kiểm $\pi_1$); L04-4-02 | Đúng; một ví dụ chung |
| 3. Ứng dụng có nguồn | **Không có**: L04-1-07 chỉ có "tìm chính sách" và "ước lượng"; mạch 2 không có trang ứng dụng | L04-1-07 (Golabi, Simão); L04-4-03 (notebook) | **Lệch ở L04-1-07** |
| 4. Tính chất | L04-2-01 → L04-2-04 | L04-4-04, L04-4-05 | Đúng |
| 5. Ý tưởng + một cập nhật tính tay | L04-2-05 ($V_2(\mathrm M)=\tfrac{11}4$) | L04-4-06 ($Q_V(\mathrm M,\mathrm{ch})=\tfrac23$) | Đúng |
| 6. Listing, hàm con có tên | L04-2-06 (QUÉT-ĐỒNG-BỘ) | L04-4-07 (CẢI-THIỆN-THAM-LAM) | Đúng |
| 7. Chạy tay hiện dần | L04-2-07 | L04-4-08 | Đúng, ngay sau listing |
| 8. Cài đặt | L04-2-08 | L04-4-09 | Đúng |
| 9. Hội tụ, chệch–phương sai, chi phí | L04-2-09, L04-2-10 | L04-4-10 → L04-4-13 (có "chệch do gộp ô") | Đúng; L04-4-13 đã có dòng chệch |
| 10. Cải tiến (vòng rút gọn, giới hạn bằng số) | Mạch 3: tại chỗ ("9 lượt", L04-3-01); thứ tự quét (7 so với 9 lượt, L04-3-05) | Mạch 5: lặp giá trị ("9 lượt", L04-5-01); tổng quát (L04-5-08); bất đồng bộ ("736 lượt × 324 ô", L04-5-09) | Đúng. Ngoài phạm vi chấm: L04-5-08 chỉ có con số trong hình, không có câu mở nêu giới hạn bằng số |
| Câu hỏi / bài tập | L04-1-08; L04-2-11, L04-2-12; L04-3-06, L04-3-07 | L04-4-14, L04-4-15; L04-5-11, L04-5-12; bài tổng hợp có lời giải ở L04-5-13, L04-5-14 | Đúng: mỗi mạch có "Câu hỏi:", bài tổng hợp ở cuối mạch nội dung cuối |

**Khung mở đầu.**
- Thứ tự: bìa (L04-1-01, một dòng khoảng 14 âm tiết, dưới trần 22), tiên quyết và quy ước màu (L04-1-02), mục tiêu (L04-1-03), nội dung (L04-1-04), rồi bài toán → ví dụ → ứng dụng → câu hỏi, và vấn đề trung tâm (L04-1-09). Thứ tự đúng.
- 6 mạch, dưới trần 8.
- Riêng L04-1-03 có 6 dòng, vượt khung 3–5.

**Mạch mở đầu so với yêu cầu.**
- Giới hạn của Bài 03:
  - "$n^3$": "hệ n ẩn: ⅔n³" (L04-1-05). Đạt.
  - Phi tuyến: "có max: phi tuyến" (L04-1-05). Đạt.
  - Chỉ kiểm ứng viên cho sẵn: "chỉ kiểm bảng cho sẵn" (L04-1-02). Đạt.
- Hai bài toán khi biết mô hình (L04-1-05): đạt.
- Ví dụ xe đua (L04-1-06): đạt.
- Ứng dụng có nguồn (L04-1-07): đạt cho bài toán 2, thiếu cho bài toán 1.

**Ranh giới với Bài 02–03.**
- L04-1-02 chỉ "Nhắc lại", không định nghĩa lại khái niệm nào.
- Giả thiết đúng như ghi chú: MDP hữu hạn, biết $p$, $\gamma<1$.
- Tồn tại của $v_*$:
  - L04-1-02, L04-1-05 và L04-1-06 giữ đúng: viết ẩn là $v$, ghi "chưa rõ có nghiệm", "chưa rõ tồn tại", hộp $\pi_*$ viền đứt có dấu "?". Kết luận ở L04-1-06 chỉ là chứng nhận trên một ứng viên.
  - **L04-1-07 mới lệch:** "cần $v_*$" cùng chú giải "viền: nghiệm Bellman" ngầm nói phương trình tối ưu có nghiệm, trước khi L04-4-11 (c) và L04-4-12 (3) chứng minh điều đó.

---

## Nhận xét và đề xuất theo trang (ưu tiên giảm dần)

### L04-1-07: Ứng dụng

**Vấn đề:**
1. Bài toán 1 không có ứng dụng (lệch bước 3).
2. "cần $v_*$" cùng "viền: nghiệm Bellman":
   - dùng $v_*$ chưa nhắc lại trong mạch;
   - ngầm khẳng định phương trình tối ưu có nghiệm;
   - vẫn không nói vì sao bài toán ước lượng cần nghiệm đó.
3. Hai nền màu "tìm chính sách" (tím nhạt) và "ước lượng" (xám nhạt) gần như không phân biệt được trên ảnh.
4. Hàng "quy mô" trộn ba đơn vị (dặm, động cơ, tài xế), nên không đọc được như $n$ của $\tfrac23n^3$ ở trang trước.
5. Dòng nguồn cuối trang trùng với chân mỗi thẻ. Ước tính trang khoảng 27–29 âm tiết, sát trần 30 của trang có hình.

**Đề xuất (không thêm trang, không thêm hàng):**
- **Ô Rust:** đổi "cần $v_*$" thành "mỗi bộ tham số: giải phương trình tối ưu". Câu này nêu đúng nhu cầu (mỗi lần thử phải giải phương trình), không đưa ký hiệu mới, không khẳng định tồn tại.
- **Chú giải viền:** đổi thành "viền: lặp vế phải", nếu nguồn xác nhận Rust dùng phép lặp co (xem câu hỏi cho tác giả). Khi đó thẻ Rust nối thẳng với "thế vào vế phải, lặp" ở L04-1-05.
- **Hàng "quy mô" (thay bằng hàng mới):** thay bằng hàng "đánh giá dùng để". Hàng này vừa bỏ được chỗ trộn đơn vị, vừa cho bài toán 1 một chỗ trên trang. Ví dụ, nếu nguồn xác nhận:
  - Golabi: "so chi phí chính sách cũ, mới";
  - Rust: "tính giá trị mỗi bộ tham số";
  - Simão: "giá trị biên của tài xế".
- **Nền màu:** thay hai nền nhạt bằng thẻ chữ trong ô "bài toán", cùng kiểu thẻ "bài toán / thuật toán / cải tiến" ở L04-1-04. Ghi "bài toán 2" hoặc "bài toán 1 + 2", để vai trò đọc được không cần màu.
- **Dòng nguồn:** bỏ dòng cuối trang, vì chân thẻ đã ghi tác giả và năm. Phần âm tiết dôi ra dùng cho hàng mới.
- **Mô tả hình:** cập nhật trong `mach.md` cho khớp ảnh.

### L04-1-03: Mục tiêu học tập

**Vấn đề:** 6 dòng, vượt khung 3–5 dòng (NT-RL-13). Lần thứ hai chưa sửa.

**Đề xuất (5 dòng, mỗi dòng gắn một mạch):**
1. Giải thích tính co của toán tử Bellman.
2. Thực hiện đánh giá lặp và tại chỗ.
3. Giải thích định lý cải thiện chính sách.
4. Thực hiện lặp chính sách; chứng minh ổn định thì tối ưu.
5. Thực hiện lặp giá trị; so chi phí, hội tụ với lặp chính sách.

### L04-1-06: Ví dụ xe đua

**Đã tốt:**
- Đồ thị và công thức dùng chung mã tím.
- Hai ô vàng của $\pi_1$ làm hiện bước "so bảng".
- Bảng "liệt kê $2^2$ hệ" là dòng thay số của $m^n$.
- Mọi số kiểm lại đúng: $v_{\pi_1}=(\tfrac72;\tfrac52)$, luôn chậm $(2;2)$, luôn nhanh $(-\tfrac23;-10)$, $\pi_2$ $(2;-10)$; $\tfrac{11}4$, $\tfrac72$, $\tfrac52$.

**Vấn đề:**
1. Hai dòng kiểm không được gọi là "vế phải", nên chưa nối bằng chữ với "thế vào vế phải, lặp" (L04-1-05) và "vế phải có max" (L04-1-04).
2. Ô vàng không có nhãn. Màu vàng trong mạch đang mang ba nghĩa: phần đổi (L04-1-02), lớn nhất mỗi cột (L04-1-06), bảng quá lớn (L04-1-07).
3. Dòng "$3=\dots$" đứng riêng, chưa có dấu nối vào số hạng dùng nó.
4. Trang chưa đặt cạnh nhau cái giá của hai cách: 4 hệ để tìm ứng viên, 1 phép thế để kiểm.

**Đề xuất:**
- **Kết luận:** "Kết luận: vế phải trả lại đúng $v_{\pi_1}$, nên $\pi_1$ tối ưu (Bài 03)." Câu này không dài hơn câu hiện tại.
- **Ô vàng:** đặt thẻ nhỏ "lớn nhất mỗi cột" (4 âm tiết, không tính) ngay bên phải hai ô. Có thể đổi màu vàng ở đây thành viền đậm, để vàng chỉ còn một nghĩa trong mạch.
- **Số 3:** bỏ dòng riêng. Thay bằng ngoặc dưới chữ $3$ đầu tiên ở dòng M, ghi $\tfrac12\cdot\tfrac72+\tfrac12\cdot\tfrac52$. Dòng N dùng lại số đó. Làm vậy bớt được một công thức trên trang.
- **Cái giá (tùy chọn):** sửa đầu bảng thành "liệt kê: $2^2$ hệ", và gắn cạnh hai dòng kiểm một thẻ "kiểm: 1 phép thế". Hai thẻ đặt đối diện nhau cho thấy vì sao trang có cả bảng lẫn dòng kiểm.

### L04-1-08: Câu hỏi CartPole

**Vấn đề:** $10^{105}$ chỉ viết bằng chữ, sinh viên không cảm được độ "bùng nổ".

**Đề xuất:** thay dòng "Một hệ …" bằng biểu đồ cột ngang, trục log, tiêu đề trục "số phép tính". Nhãn mỗi cột ≤ 5 âm tiết, để trang có hình giữ được trần 30.
- "xe đua, liệt kê": $4\cdot\tfrac23\cdot2^3\approx21$;
- "CartPole, 1 hệ": $2{,}3\cdot10^7$;
- "CartPole, liệt kê": $\approx10^{105}$, tô cam;
- vạch đứt "một năm máy": $10^9$ phép/giây × $3{,}2\cdot10^7$ giây $\approx3\cdot10^{16}$.

Cột cam vượt vạch tới 89 bậc mười, sinh viên nhìn là thấy.

### L04-1-05: Hai bài toán

**Đã tốt:** chuỗi "liệt kê → $m^n$ lần → giải hệ → so bảng → $\pi_*$ ?" và mũi tên $p$ vào đúng hộp.

**Còn lại (tinh chỉnh):**
- "m hành động/ô" nên thành "m hành động/trạng thái", cho khớp "n trạng thái" bên trái.
- Dòng "chưa rõ tồn tại" có thể viết cụ thể thành "chưa rõ có π thắng mọi trạng thái". Câu này nối thẳng với hai ô vàng ở L04-1-06: ở xe đua có một hàng thắng mọi cột, nhưng nói chung thì chưa biết. Nếu vượt trần âm tiết, giữ như cũ.

### L04-1-02, L04-1-04, L04-1-01, L04-1-09 (tinh chỉnh)

- **L04-1-02:** "Trên:" và "Dưới:" không thuộc danh sách nhãn được phép. Đặt mỗi ý thành thẻ nhỏ ngay bên phải phương trình tương ứng ("tuyến tính; một ẩn mỗi trạng thái" và "có max; chỉ kiểm bảng cho sẵn; chưa rõ có nghiệm"), hoặc dùng nhãn "Diễn giải:".
- **L04-1-04 và L04-1-01:** L04-4-07 ghi "ĐÁNH-GIÁ(π) ▷ giải hệ". Vì thế nhãn "đánh giá tới hội tụ" (mũi tên 4 → 5) và cụm "thay cho giải hệ" ở bìa hơi lệch với listing. L04-5-01 lại kể vòng đánh giá bằng "9 lượt". Tác giả nên chọn một cách gọi cho cả bài. Không bắt buộc.
- **L04-1-09:** đạt.

---

## Điểm trừ (trang · tiêu chí · cách sửa)

1. **L04-1-07 · Mạch dẫn dắt (lệch trình tự, bước 3 của bài toán 1).** Bài toán đánh giá không có ứng dụng có nguồn. Sửa: thay hàng "quy mô" bằng hàng "đánh giá dùng để", và thêm thẻ "bài toán 1/2" trên từng thẻ.
2. **L04-1-03 · Mạch dẫn dắt (khung mở đầu, NT-RL-13).** 6 mục tiêu. Sửa: gộp thành 5 dòng như trên.
3. **L04-1-07 · Cân bằng trực giác–chứng minh (ranh giới tồn tại $v_*$).** "cần $v_*$" cùng "viền: nghiệm Bellman" khẳng định trước điều chỉ được chứng minh ở L04-4-11 (c). Sửa: "mỗi bộ tham số: giải phương trình tối ưu"; chú giải "viền: lặp vế phải".
4. **L04-1-07 · Ý đồ của mạch.** Không rút ra được vì sao ước lượng tham số cần nghiệm Bellman; hàng "quy mô" không đọc được như $n$. Sửa như mục 1 và 3.
5. **L04-1-06 · Từ lý thuyết đến thuật toán.** Hai dòng kiểm không được gọi là "vế phải". Sửa: "Kết luận: vế phải trả lại đúng $v_{\pi_1}$, nên $\pi_1$ tối ưu (Bài 03)."
6. **L04-1-08 · Trực quan hóa.** Sự bùng nổ chỉ viết bằng chữ. Sửa: biểu đồ cột trục log thay dòng thứ hai.
7. **L04-1-06, L04-1-07 · Trực quan hóa (mã màu).** Màu vàng mang ba nghĩa trong một mạch; ô vàng ở L04-1-06 không có nhãn; hai nền nhạt ở L04-1-07 khó phân biệt. Sửa: thẻ "lớn nhất mỗi cột"; thẻ chữ thay nền màu ở L04-1-07.
8. **L04-1-05, L04-1-06 · Liên kết ví dụ–toán (tinh chỉnh, không trừ điểm).** Chữ "ô" lệch với "trạng thái"; dòng "$3=\dots$" chưa nối vào số hạng. Sửa: "m hành động/trạng thái"; ngoặc dưới số $3$.

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Còn bốn điều cần tác giả xác nhận:
- **L04-1-07, nguồn cho bài toán 1.** Trong Golabi (1982), Rust (1987), Simão (2009), nguồn nào có bước đánh giá một chính sách cho sẵn, chẳng hạn so chi phí chính sách cũ và mới ở Arizona, hay giá trị biên của tài xế ở Simão? Nếu không nguồn nào có, tác giả muốn thay một thẻ bằng một ứng dụng đánh giá có nguồn khác, hay ghi rõ trên trang rằng đánh giá là bước con của cách giải?
- **L04-1-07, Rust.** Vòng trong của Rust có đúng là phép lặp co (rồi Newton–Kantorovich) không? Mô hình có bao nhiêu trạng thái quãng đường (người chấm nhớ là cỡ 90, cần kiểm)? Nếu đúng, có thể dùng chú giải "lặp vế phải" và đưa con số đó vào thẻ.
- **L04-1-06 và L04-4-11, L04-4-12.** Kết luận ở L04-1-06 dẫn "(Bài 03)" cho kết quả "nghiệm phương trình tối ưu thì tối ưu", nhưng L04-4-11 (b) lại chứng minh kết quả này như mới. Nếu Bài 03 đã có, L04-4-11 nên ghi "Nhắc lại". Nếu chưa, L04-1-06 đang dùng một kết quả chưa chứng minh.
- **L04-1-08 và L04-4-03.** CartPole 324 ô thuộc Bài 03 ("CartPole của Bài 03") hay notebook Bài 04 ("Notebook thực hành Bài 04")? Hai trang đang ghi khác nhau.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8 (giữa 8 và 9): giới hạn của Bài 03, hai bài toán, cái giá của liệt kê và câu hỏi trung tâm đều kể lại được từ trang, nhưng ở L04-1-07 không rút ra được vì sao bài toán của Rust "cần $v_*$" và đâu là ứng dụng của bài toán đánh giá. |
| Hiểu trực quan thuật toán | 9 | Mốc 9: chuỗi "liệt kê → $m^n$ lần → giải hệ → so bảng" ở L04-1-05 và hai ô $\pi_1$ được đánh dấu ở L04-1-06 làm giải hệ, liệt kê và phép kiểm kể lại được từng bước, có lý do; chỉ còn tinh chỉnh nhãn cho ô vàng và chữ "ô". |
| Mạch dẫn dắt | 8 | Mốc 8: thứ tự khung mở đầu đúng và mỗi trang đẩy câu hỏi thêm một bước, nhưng bài toán 1 vẫn thiếu ứng dụng (L04-1-07) và L04-1-03 vẫn 6 mục tiêu. |
| Trực quan hóa | 8,5 | Mốc 8 (giữa 8 và 9): sơ đồ L04-1-04, chuỗi hộp L04-1-05 và đồ thị tô tím L04-1-06 mang ý chính, nhưng sự bùng nổ ở L04-1-08 chỉ viết bằng chữ và màu vàng mang ba nghĩa trong mạch. |
| Liên kết ví dụ–toán | 9 | Mốc 9: mỗi số hạng của hai phương trình, $\tfrac23n^3$, $m^n$ và hai dòng kiểm đều kể lại được kèm dòng thay số ($2^2$, $2^{324}$, $3=\tfrac12\cdot\tfrac72+\tfrac12\cdot\tfrac52$); còn tinh chỉnh vị trí dòng $3$ và chữ "ô". |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8 (giữa 8 và 9): chi phí bậc ba, $m^n$ và "$\pi_1$ tối ưu" đều có trực giác và lý do, nhưng L04-1-07 mới ngầm khẳng định phương trình tối ưu có nghiệm ("cần $v_*$", "nghiệm Bellman") trước khi mạch 4 chứng minh. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8 (giữa 8 và 9): "thế vào vế phải, lặp" (L04-1-05) và "lặp vế phải / vế phải có max" (L04-1-04) đã nêu hướng, nhưng L04-1-06 chưa gọi hai dòng kiểm là phép thế vào vế phải, nên sinh viên phải ghép nhờ màu. |
