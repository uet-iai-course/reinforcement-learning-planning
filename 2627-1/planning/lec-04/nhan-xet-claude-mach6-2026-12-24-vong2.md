# Nhận xét của Claude CLI (thay Codex): mạch 6 "Tổng kết", Bài 04 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-04-giai-mdp-bang-quy-hoach-dong.html` tại `db2dfa3` cộng thay đổi chưa commit; 9 trang (L04-6-00, L04-6-01, L04-6-02, L04-6-03, L04-6-04, L04-6-05, L04-6-06, L04-6-07, L04-6-08).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach6-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,0; Trả lời câu hỏi trung tâm 8,5; Mạch dẫn dắt 8,0; Bảng phương pháp và giới hạn 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,29).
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
Tôi đã đọc hết 9 ảnh trang, `mach.md`, `cac-mach-khac.md` và nhận xét lần trước. Báo cáo đầy đủ ở dưới.

# Báo cáo góp ý lần 2: Bài 04, mạch 6 "Tổng kết"

**Lưu ý về đầu vào:** hình ở L04-6-01 khác phần mô tả hình trong `mach.md`. Ảnh ghi "giải hệ đắt", "đọc bảng cũ", "chỉ đánh giá", có thẻ vai trò và có nhãn "đánh giá chính xác". `mach.md` vẫn ghi "giải hệ n³", "đọc giá trị cũ", "tìm π: liệt kê", "bước đánh giá". Báo cáo này đọc theo ảnh. Phần mô tả hình (alt) của trang nên cập nhật theo hình mới.

## Kể lại như sinh viên

*(Chỉ dựa vào ảnh và chữ trên chín trang L04-6-00 … L04-6-08, cùng những gì đã học ở các mạch trước.)*

### 1. Ý đồ của phần này

Bài này hỏi: khi biết hàm động lực $p$, phép lặp nào tính được $v_\pi$ mà không giải hệ, và tìm được $\pi_*$ mà không liệt kê. Câu hỏi thứ hai khó hơn vì phương trình tối ưu có $\max$ và chưa rõ có nghiệm.

Phần tổng kết đi theo trình tự sau:
- Đặt lại câu hỏi cạnh sơ đồ năm khối "bài toán → thuật toán → cải tiến" (L04-6-01). Mỗi mũi tên mang giới hạn đã mở bước kế tiếp.
- Trả lời theo hai vế "Tính $v_\pi$" và "Tìm $\pi_*$", kèm giả thiết (L04-6-02).
- Gom năm kết quả toán học và một dòng chứng minh tồn tại $v_*$ (L04-6-03).
- Xếp sáu phương pháp vào bảng quy tắc, dữ liệu, bảo đảm, giới hạn (L04-6-04, L04-6-05).
- Kết bằng câu hỏi tự kiểm tra, bài tập, tài liệu và giới hạn chung "mọi phương pháp cần $p$".

Chỗ hụt: vì sao phải tránh giải hệ (tốn bao nhiêu) và các phép lặp rẻ hơn bao nhiêu thì *không rút ra được từ trang chiếu*. L04-6-01 chỉ ghi "giải hệ đắt", còn L04-6-02, L04-6-04 và L04-6-05 không có chi phí nào.

### 2. Từng phương pháp

**Đánh giá chính sách lặp**
- **Ý tưởng:** thay giải hệ bằng việc lặp "lượt đánh giá" $T_\pi$, bắt đầu từ một bảng bất kỳ.
- **Cách chạy:** giữ hai bảng. Mỗi lượt tính bảng mới hoàn toàn từ bảng cũ, rồi đo phần dư (hai bảng lệch nhau nhiều nhất bao nhiêu). Khi phần dư dưới ngưỡng $\eta$ thì dừng.
- **Vì sao giải được:** lượt đánh giá co (L04-6-03, hàng 1), nên bảng tiến về $v_\pi$ (khối 2: "hội tụ về $v_\pi$"). Phần dư chặn được sai số (hàng 2), nên biết lúc nào dừng.
- **Khác cách trước:** không giải hệ (mũi tên 1 → 2 mang nhãn "giải hệ đắt").
- **Chỗ thiếu:**
  - Một lượt làm gì với một ô (thưởng một bước cộng $\gamma$ lần trung bình giá trị kế theo $\pi$) thì *không rút ra được từ trang chiếu* (L04-6-04 chỉ ghi $V\leftarrow T_\pi V$).
  - Một lượt tốn bao nhiêu so với giải hệ thì *không rút ra được từ trang chiếu* (L04-6-01, L04-6-04).

