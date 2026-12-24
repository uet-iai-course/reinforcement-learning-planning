# Nhận xét của Claude CLI (thay Codex): mạch 6 "Tổng kết", Bài 04 (2026-12-25)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html` tại `90c014e` cộng thay đổi chưa commit; 9 trang (L04-6-00, L04-6-01, L04-6-02, L04-6-03, L04-6-04, L04-6-05, L04-6-06, L04-6-07, L04-6-08).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach6-2026-12-24-vong3.md`.
- Điểm: Ý đồ của mạch 8,5; Trả lời câu hỏi trung tâm 9,0; Mạch dẫn dắt 8,5; Bảng phương pháp và giới hạn 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Câu hỏi tự kiểm tra 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,07).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem phần "Tổng kết" (mạch 6) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html#/6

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
Ảnh đính kèm là 9 trang của phần này, đúng thứ tự trình chiếu (L04-6-00, L04-6-01, L04-6-02, L04-6-03, L04-6-04, L04-6-05, L04-6-06, L04-6-07, L04-6-08), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L04-6-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Trả lời câu hỏi trung tâm; Mạch dẫn dắt; Bảng phương pháp và giới hạn; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Câu hỏi tự kiểm tra. "Ý đồ của mạch" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mặt trang (ảnh và chữ trên trang). "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.
Phần này là mạch "Tổng kết"; ba tiêu chí riêng của mạch: "Trả lời câu hỏi trung tâm" (kết luận định tính kèm điều kiện cho câu hỏi trung tâm của bài); "Bảng phương pháp và giới hạn" (bảng các phương pháp của bài, có cột "Giới hạn" nêu giới hạn đã mở cải tiến kế tiếp); "Câu hỏi tự kiểm tra" (câu hỏi khái niệm và câu hỏi vận dụng, trả lời được từ những gì đã học).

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
# Nhận xét lần 4: Bài 04, mạch 6 "Tổng kết" (L04-6-00 … L04-6-08)

Tôi đã đọc 9 ảnh trang, `mach.md`, `cac-mach-khac.md` và nhận xét lần trước. Ảnh và `mach.md` khớp nhau. Riêng gốc mũi tên cong "đánh giá chính xác" ở L04-6-01: trên ảnh, gốc này vẫn nằm sát góc trên trái của khối 2.

## Kể lại như sinh viên

*(Chỉ dựa vào ảnh và chữ trên L04-6-00 … L04-6-08, cùng những gì đã học ở các mạch trước.)*

### 1. Ý đồ của phần này

Bài hỏi: khi biết hàm động lực $p$, phép lặp nào tính được $v_\pi$ và tìm được $\pi_*$, để khỏi giải hệ (mỗi lần $\tfrac23n^3$, L04-6-04) và khỏi đứng trước phương trình tối ưu có $\max$ mà chưa biết có nghiệm hay không. L04-6-02 khép ý này bằng câu "phương trình tối ưu có nghiệm". Mạch đi theo thứ tự: sơ đồ neo năm khối, mỗi khối có bảo đảm (viền liền) và giới hạn (nét đứt) nằm trên mũi tên sang khối sau (L04-6-01); trả lời hai vế, có giả thiết (L04-6-02); sáu kết quả cùng giả thiết của chúng (L04-6-03); bảng sáu phương pháp (L04-6-04, L04-6-05); cuối cùng là câu hỏi tự kiểm tra, bài tập và giới hạn chung "cần $p$".

Phần ý đồ kể lại được trọn từ mặt trang. Còn một chỗ hụt nhỏ: trang có $\tfrac23n^3$ và $O(n^2m)$ nhưng không nói lặp chỉ rẻ hơn khi số lượt đủ ít. Sinh viên dễ hiểu là lặp luôn rẻ hơn. Điều kiện "dưới $\tfrac{2n}{3m}$ lượt" chỉ có ở L04-2-10.

### 2. Từng phương pháp