**Cập nhật tại chỗ**
- **Ý tưởng:** dùng một bảng, ghi đè từng ô theo một thứ tự quét.
- **Cách chạy:** đi qua các trạng thái theo thứ tự. Ô vừa tính được ghi đè ngay, nên ô sau đọc được giá trị mới.
- **Vì sao giải được:** "cùng $v_\pi$, cùng hệ số co" (L04-6-04).
- **Khác cách trước:** bỏ giới hạn "đọc bảng cũ".
- **Chỗ thiếu:** đổi như vậy được lợi gì thì *không rút ra được từ trang chiếu* (L04-6-04). Bảo đảm giữ nguyên, còn lợi ích (đỡ một bảng; quét ngược hướng chuyển thì ít lượt hơn) không có trên trang.

**Lặp chính sách**
- **Ý tưởng:** đánh giá chính xác chính sách hiện có, đổi sang hành động tham lam, lặp lại tới khi chính sách không đổi.
- **Cách chạy:** giải hệ để có $V=v_\pi$. Ở mỗi trạng thái chọn hành động tốt nhất, hòa thì giữ hành động cũ. Chính sách không đổi thì dừng với nhãn "ổn định".
- **Vì sao giải được:**
  - Lợi một bước không âm kéo theo lợi thật không âm (hàng 3), nên giá trị không giảm qua các vòng.
  - Số vòng hữu hạn (hàng 4).
  - Chính sách ổn định thì tối ưu (hàng 5 và dòng "Cách khác"). Từ đó phương trình tối ưu có nghiệm (L04-6-02).
- **Khác cách trước:** giải bài toán 2. Cập nhật tại chỗ "chỉ đánh giá".
- **Chỗ thiếu:**
  - "Tham lam" xét theo đại lượng nào thì *không rút ra được từ trang chiếu* (L04-6-04 ghi "rồi tham lam").
  - Vì sao dừng sau hữu hạn vòng (giữ khi hòa nên giá trị tăng chặt, không gặp lại chính sách cũ) thì *không rút ra được từ trang chiếu* (L04-6-03 chỉ có công thức $I\le\prod_s|\mathcal A(s)|$).
  - Mũi tên cong "đánh giá chính xác" ở L04-6-01 xuất phát từ khối 2 (đánh giá *lặp*), trong khi L04-6-02 và L04-6-04 nói lặp chính sách *giải hệ*. Sinh viên phải đoán bước đánh giá dùng cách nào.

**Lặp giá trị**
- **Ý tưởng:** mỗi lượt lấy cực đại ngay, thay cho việc đánh giá tới hội tụ.
- **Cách chạy:** áp $T_*$ cho cả bảng, đo phần dư, dừng khi phần dư $\le\eta$. Chính sách trả về "chưa chứng nhận".
- **Vì sao giải được:** $T_*$ co (hàng 1) và $v_*=T_*v_*$ (khối 4), nên bảng hội tụ về $v_*$ (khối 5). Phần dư $\le\eta$ thì sai số $\le\eta/(1-\gamma)$ (L04-6-05).
- **Khác cách trước:** bỏ giới hạn "đánh giá tới hội tụ".
- **Chỗ thiếu:**
  - $T_*$ làm gì với một ô (cực đại theo hành động của giá trị nhìn trước) thì *không rút ra được từ trang chiếu* (L04-6-05).
  - Vì sao phần dư của $T_*$ cũng chặn sai số thì *không rút ra được từ trang chiếu* (L04-6-03, hàng 2 chỉ viết cho $T_\pi$).
  - Kết quả "$v_*$ là điểm bất động duy nhất của $T_*$" không có hàng ở L04-6-03.

**Lặp chính sách tổng quát**
- **Ý tưởng:** đứng giữa hai cực: mỗi vòng cải thiện tham lam rồi chạy $\ell$ lượt $T_\pi$.
- **Cách chạy:** như ý tưởng. Đọc được từ "tham lam, rồi $T_\pi^\ell$".
- **Vì sao giải được:** "$\ell=1$: lặp giá trị; $\ell\to\infty$: lặp chính sách" (L04-6-05), nên hai đầu thừa hưởng bảo đảm đã có.
- **Khác cách trước:** bỏ giới hạn "lượng đánh giá cố định".
- **Chỗ thiếu:** khối 5 ở L04-6-01 ghi chung "hội tụ về $v_*$" cho cả ba biến thể. Nhưng với $\ell$ ở giữa, L04-5-08 ghi "đọc thêm". Hình hứa nhiều hơn những gì đã chứng minh.