**Đánh giá chính sách lặp (khối 2)**
- **Ý tưởng:** áp lặp lại phép nhìn trước theo $\pi$ lên một bảng thay cho giải hệ.
- **Cách chạy:** bắt đầu từ một bảng. Mỗi lượt tính lại mọi ô từ bảng cũ, rồi đo độ đổi lớn nhất $\Delta$. Khi $\Delta$ không vượt ngưỡng $\eta$ thì dừng.
- **Vì sao giải được:** $T_\pi$ co (L04-6-03, hàng 1), nên bảng tiến về $v_\pi$. Phần dư chặn sai số (hàng 2), nên sai số $\le\eta/(1-\gamma)$ (L04-6-04).
- **Khác cách trước:** không giải hệ.
- **Chỗ hụt:** ô Quy tắc nay có chữ "nhìn trước", tốt hơn lần trước. Nhưng một lượt *lấy trung bình theo xác suất chọn của $\pi$* thì sinh viên chỉ đoán được khi đối chiếu với "cực đại nhìn trước" ở trang sau.

**Cập nhật tại chỗ (khối 3)**
- **Ý tưởng:** dùng một bảng và ghi đè ngay giá trị vừa tính.
- **Cách chạy:** đi qua các ô theo một thứ tự. Ô sau đọc giá trị mới của ô trước.
- **Vì sao giải được:** vẫn về "cùng $v_\pi$". Nếu thứ tự tốt thì cần "ít lượt" hơn (L04-6-04).
- **Khác cách trước:** bỏ giới hạn "đọc bảng cũ". Nay kể lại được cả cái được.

**Lặp chính sách (khối 4)**
- **Ý tưởng:** đánh giá chính xác chính sách hiện có, đổi sang hành động tham lam theo $Q_V$, rồi lặp lại tới khi chính sách không đổi.
- **Cách chạy:** giải hệ để có $V=v_\pi$, rồi ở mỗi ô chọn hành động có giá trị nhìn trước lớn nhất. Nếu hòa thì giữ hành động cũ. Khi không ô nào đổi thì dừng với nhãn "ổn định".
- **Vì sao giải được:**
  - lợi một bước không âm kéo theo lợi thật không âm (hàng 3);
  - giá trị tăng chặt nên số vòng không vượt số chính sách (hàng 4);
  - ổn định thì tối ưu (hàng 5), nên phương trình tối ưu có nghiệm (L04-6-02).
- **Khác cách trước:** cách trước "chỉ đánh giá"; cách này tìm được $\pi_*$.
- **Chỗ hụt nhỏ:** Quy tắc ghi "giải hệ ($\tfrac23n^3$)", còn Giới hạn ghi "đánh giá tới hội tụ". Sinh viên có thể thắc mắc giải hệ thì "hội tụ" ở đâu.

**Lặp giá trị (khối 5)**
- **Ý tưởng:** mỗi lượt lấy ngay cực đại của giá trị nhìn trước, không đánh giá trọn.
- **Cách chạy:** áp $T_*$ cho cả bảng và đo $\Delta_*$. Khi $\Delta_*\le\eta$ thì dừng. Sai số khi đó $\le\eta/(1-\gamma)$, nhưng chính sách trả về "chưa chứng nhận" (L04-6-02).
- **Vì sao giải được:** $T_*$ co (hàng 1).
- **Khác cách trước:** bỏ việc "đánh giá tới hội tụ".
- **Chỗ hụt:** chặn theo phần dư của $T_*$ không có hàng nào ở L04-6-03 làm căn cứ, vì hàng 2 chỉ viết cho $T_\pi$.

**Lặp chính sách tổng quát**
- **Ý tưởng:** mỗi vòng cải thiện tham lam một lần, rồi chạy $\ell$ lượt $T_\pi$, vì mỗi lượt $T_\pi$ rẻ hơn $T_*$ $m$ lần.
- **Vì sao giải được:** hai đầu thừa hưởng bảo đảm đã có: $\ell=1$ là lặp giá trị, $\ell\to\infty$ là lặp chính sách.
- **Chỗ hụt:**
  - *Vì sao $T_\pi$ rẻ hơn $T_*$ $m$ lần* thì **không rút ra được từ trang chiếu (L04-6-05 đối chiếu L04-6-04)**. L04-6-04 vừa ghi chính $T_\pi$ tốn $O(n^2m)$, bằng chi phí của $T_*$. Hai trang mâu thuẫn nhau nếu không nói thêm "chính sách tham lam là tất định, mỗi ô một hành động: $O(n^2)$".
  - *Với $\ell$ ở giữa thì bảo đảm gì* cũng **không rút ra được từ trang chiếu (L04-6-05)**. Trên sơ đồ L04-6-01, ý này chỉ hiện qua việc thẻ "tổng quát" không có chấm nối tới hộp bảo đảm, mà sơ đồ không có chú giải cho chi tiết này.

**Quy hoạch động bất đồng bộ**
- **Ý tưởng:** mỗi bước chỉ gán lại một ô $\sigma_t$ do lịch chọn.
- **Cách chạy:** lịch chọn một ô, áp $T$ cho riêng ô đó, các ô khác giữ nguyên.
- **Vì sao giải được:** nếu mỗi ô được gán vô hạn lần thì hội tụ về điểm bất động của $T$, nhờ "co theo đoạn" (L04-6-03, hàng 6).
- **Khác cách trước:** bỏ giới hạn "quét mọi trạng thái".
- **Chỗ hụt nhỏ:** "đoạn" là gì phải nhớ từ L04-5-10.

### 3. Từng công thức chính

- **Hàng 1, $\lVert TU-TV\rVert_\infty\le\gamma\lVert U-V\rVert_\infty$.** Một lượt thu độ lệch lớn nhất giữa hai bảng lại ít nhất $\gamma$ lần. Kể lại được, nhưng ký hiệu $\lVert\cdot\rVert_\infty$ không được nhắc trên trang.
- **Hàng 2, $\lVert V-v_\pi\rVert_\infty\le\lVert T_\pi V-V\rVert_\infty/(1-\gamma)$.** Vế trái là sai số thật, không đo được. Tử số là phần dư, đo được trên bảng. $1/(1-\gamma)$ là hệ số phóng đại. Kể lại được. Tuy vậy, cột Bảo đảm ở L04-6-04 và L04-6-05 viết $\Delta$, $\Delta_*$ mà không có chữ "phần dư", nên sinh viên phải tự nối hai ký hiệu này với hàng 2.
- **Hàng 3, $v_{\pi'}-v_\pi\ge T_{\pi'}v_\pi-v_\pi\ge0$.** Lợi một bước là chặn dưới của lợi thật. Kể lại được.
- **Hàng 4, $I\le\prod_s|\mathcal A(s)|$: tăng chặt.** Nay có lý do. Từ "tăng chặt" sang "không gặp lại chính sách cũ" chỉ còn một bước nhảy nhỏ.
- **Hàng 5, $v_\pi=T_*v_\pi\Rightarrow v_\pi=v_*$; co: duy nhất.** Một lượt cực đại không đổi bảng thì bảng là $v_*$, và tính co cho thấy nghiệm duy nhất. Kể lại được.
- **Hàng 6, $V_t\to v,\ v=Tv$.** Kể lại được, trừ chữ "đoạn".
- **Hai dòng hiển thị.**
  - Dòng 1: lợi một bước được cộng dồn dọc đường đi theo $\pi'$, mỗi bước nhân thêm $\gamma$. Kể lại được nhờ "$P^k_{\pi'}$: chuyển $k$ bước".
  - Dòng 2 còn hai bước ngầm: "$T_{\pi'}v_\pi\le T_*v_\pi$ vì $T_*$ lấy cực đại" và "$P^k_{\pi'}\ge0$ nên lợi âm cộng dồn vẫn âm". **Hai bước này không rút ra được từ trang chiếu (L04-6-03).**
- **L04-6-04, L04-6-05.** $T_\pi^\ell$, $\sigma_t$, $\pi^{(0)}$, $V_0$, $\ell$ đều có nghĩa. $n$, $m$ là "số trạng thái, số hành động" thì phải nhớ từ L04-1-05.