**Quy hoạch động bất đồng bộ**
- **Ý tưởng:** mỗi bước chỉ cập nhật một trạng thái do lịch chọn.
- **Cách chạy:** lịch chọn một trạng thái, áp $T$ cho riêng ô đó, các ô khác giữ nguyên.
- **Vì sao giải được:** mỗi trạng thái được chọn vô hạn lần thì hội tụ (L04-6-02). Lý do thì *không rút ra được từ trang chiếu*: L04-6-03 không có hàng cho kết quả này.
- **Khác cách trước:** bỏ giới hạn "quét mọi trạng thái" (L04-6-05).
- **Chỗ thiếu:**
  - Ở L04-6-01, thẻ nét đứt "quét mọi ô" nằm ngay dưới thẻ "bất đồng bộ". Theo chú giải nét đứt là giới hạn, nên sinh viên đọc thành "giới hạn của bất đồng bộ là quét mọi ô", ngược với L04-6-05.
  - Ký hiệu $\sigma_t$ *không được nhắc lại trên trang* (L04-6-05).

### 3. Từng công thức chính

**$\lVert TU-TV\rVert_\infty\le\gamma\lVert U-V\rVert_\infty$, $T\in\{T_\pi,T_*\}$ (L04-6-03, hàng 1)**
- $U$, $V$ là hai bảng; $T$ là một lượt (đánh giá hoặc cực đại).
- Ý nghĩa: sau một lượt, độ lệch giữa hai bảng nhỏ đi ít nhất $\gamma$ lần.
- $\lVert\cdot\rVert_\infty$ là độ lệch lớn nhất theo ô. Điều này *không được nhắc trên trang*, sinh viên phải nhớ từ L04-2-02. Đây là chỗ phải đoán nhỏ.

**$\lVert V-v_\pi\rVert_\infty\le\lVert T_\pi V-V\rVert_\infty/(1-\gamma)$ (hàng 2)**
- Vế trái là sai số thật, không đo được.
- Tử số là phần dư, đo được ngay trên bảng; nhãn hàng "Phần dư chặn sai số" đã nói rõ.
- $1/(1-\gamma)$ là hệ số phóng đại.
- Kể lại được.

**$v_{\pi'}-v_\pi\ge T_{\pi'}v_\pi-v_\pi\ge0$ (hàng 3)**
- Kể lại được nhờ nhãn hàng: "lợi một bước" là $T_{\pi'}v_\pi-v_\pi$, "lợi thật" là $v_{\pi'}-v_\pi$.

**$I\le\prod_s|\mathcal A(s)|$ (hàng 4)**
- $I$ là số vòng; $\prod_s|\mathcal A(s)|$ là số chính sách tất định.
- Cả hai *không rút ra được từ trang chiếu* (L04-6-03).

**$v_\pi=T_*v_\pi\Rightarrow v_\pi=v_*$ (hàng 5)**
- Kể lại được: một lượt cực đại không làm bảng đổi, tức chính sách "ổn định", thì chính sách đó tối ưu.