**Những chỗ cần sửa trước:**
- L04-6-05 đối chiếu L04-6-04: mâu thuẫn về chi phí của $T_\pi$.
- L04-6-03: hai bước ngầm ở dòng 2.
- L04-6-03: hàng 2 chỉ viết cho $T_\pi$.
- L04-6-01: thẻ "ℓ cố định" nay lệch với bảng (xem phần trình tự).

## Đối chiếu với nhận xét trước

| Trang | Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|---|
| L04-6-03 | Bỏ "$v_*$ duy nhất" khỏi hàng 1, chuyển sang hàng 5 | Đã làm | Tốt. Hàng 1 nay chỉ còn "$T_\pi,T_*$ co"; hàng 5 có "co: duy nhất". Lỗi trình tự của lần trước đã hết. |
| L04-6-01, L04-6-04 | Một tên chung cho giới hạn của lặp chính sách | Đã làm | Tác giả chọn "đánh giá tới hội tụ" cho cả hai chỗ, khớp L04-1-04. Tốt. |
| L04-6-04 | Cái được của tại chỗ | Đã làm | "thứ tự tốt ít lượt". Tốt. |
| L04-6-05 | Giới hạn của lặp giá trị nêu bằng con số; tổng quát có lý do | Đã làm | "mỗi lượt cực đại, $O(n^2m)$" và "rẻ hơn $T_*$ $m$ lần". Đúng hướng, nhưng sinh ra mâu thuẫn với $O(n^2m)$ của $T_\pi$ ở L04-6-04. |
| L04-6-04 | $T_\pi$ bằng lời | Làm một phần | Có "nhìn trước", chưa có "trung bình theo $\pi$". |
| L04-6-04, L04-6-05 | Bảo đảm dạng có số | Đã làm (ngoài đề xuất) | "$\Delta\le\eta\Rightarrow$ sai số $\le\tfrac{\eta}{1-\gamma}$". Tốt, và câu 2 ở L04-6-06 nay có căn cứ trực tiếp trên bảng. |
| L04-6-03 | Lý do cho hàng 4 và hàng 6 | Làm một phần | "tăng chặt", "co theo đoạn". Ngắn, đủ gợi. |
| L04-6-03 | Nhãn "Cách khác" | Đã đổi | Nay là "Hàng 5; …". Hết nhầm nghĩa, nhưng "Hàng 5;" không phải nhãn trong danh sách được phép. Hai bước ngầm vẫn còn. |
| L04-6-03 | Hàng 2 viết chung cho $T$ | Chưa làm | |
| L04-6-03 | Giả thiết hàng 5 ghi "hàng 4" | Chưa làm | Sinh viên không thấy chính sách ổn định đến từ đâu. |
| L04-6-01 | Gốc mũi tên cong; "MDP hữu hạn" ở khối 1; chú giải chấm nối | Chưa làm | |
| L04-6-01 | Thẻ "ℓ cố định" | Chưa làm | Nay thành lỗi, vì bảng đã đổi giới hạn sang "mỗi lượt cực đại". |
| L04-6-02 | Hai vế song song; nền màu theo hai ngoặc | Chưa làm | |
| L04-6-04 | Dòng "Ký hiệu: $n$, $m$" | Chưa làm | |
| L04-6-04, L04-6-05 | Viền đứt ô Giới hạn, mũi tên nối, hàng xám nối hai trang | Chưa làm | |
| L04-6-06 | "Không biết $p$ thì sao?" nói rõ cần trả lời gì | Chưa làm | |
| L04-6-07 | Ô trống hàng 3; hàng bài tập tổng hợp | Chưa làm | |
| L04-6-08 | Năm cho CS188; "và cộng sự" | Chưa làm | |

## Kiểm trình tự NT-RL-14 của cả bài