**Dòng "Cách khác"**
- $v_{\pi'}-v_\pi=\sum_k\gamma^kP_{\pi'}^k(T_{\pi'}v_\pi-v_\pi)$: lợi một bước được cộng dồn dọc đường đi theo $\pi'$, có chiết khấu. Nay kể lại được nhờ dòng "$P_{\pi'}^k$: chuyển $k$ bước theo $\pi'$".
- Chuỗi $v_\pi=T_*v_\pi\Rightarrow T_{\pi'}v_\pi\le v_\pi\Rightarrow v_{\pi'}\le v_\pi\Rightarrow v_*=\sup_{\pi'}v_{\pi'}=v_\pi$ kể lại được. Còn hai bước ngầm:
  - "$T_*$ là cực đại nên $T_{\pi'}v_\pi\le T_*v_\pi$".
  - "$P_{\pi'}^k\ge0$ nên tổng các số không dương thì không dương".
- Dòng không nói khác cách nào. Sinh viên không biết đường gốc là L04-4-12, vốn dùng định lý của Bài 03.

**$V\leftarrow T_*V$; $V(\sigma_t)\leftarrow(TV)(\sigma_t)$; $T_\pi^\ell$ (L04-6-05)**
- $T_*$ bằng lời và $\sigma_t$: *không rút ra được từ trang chiếu*.
- $T_\pi^\ell$ là "$\ell$ lượt": suy được.

**Tóm tắt những chỗ cần sửa trước:**
- L04-6-01: thẻ giới hạn trong khối 5 đặt lệch một ô; gốc của mũi tên "đánh giá chính xác".
- L04-6-02, L04-6-04: không còn chỗ nào cho thấy chi phí ($n^3$ so với một lượt).
- L04-6-03: thiếu hàng cho $v_*$ duy nhất và cho bất đồng bộ; $I$, $\prod$ chưa có lời; lý do dừng hữu hạn.
- L04-6-04, L04-6-05: "tham lam" theo đại lượng nào; $\sigma_t$; lợi ích của cập nhật tại chỗ.

## Đối chiếu với nhận xét trước

| Trang | Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|---|
| L04-6-01 | Thẻ vai trò, viền đậm cho thuật toán chính | Đã làm | Tốt. Chuỗi bài toán → thuật toán chính → cải tiến (TB32) đọc được ngay từ hình. |
| L04-6-01 | Nhãn "đánh giá chính xác", nét đứt từ "giải hệ" sang khối 4 | Làm một phần | Đã đổi nhãn và thêm nét đứt. Nhưng mũi tên cong vẫn đi ra từ khối 2 (đánh giá lặp), nên hình cho hai tín hiệu ngược nhau. Nét đứt không có nhãn và chạm vào hộp *bảo đảm* của khối 4. |
| L04-6-01 | Thống nhất nhãn giới hạn với L04-1-04 và bảng | Đã làm | Tốt. Tuy vậy "giải hệ $n^3$" thành "giải hệ đắt", nên con số chi phí biến mất khỏi cả mạch. Lỗi này một phần do đề xuất lần trước. Bù bằng cách ghi chi phí ở bảng (xem dưới). |
| L04-6-01 | Khối 5: mũi tên dọc kèm thẻ giới hạn | Làm nhưng sai vị trí | "ℓ cố định" nằm dưới "tổng quát", "quét mọi ô" nằm dưới "bất đồng bộ". Cả hai lệch một ô so với cột Giới hạn ở L04-6-05. |
| L04-6-02 | Tách theo hai vế của câu hỏi | Đã làm | Tốt: hai đầu dòng "Tính $v_\pi$" và "Tìm $\pi_*$". |
| L04-6-02 | Khép giới hạn Bài 03 | Làm một phần | Đã có "phương trình tối ưu có nghiệm". Chưa có "không giải hệ". |
| L04-6-02 | Bỏ chữ "chính sách trích" | Đã làm | Nay ghi "chính sách chưa chứng nhận". |
| L04-6-03 | Gộp hàng co; thêm hàng dừng hữu hạn | Đã làm | Tốt. |
| L04-6-03 | Sửa thứ tự chứng minh tồn tại $v_*$ | Đã làm, theo cách khác | Đã bỏ dòng "$U=T_*U\Rightarrow U=v_*$". Chuỗi mới đi từ $v_*=\sup$, không giả thiết trước. Lỗi trình tự đã hết. Trang "Ý tưởng chứng minh" riêng có sơ đồ dây chuyền thì chưa làm. |
| L04-6-03 | Nhãn "Cách khác", lời cho $P_{\pi'}^k$ | Đã làm | Tốt. Nhãn viết "Cách khác cho hàng 5;", chưa đúng dạng "Cách khác:". |
| L04-6-03 | Kết quả bất đồng bộ | Chưa làm | |
| L04-6-04, L04-6-05 | "lượng đánh giá cố định"; ghi hai đầu $\ell$; "hữu hạn vòng" | Đã làm | Tốt. Chuỗi giới hạn nay khép kín cả sáu hàng. |
| L04-6-04, L04-6-05 | Toán tử cho mọi hàng | Gần đủ | Còn chữ "tham lam" chưa nói tham lam theo đại lượng nào. |
| L04-6-04 | "giải hệ mỗi vòng"; lợi ích của tại chỗ | Chưa làm | |
| L04-6-04, L04-6-05 | Viền nét đứt, mũi tên nối giới hạn | Chưa làm | |
| L04-6-06 | Rút câu 2, viết lại câu 3, thêm câu 4 | Đã làm | Câu 3 sinh ra chỗ mơ hồ mới: "hàng 1, hàng 2" của bảng nào. |
| L04-6-07 | Tách hai cột số bài | Đã làm | Tốt. |
| L04-6-08 | Bỏ "Bài 05"; thêm nguồn ứng dụng | Đã làm | "Bài tiếp theo" không nêu tên hay số hiệu, hợp luật. CS188 vẫn thiếu năm. "Golabi (1982)" lệch với "Golabi và cộng sự (1982)" ở L04-1-07. |

## Kiểm trình tự NT-RL-14 của cả bài

| Bước | Bài toán 1: đánh giá | Bài toán 2: điều khiển |
|---|---|---|
| Giới hạn Bài 03 | L04-1-02, L04-1-05: $\tfrac23n^3$; có $\max$; chỉ kiểm bảng cho sẵn; chưa rõ có nghiệm ✓ | như cột trái ✓ |
| Bài toán, ví dụ, ứng dụng | L04-1-05, L04-1-06 (xe đua), L04-1-07 (Golabi, Rust, Simão) ✓ | L04-4-01, L04-4-02 ✓. L04-4-03 là notebook, không phải ứng dụng thực tế; L04-1-07 bù được |
| Tính chất | L04-2-01 → L04-2-04 ✓ | L04-4-04, L04-4-05 ✓ |
| Ý tưởng + một cập nhật tính tay | L04-2-05 ✓ | L04-4-06 ✓ |
| "Thuật toán." có hàm con | L04-2-06 ✓ | L04-4-07 ✓ |
| Chạy tay hiện dần | L04-2-07 ✓ | L04-4-08 ✓ |
| Cài đặt | L04-2-08 ✓ | L04-4-09 ✓ |
| Hội tụ, chi phí | L04-2-09, L04-2-10 ✓ | L04-4-10 → L04-4-13 ✓ |
| Cải tiến (vòng rút gọn) | Mạch 3 ✓ | Lặp giá trị ✓, bất đồng bộ ✓. Lặp chính sách tổng quát (L04-5-08): dòng đầu nêu kết quả "$\ell=2$: 7 lượt" thay cho giới hạn của lặp giá trị; không có dòng đổi được tô ⚠ |
| Câu hỏi, bài tập | L04-2-11, L04-2-12, L04-3-06, L04-3-07 ✓ | L04-4-14, L04-4-15, L04-5-11, L04-5-12; bài tổng hợp có "Lời giải:" ở L04-5-13, L04-5-14 ✓ |

Ranh giới với Bài 02–03:
- Khái niệm cũ chỉ được nhắc lại (L04-1-02, L04-4-01) ✓.
- Giả thiết đúng như ghi chú ✓.
- Tồn tại $v_*$ được chứng minh qua chính sách ổn định (L04-4-11c, L04-5-06a). Nay L04-6-03 cũng đi đúng chiều ✓.
- Cả bài có 70 trang, 6 mạch.

**Chỗ lệch trình tự trong mạch 6, tính là điểm trừ của "Mạch dẫn dắt":**
1. **L04-6-01, khối 5.** Thẻ giới hạn đặt lệch một ô: "quét mọi ô" là giới hạn của *tổng quát* nhưng nằm dưới *bất đồng bộ*; "ℓ cố định" là giới hạn của *lặp giá trị* nhưng nằm dưới *tổng quát*. Hình mâu thuẫn với cột Giới hạn ở L04-6-05.
2. **L04-6-01, mũi tên cong.** "Đánh giá chính xác" đi ra từ khối "Đánh giá chính sách lặp", trái với "giải hệ" ở L04-6-02 và "$V=v_\pi$" ở L04-6-04.
3. **L04-6-04 → L04-6-05.** Chuỗi giới hạn bị ngắt giữa hai trang mà không có dấu nối trên hình. Nhẹ.
4. **L04-5-08.** Ngoài mạch 6, không tính điểm: vòng rút gọn của lặp chính sách tổng quát chưa đủ.

## Nhận xét từng trang và đề xuất

**L04-6-00. Trang tiêu đề.** Đúng NT-RL-18. Không góp ý.

**L04-6-01. Sơ đồ neo.** Trang đã mạnh lên rõ: có thẻ vai trò, hai ngoặc "bài toán 1/2", chú giải viền liền là bảo đảm, nét đứt là giới hạn. Đề xuất chỉ sửa hình:
- **Khối 5.** Đặt thẻ nét đứt *trên mũi tên* nối hai thẻ:
  - giữa "lặp giá trị" và "tổng quát": "đánh giá cố định";
  - giữa "tổng quát" và "bất đồng bộ": "quét mọi ô";
  - để "mỗi bước đọc p" ở mũi tên ra như hiện nay.

  Như vậy ba thẻ khớp từng chữ với cột Giới hạn ở L04-6-05.
- **Mũi tên cong.** Cho mũi tên đi ra từ ngoặc "bài toán 1", không từ khối 2, giữ nhãn "đánh giá chính xác". Thêm nhãn "mỗi vòng" (2 âm tiết) cho nét đứt nối "giải hệ đắt" với khối 4, và cho nét đứt chạm vào thân khối 4 thay vì hộp bảo đảm. Đọc ra: lặp chính sách dùng bài toán 1 làm bước con, giải hệ mỗi vòng.
- **Khối 5, hộp bảo đảm.** Đổi "hội tụ về $v_*$" thành "hai đầu: hội tụ về $v_*$", hoặc thêm dấu "*" cho $\ell$ ở giữa. Như vậy hình không hứa quá L04-5-08.
- **Khối 1.** Thêm "MDP hữu hạn" vào giả thiết trên khối 1, để đủ ba giả thiết như L04-6-02.

**L04-6-02. Trả lời câu hỏi trung tâm.** Câu trả lời đã chia đúng hai vế, có giả thiết chung, có điều kiện riêng cho lặp chính sách (giải hệ, giữ khi hòa), và đã khép được "phương trình tối ưu có nghiệm". Còn ba chỗ hụt:
- Vế "Tính $v_\pi$" chưa nói ý chính của bài: *không giải hệ*. Chữ "hội tụ" cũng chỉ là bảo đảm tiệm cận. Bảo đảm dùng được là dừng theo phần dư.
- Bất đồng bộ dùng được cho cả hai vế ($T_\pi$ hay $T_*$) nhưng chỉ đứng ở vế "Tìm $\pi_*$".
- Trang đang ở khoảng 59/60 âm tiết. Đề xuất sửa trong trần:
  - Dòng 1: "Tính $v_\pi$ không giải hệ: đánh giá lặp, tại chỗ hội tụ." Thêm "không giải hệ", bỏ "đều".
  - Dòng bất đồng bộ: "Cả hai, bất đồng bộ: mỗi trạng thái vô hạn lần." Bỏ "hội tụ" vì L04-6-05 đã có. Đặt dòng này dưới cả hai vế.
- Trực quan: tô nền cho hai vế bằng đúng màu của hai ngoặc "bài toán 1" và "bài toán 2" trên sơ đồ neo. Mắt sinh viên nối được câu trả lời với sơ đồ mà không thêm chữ.

**L04-6-03. Kết quả chính.** Lỗi trình tự lần trước đã sửa đúng: $v_*$ xuất hiện như $\sup$, không giả thiết trước. Còn:
- Thiếu hai kết quả mà bảng phương pháp dựa vào:
  - "$v_*$ là điểm bất động duy nhất của $T_*$; phần dư của $T_*$ chặn sai số", là căn cứ cho bảo đảm của lặp giá trị ở L04-6-05;
  - "bất đồng bộ: mỗi trạng thái vô hạn lần thì hội tụ".
- Hàng 4 có $I$ và $\prod_s|\mathcal A(s)|$ chưa có lời.
- Không hàng nào có dòng lý do, chỉ hàng 5 có chứng minh.

Đề xuất, deck lên 71/72 trang:
- **Trang A "Tổng kết: kết quả chính".** Bảy hàng: năm hàng hiện có, thêm "Điểm bất động duy nhất | sau hàng 5, $\gamma<1$ | $T_*U=U\Rightarrow U=v_*$" và "Bất đồng bộ hội tụ | mỗi trạng thái vô hạn lần | $V_t\to$ điểm bất động của $T$". Ở hàng 4 viết "$I$ vòng $\le\prod_s|\mathcal A(s)|$ chính sách". Nếu còn trong trần 60, thêm cột "Vì sao" mỗi ô 3–4 âm tiết: "trung bình, nhân $\gamma$" · "chèn $T_\pi V$" · "cộng dồn dọc đường" · "tăng chặt, không lặp" · "trang sau" · "co: một điểm" · "đoạn phủ đủ, nhân $\gamma$".
- **Trang B "Ý tưởng chứng minh: tồn tại $v_*$"** (trần 40). Sơ đồ dây chuyền năm nút, mỗi mũi tên mang một lý do ngắn:
  1. "lặp chính sách dừng: có $\pi$ ổn định", mũi tên ghi "hàng 4";
  2. "$v_\pi=T_*v_\pi$", mũi tên ghi "$T_*$ lấy cực đại";
  3. "$T_{\pi'}v_\pi\le v_\pi$ mọi $\pi'$", mũi tên ghi "cộng dồn số $\le0$, $P_{\pi'}^k\ge0$";
  4. "$v_{\pi'}\le v_\pi$ mọi $\pi'$, nên $v_\pi=v_*$", mũi tên ghi "co: điểm bất động duy nhất";
  5. "lặp giá trị hội tụ về $v_*$".

  Ghi nhãn "Cách khác: không qua định lý của Bài 03." Trang này gom đúng thành quả của cả bài: tồn tại $v_*$ được chứng minh, rồi mới dùng.

**L04-6-04, L04-6-05. Bảng phương pháp.** Đủ sáu hàng và năm cột. Mỗi giới hạn mở đúng cải tiến kế tiếp, nên đây là phần tiến bộ nhất. Đề xuất:
- **Chi phí.** Mục tiêu 6 ở L04-1-03 là "so sánh chi phí", nhưng cả mạch không còn ký hiệu chi phí nào. Đề xuất:
  - Ô quy tắc của đánh giá lặp: "$V\leftarrow T_\pi V$, $O(n^2m)$ mỗi lượt".
  - Ô giới hạn của lặp chính sách: "giải hệ $\tfrac23n^3$ mỗi vòng", thay "đánh giá tới hội tụ". Như vậy khớp với nét đứt "giải hệ đắt → khối 4" ở L04-6-01.

  Đây là ký hiệu, không phải số của ví dụ, nên không trái TB32.
- "rồi tham lam" thành "rồi tham lam theo $Q_V$". Ở tổng quát cũng vậy.
- Bất đồng bộ, cột Dữ liệu: "lịch chọn $\sigma_t$".
- Tại chỗ: ô quy tắc "$G_\pi$: một bảng, đọc ngay giá trị mới", để thấy cái được so với "đọc bảng cũ".
- Trực quan, không tốn âm tiết:
  - Kẻ viền nét đứt cho các ô Giới hạn, đúng chú giải của L04-6-01.
  - Vẽ một mũi tên mảnh từ mỗi ô Giới hạn xuống tên phương pháp hàng dưới.
  - Ở mép dưới L04-6-04 và mép trên L04-6-05, đặt một mũi tên ra/vào trang, để chuỗi không bị ngắt.

**L04-6-06. Câu hỏi tự kiểm tra.**
- Câu 1: phân biệt hai nhãn dừng. Tốt.
- Câu 2: vận dụng với số mới. Tốt.
- Câu 3: "hàng 1 và hàng 2" đứng ngay sau L04-6-05, nơi hàng 1 và hàng 2 là "Lặp giá trị" và "Tổng quát". Sinh viên dễ đọc nhầm bảng. Nên gọi đúng tên: "$\gamma=1$: tính co và chặn phần dư hỏng ở đâu?"
- Câu 4 là câu hay, vì có lời giải ghép được từ đã học: lặp giá trị, rồi một lần giải hệ và một bước cải thiện để kiểm "ổn định". Nên thêm "mỗi vòng tốn gì" như đề xuất trước, để câu hỏi buộc nối với chi phí.
- Chưa câu nào kiểm giả thiết "biết $p$", dù đó là giới hạn chung kết thúc bài (L04-6-08). Trang đã đủ 4 mục, nên có thể nối vào câu 3: "… Thiếu $p$: cột nào của bảng không làm được?"

**L04-6-07. Bài tập về nhà.** Đã tách cột, rõ ràng. Có thể thêm hàng "Bài tập tổng hợp" trỏ tới L04-5-13 để sinh viên biết bài nào gom cả hai bài toán.

**L04-6-08. Tài liệu tham khảo.** Hợp luật. Câu "Giới hạn chung: mọi phương pháp trên cần $p$" là một kết luận nội dung nhưng nằm ở trang tài liệu. Giữ được vì sơ đồ neo đã có "mỗi bước đọc p", nhưng nên viết rõ hơn: "cần $p$; chỉ có các lượt quan sát thì chưa chạy được." Bổ sung năm cho CS188 và "và cộng sự" cho Golabi, Simão.

## Điểm trừ theo tiêu chí

| Mã trang | Tiêu chí | Vấn đề | Cách sửa |
|---|---|---|---|
| L04-6-01 | Mạch dẫn dắt | Thẻ giới hạn trong khối 5 lệch một ô, mâu thuẫn với L04-6-05 | Đặt thẻ trên mũi tên giữa hai thẻ phương pháp |
| L04-6-01 | Mạch dẫn dắt | Mũi tên "đánh giá chính xác" đi ra từ khối đánh giá lặp | Cho đi ra từ ngoặc "bài toán 1"; ghi "mỗi vòng" cho nét đứt |
| L04-6-02 | Trả lời câu hỏi trung tâm | Vế "Tính $v_\pi$" không nói "không giải hệ"; bất đồng bộ chỉ đặt ở một vế | Sửa hai dòng trong trần 60 |
| L04-6-03 | Cân bằng trực giác–chứng minh | Thiếu hàng $v_*$ duy nhất và bất đồng bộ; không có dòng lý do; chứng minh tồn tại chưa có sơ đồ | Trang A bảy hàng có cột "Vì sao"; trang B dây chuyền |
| L04-6-03, L04-6-05 | Liên kết ví dụ–toán | $I$, $\prod_s|\mathcal A(s)|$, $\sigma_t$, $\lVert\cdot\rVert_\infty$, $T_*$ bằng lời chưa có trên trang | Thêm lời ngắn trong ô |
| L04-6-04 | Bảng phương pháp và giới hạn | Không có chi phí; "tham lam" chưa có đại lượng; lợi ích của tại chỗ không thấy | $O(n^2m)$ và $\tfrac23n^3$ trong ô; "theo $Q_V$"; "đọc ngay giá trị mới" |
| L04-6-06 | Câu hỏi tự kiểm tra | "hàng 1, hàng 2" mơ hồ; không câu nào kiểm "biết $p$" | Gọi tên kết quả; nối câu về $p$ vào câu 3 |

## Câu hỏi cho tác giả

- Thang của tiêu chí "Cân bằng trực giác–chứng minh" ở mốc 9 đòi "trực giác trên ví dụ". TB32 cấm dùng số của ví dụ ở Tổng kết, nên mốc này chỉ đạt được bằng trực giác định tính (cột "Vì sao", sơ đồ dây chuyền). Báo cáo không trừ điểm vì thiếu số của ví dụ. Xin xác nhận cách hiểu này.
- Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Đề xuất tách L04-6-03 làm hai trang đưa deck lên 71/72, vẫn trong trần.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: mục đích và lý do đọc được từ L04-6-01 và L04-6-02, nhưng kể lại còn cần kiến thức ngoài trang ($T_\pi$, $T_*$ bằng lời, $\sigma_t$, tham lam theo gì, chi phí so với $n^3$). |
| Trả lời câu hỏi trung tâm | 8,5 | Giữa mốc 8 và 9: chia đúng hai vế, có giả thiết, đã khép "phương trình tối ưu có nghiệm"; còn thiếu "không giải hệ" và bất đồng bộ chỉ đặt ở một vế (L04-6-02). |
| Mạch dẫn dắt | 8 | Mốc 8: lỗi thứ tự chứng minh và chuyện nêu số bài đã hết; còn thẻ giới hạn khối 5 lệch một ô và mũi tên "đánh giá chính xác" đi ra từ khối sai (L04-6-01). |
| Bảng phương pháp và giới hạn | 8,5 | Giữa mốc 8 và 9: đủ sáu hàng, mỗi giới hạn mở cải tiến kế tiếp; còn phải đoán "tham lam theo gì", $\sigma_t$, và không có chi phí (L04-6-04, L04-6-05). |
| Liên kết ví dụ–toán | 8 | Mốc 8: $P_{\pi'}^k$ đã có nghĩa; còn $I$, $\prod_s|\mathcal A(s)|$, $\sigma_t$, $\lVert\cdot\rVert_\infty$ chưa có lời trên trang (L04-6-03, L04-6-05). |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: hàng 5 có chứng minh đúng chiều; các hàng khác không có lý do, và $v_*$ duy nhất cùng bất đồng bộ vắng khỏi bảng kết quả (L04-6-03). |
| Câu hỏi tự kiểm tra | 8,5 | Giữa mốc 8 và 9: có câu phân biệt, câu vận dụng và câu chọn phương pháp; câu 3 mơ hồ "hàng 1, hàng 2", và chưa câu nào kiểm giả thiết biết $p$ (L04-6-06). |