| Bước | Bài toán 1: đánh giá | Bài toán 2: điều khiển |
|---|---|---|
| Giới hạn Bài 03 | L04-1-02 (có $\max$, chỉ kiểm bảng cho sẵn, chưa rõ có nghiệm); L04-1-05 ($\tfrac23n^3$, $m^n$ hệ) ✓ | như cột trái ✓ |
| Bài toán → ví dụ → ứng dụng | L04-1-05 → L04-1-06 (xe đua) → L04-1-07 (Golabi, Rust, Simão) ✓ | L04-4-01, L04-4-02 ✓. L04-4-03 là notebook CartPole, chưa phải ứng dụng thực tế có nguồn; L04-1-07 bù được ⚠ |
| Tính chất | L04-2-01 → L04-2-04 ✓ | L04-4-04, L04-4-05 ✓ |
| Ý tưởng + một cập nhật tính tay | L04-2-05 ✓ | L04-4-06 ✓ |
| "Thuật toán." chia hàm con | L04-2-06 ✓ | L04-4-07 ✓ |
| Chạy tay hiện dần | L04-2-07 ✓ | L04-4-08 ✓ |
| Cài đặt | L04-2-08 ✓ | L04-4-09 ✓ |
| Hội tụ, chệch–phương sai, chi phí | L04-2-09, L04-2-10 ✓ | L04-4-10 → L04-4-13 ✓ |
| Cải tiến, vòng rút gọn | Mạch 3: "9 lượt" → ý tưởng → listing → chạy tay ✓ | Lặp giá trị ("9 lượt", L04-5-01) ✓; bất đồng bộ ("736 lượt × 324 ô") ✓. Tổng quát (L04-5-08) có một bước tính tay trong chú thích listing; con số giới hạn ("26 so với 20 ×$n^2$") cũng chỉ nằm trong chú thích, không đứng trước ý tưởng ⚠ |
| Câu hỏi, bài tập | L04-2-11, L04-2-12, L04-3-06, L04-3-07 ✓ | L04-4-14, L04-4-15, L04-5-11, L04-5-12; bài tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối (L04-5-13, L04-5-14) ✓ |

**Ranh giới với Bài 02–03:**
- Khái niệm cũ chỉ được nhắc lại (L04-1-02, L04-4-01) ✓.
- Giả thiết đúng như ghi chú ✓.
- Tồn tại $v_*$ được chứng minh qua chính sách ổn định (L04-4-11c, L04-4-12, L04-5-06a) ✓.
- Ở mạch 6, lỗi "$v_*$ duy nhất" đứng ở hàng 1 đã được sửa ✓.
- Cả bài 70 trang, 6 mạch ✓.

**Chỗ lệch trình tự trong mạch 6 (điểm trừ "Mạch dẫn dắt"):**
1. **L04-6-01 đối chiếu L04-6-05.** Trên sơ đồ, thẻ giới hạn giữa "lặp giá trị" và "tổng quát" vẫn là "ℓ cố định", trong khi bảng nay ghi "mỗi lượt cực đại, $O(n^2m)$". Lặp giá trị không có tham số $\ell$, nên "ℓ cố định" không thể là giới hạn của nó. Sinh viên đối chiếu sơ đồ với bảng sẽ thấy hai câu trả lời khác nhau cho cùng một mũi tên.
2. **L04-6-04 → L04-6-05.** Chuỗi "giới hạn → cải tiến kế" bị ngắt giữa hai trang mà không có dấu nối.
3. **L04-6-03, hàng 5.** Giả thiết "$\pi$ ổn định" không chỉ về hàng 4, nên trên bảng không thấy bước "lặp chính sách dừng → có chính sách ổn định → $v_*$ đạt được". Lỗi nhỏ, vì trình tự toán đã đúng.

## Nhận xét từng trang và đề xuất

**L04-6-00.** Đúng NT-RL-18. Không góp ý.

**L04-6-01. Sơ đồ neo.** Hình đọc đúng chuỗi bài toán → thuật toán chính → cải tiến. Các tinh chỉnh dưới đây đều là nhãn ≤ 5 âm tiết, không tốn số đếm:
- **Sửa trước nhất:** đổi thẻ "ℓ cố định" thành "mỗi lượt cực đại" (5 âm tiết) cho khớp ô Giới hạn ở L04-6-05.
- **Khối 1:** ghi "MDP hữu hạn, biết p, γ < 1" để khớp dòng Giả thiết của L04-6-02.
- **Mũi tên cong:** cho gốc mọc từ đỉnh đường đứt "giải hệ đắt", tách hẳn khỏi góc khối 2. Có thể đổi nhãn thành "đánh giá: giải hệ" để khớp listing L04-4-07.
- **Hộp "hội tụ về $v_*$":** đặt cạnh thẻ "tổng quát" một thẻ xám nhỏ "ℓ giữa: đọc thêm". Không có thẻ này thì không ai đọc ra ý nghĩa của hai chấm nối.

**L04-6-02. Trả lời câu hỏi.** Câu trả lời đã định tính, đủ giả thiết, chia đúng hai vế và khép được giới hạn của Bài 03. Tinh chỉnh:
- **Cụm dễ đọc sai.** "đánh giá lặp, tại chỗ hội tụ" có thể đọc thành "hội tụ ngay tại chỗ". Đề xuất "đánh giá lặp hay tại chỗ: sai số $\le\varepsilon$". Cách viết này cũng song song với vế lặp giá trị, vốn dùng bảo đảm dừng được.
- **Nối với "phép lặp nào".** Câu hỏi hỏi phép lặp, nên câu trả lời có thể gọi tên phép lặp bằng lời: "lặp phép nhìn trước: trung bình theo $\pi$" và "lặp phép nhìn trước: lấy cực đại". Đây cũng là dòng bìa L04-1-01.
- **Trực quan, không tốn chữ.** Xếp thành hai cột nền màu theo hai ngoặc "bài toán 1" và "bài toán 2" của L04-6-01. Giả thiết là dải ngang ở trên. Bất đồng bộ là dải ngang ở dưới, trải qua cả hai cột, nhờ đó bỏ được "(cả hai)". Gắn số tròn ②③④⑤ trước tên phương pháp như trên sơ đồ.
- **Kiểm lint.** Trang có năm ký hiệu nội dòng ($\gamma<1$, $p$, $v_\pi$, $\pi_*$, $\varepsilon$), trong khi trần là 4. Nếu lint báo, ghi "biết hàm động lực" thay cho $p$ ở dòng giả thiết.

**L04-6-03. Kết quả chính.** Trình tự đã đúng, và hàng 4, hàng 6 đã có lý do ngắn. Đề xuất, không thêm trang:
- **Hàng 2 viết chung cho $T$:** Kết quả "Phần dư chặn sai số ($T_\pi$, $T_*$)", Công thức $\lVert V-v\rVert_\infty\le\lVert TV-V\rVert_\infty/(1-\gamma)$, $v=Tv$. Khi đó chặn của lặp giá trị ở L04-6-05 có căn cứ.
- **Hàng 5, Giả thiết:** "$\pi$ ổn định (hàng 4), $\gamma<1$". Chỉ thêm số, không thêm âm tiết.
- **Khối hiển thị:**
  - Thay "Hàng 5;" bằng nhãn được phép: "Ý tưởng chứng minh. Hàng 5; $P^k_{\pi'}$: chuyển $k$ bước theo $\pi'$."
  - Đưa hai bước ngầm vào chính công thức hiển thị, vì công thức hiển thị không tính âm tiết. Viết $T_{\pi'}v_\pi\le T_*v_\pi=v_\pi$ thay cho "$v_\pi=T_*v_\pi\Rightarrow T_{\pi'}v_\pi\le v_\pi$". Thêm $\underbrace{P^k_{\pi'}\ge0}$ dưới dấu $\Rightarrow$ thứ hai.
- **Trực quan bằng số trong ô** (số trong ô bảng không tính âm tiết). Thêm một cột hẹp "Dùng cho" ghi số tròn của phương pháp:
  - hàng 1: ②③⑤;
  - hàng 2: ②⑤;
  - hàng 3–5: ④;
  - hàng 6: ⑤.

  Sinh viên nhìn vào là thấy kết quả nào đỡ phương pháp nào.
- **Kiểm lint.** Theo cách tôi đếm (nhãn hàng, giả thiết, các cụm "tăng chặt", "co: duy nhất", "co theo đoạn", mỗi công thức nội dòng tính 1), trang có thể đã chạm trần 60. Nên chạy `deck_lint.py` trước khi thêm chữ.

**L04-6-04, L04-6-05. Bảng phương pháp.** Đây là chỗ tiến bộ nhất của vòng này. Đủ sáu hàng và năm cột; bảo đảm có điều kiện dừng; chuỗi giới hạn khép kín: đọc bảng cũ → chỉ đánh giá → đánh giá tới hội tụ → mỗi lượt cực đại → quét mọi trạng thái → mỗi bước đọc $p$. Còn lại:
- **Mâu thuẫn chi phí, sửa trước nhất.** Ở hàng Tổng quát, đổi Quy tắc thành "tham lam, rồi $T_\pi^\ell$; $\pi$ tất định: $O(n^2)$, rẻ hơn $T_*$ $m$ lần". Cũng có thể ghi ở hàng Đánh giá lặp "$O(n^2m)$; $\pi$ tất định: $O(n^2)$". Cách sau rõ hơn, và tổng quát chỉ cần dẫn lại.
- **Đánh giá lặp, Quy tắc:** "trung bình nhìn trước theo $\pi$". Đặt cạnh "cực đại nhìn trước" của lặp giá trị thì thấy ngay chỗ khác nhau duy nhất.
- **Tổng quát:** ô Bảo đảm thêm "ℓ giữa: đọc thêm"; ô Dữ liệu thêm $V_0$, $\pi^{(0)}$ cho khớp listing L04-5-08.
- **Lặp giá trị, Bảo đảm:** thêm "$\pi_V$ chưa chứng nhận" để bảng tự trả lời vế "tìm $\pi_*$".
- **Ký hiệu:** dưới bảng L04-6-04 thêm "Ký hiệu: $n$ trạng thái, $m$ hành động; $\Delta$: phần dư."
- **Trực quan, không tốn âm tiết:**
  - viền đứt cho mọi ô Giới hạn, đúng chú giải của L04-6-01;
  - một mũi tên mảnh cong từ ô Giới hạn xuống tên phương pháp ở hàng dưới;
  - mép dưới L04-6-04 có "↓"; đầu L04-6-05 có một hàng xám nhắc lại "Lặp chính sách … đánh giá tới hội tụ";
  - số tròn ②–⑤ trước tên phương pháp.

**L04-6-06. Câu hỏi tự kiểm tra.** Bốn câu, mỗi câu kiểm một phân biệt hay một giả thiết. Nhờ ô Bảo đảm mới ở L04-6-04, câu 2 nay có căn cứ ngay trên bảng. Tinh chỉnh:
- Câu 4: thay "Không biết $p$ thì sao?" bằng "Không biết $p$: cột nào trong bảng không còn làm được?". Như vậy câu hỏi buộc nối với cột Dữ liệu dùng.
- Có thể thêm vào câu 4 "… mỗi vòng tốn bao nhiêu?" để dùng cột chi phí.

**L04-6-07. Bài tập về nhà.**
- Ghi "—" ở ô trống của hàng "3. Cập nhật tại chỗ".
- Thêm hàng "Tổng hợp: chi phí mỗi bước (cuối mục 5)", chỉ dẫn bằng tên, không ghi mã trang.

**L04-6-08. Tài liệu tham khảo.**
- Bổ sung năm cho CS188.
- Ghi "Golabi và cộng sự (1982)", "Simão và cộng sự (2009)" cho khớp L04-1-07.
- Câu "Giới hạn chung: mọi phương pháp trên cần $p$" giữ nguyên, vì đúng luật: nêu giới hạn cụ thể, không gọi tên bài sau.

## Điểm trừ theo tiêu chí

| Mã trang | Tiêu chí | Vấn đề | Cách sửa |
|---|---|---|---|
| L04-6-01, L04-6-05 | Mạch dẫn dắt | Thẻ "ℓ cố định" lệch ô Giới hạn "mỗi lượt cực đại" của lặp giá trị | Đổi thẻ thành "mỗi lượt cực đại" |
| L04-6-04 → L04-6-05 | Mạch dẫn dắt | Chuỗi giới hạn bị ngắt giữa hai trang | "↓" và hàng xám nhắc lại |
| L04-6-04, L04-6-05 | Bảng phương pháp và giới hạn | $T_\pi$ ghi $O(n^2m)$ ở L04-6-04 nhưng "rẻ hơn $T_*$ $m$ lần" ở L04-6-05; tổng quát thiếu bảo đảm cho $\ell$ ở giữa; lặp giá trị thiếu "$\pi_V$ chưa chứng nhận" | "$\pi$ tất định: $O(n^2)$"; "ℓ giữa: đọc thêm"; "$\pi_V$ chưa chứng nhận" |
| L04-6-03 | Cân bằng trực giác–chứng minh | Hai bước ngầm ở dòng 2 ($T_{\pi'}\le T_*$, $P^k\ge0$); hàng 1–2 không có lý do; nhãn "Hàng 5;" không thuộc danh sách | Đưa hai bước vào công thức hiển thị; nhãn "Ý tưởng chứng minh."; cột "Dùng cho" |
| L04-6-03, L04-6-04 | Liên kết ví dụ–toán | $\lVert\cdot\rVert_\infty$, $n$, $m$, $\Delta$ chưa được nhắc; hàng 2 chỉ cho $T_\pi$ nên $\Delta_*$ không có căn cứ | Dòng "Ký hiệu:"; hàng 2 viết chung cho $T$ |
| L04-6-02 | Trả lời câu hỏi trung tâm | "tại chỗ hội tụ" dễ đọc sai; hai vế không song song | "đánh giá lặp hay tại chỗ: sai số $\le\varepsilon$" |
| L04-6-06 | Câu hỏi tự kiểm tra | "Không biết $p$ thì sao?" chưa nói cần trả lời gì | "cột nào trong bảng không còn làm được?" |

## Câu hỏi cho tác giả

- Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Mọi đề xuất trên đều không thêm trang; deck giữ 70/72.
- Mốc 9 của "Cân bằng trực giác–chứng minh" đòi "trực giác trên ví dụ", trong khi TB32 cấm dùng số của ví dụ ở Tổng kết. Báo cáo này coi trực giác định tính (sơ đồ, cột "Dùng cho", lý do ngắn) là đủ. Câu này đã hỏi hai lần mà chưa có trả lời; xin xác nhận.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích, lý do và đường đi kể lại được từ L04-6-01, L04-6-02 và L04-6-04; còn hai chỗ không rút ra được từ trang chiếu (chi phí của $T_\pi$ ở L04-6-05, bảo đảm cho $\ell$ ở giữa). |
| Trả lời câu hỏi trung tâm | 9 | Mốc 9: định tính, đủ giả thiết, chia đúng hai vế và khép "phương trình tối ưu có nghiệm"; chỉ còn tinh chỉnh cụm "tại chỗ hội tụ" (L04-6-02). |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: đã sửa lỗi "$v_*$ duy nhất" và thống nhất tên giới hạn; còn thẻ "ℓ cố định" lệch bảng (L04-6-01) và chỗ ngắt giữa L04-6-04 và L04-6-05. |
| Bảng phương pháp và giới hạn | 8,5 | Giữa mốc 8 và 9: mỗi hàng đủ năm cột và giới hạn mở cải tiến kế tiếp; còn mâu thuẫn chi phí $T_\pi$ giữa L04-6-04 và L04-6-05, sinh viên phải đoán. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: $I$, $\sigma_t$, $P^k_{\pi'}$, $\ell$ đều có nghĩa; còn $\lVert\cdot\rVert_\infty$, $n$, $m$, $\Delta$ chưa được nhắc và $\Delta_*$ thiếu căn cứ ở hàng 2 (L04-6-03, L04-6-04). |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: hàng 4–6 nay có lý do ngắn, hàng 5 có dây chuyền; còn hai bước ngầm ở dòng 2 và hàng 1–2 không có lý do (L04-6-03). |
| Câu hỏi tự kiểm tra | 9 | Mốc 9: có câu khái niệm và câu vận dụng, mỗi câu kiểm một phân biệt hay một giả thiết; chỉ còn tinh chỉnh cách hỏi ở câu 4 (L04-6-06). |
