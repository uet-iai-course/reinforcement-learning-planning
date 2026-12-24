# Nhận xét của Claude CLI (thay Codex): mạch 3 "Dạng ma trận và nghiệm duy nhất", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-03-qua-trinh-quyet-dinh-markov.html` tại `2467396` cộng thay đổi chưa commit; 10 trang (L03-3-00, L03-3-01, L03-3-02, L03-3-03, L03-3-04, L03-3-05, L03-3-06, L03-3-09, L03-3-07, L03-3-08).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach3-2026-12-24-vong3.md`.
- Điểm: Ý đồ của mạch 9,0; Hiểu trực quan thuật toán 9,0; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,07).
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
Ảnh đính kèm là 10 trang của phần này, đúng thứ tự trình chiếu (L03-3-00, L03-3-01, L03-3-02, L03-3-03, L03-3-04, L03-3-05, L03-3-06, L03-3-09, L03-3-07, L03-3-08), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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
# Nhận xét mạch 3 "Dạng ma trận và nghiệm duy nhất" (Bài 03), vòng sau chỉnh sửa

Tôi đã đọc đủ 10 ảnh trong `trang/`, cùng `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`. Ở những chỗ ảnh khác mô tả hình trong `mach.md` (L03-3-05, L03-3-06, L03-3-07), tôi đọc theo ảnh.

---

## Kể lại như sinh viên

*(Chỉ dựa vào ảnh và chữ trên L03-3-00 … L03-3-08, cộng những gì mạch 1–2 đã dạy.)*

### 1. Ý đồ của phần này

Mạch 2 cho mỗi trạng thái một phương trình Bellman, nên π₁ cho hai phương trình hai ẩn v(M), v(N) (3-01). Chọn đều cho một hệ cùng dạng. Nhưng thưởng kỳ vọng của chọn đều đổi theo bước, nên cách cộng chuỗi hình học của Bài 02 không dùng được, và ô "?" của bảng L03-1-05 vẫn trống. Một hệ tuyến tính có thể vô nghiệm hay vô số nghiệm. Khi đó giải hệ không cho v_π. Vì vậy mạch này cần hai thứ: một cách viết hệ cho mọi chính sách (P_π, r_π, dạng ma trận), và một điều kiện để hệ có đúng một nghiệm.

Mạch đi theo thứ tự sau:
- hệ hai ẩn (3-01);
- đọc ma trận từ đồ thị (3-02), định nghĩa (3-03), dạng ma trận (3-04);
- định lý nghiệm duy nhất và chuỗi Neumann (3-05);
- hai trang ý tưởng chứng minh: khả nghịch (3-06), rồi đẳng thức chuỗi (3-09);
- phản ví dụ γ = 1 (3-07);
- câu hỏi về dấu và kết luận "γ < 1 nên ô "?" có đúng một giá trị" (3-08).

Phần ý đồ kể lại được trọn vẹn từ 3-01 và 3-08.

### 2. Các phương pháp xuất hiện

Mạch này là mạch tính chất. Thuật toán chính ĐÁNH-GIÁ-GIẢI-HỆ nằm ở mạch 4. Ở đây có sáu thao tác hay lập luận cần kể lại được.

**(a) Lập P_π, r_π từ đồ thị (3-02, 3-03)**
- **Ý tưởng:** mỗi cạnh của đồ thị là một ô của ma trận.
- **Các bước:**
  - Xếp các trạng thái không kết thúc theo thứ tự cố định (M; N). Quá nhiệt không có hàng, không có cột.
  - Ở mỗi trạng thái, nhân xác suất chính sách chọn hành động với xác suất sang trạng thái kế, rồi cộng vào ô (hàng là trạng thái hiện tại, cột là trạng thái kế).
  - Thưởng một bước lấy trung bình theo cùng trọng số, ghi vào cột r.
  - Kiểm lại: tổng hàng bằng 1 trừ xác suất kết thúc.
- **Vì sao giải được vấn đề:** cả hệ, kể cả của chính sách ngẫu nhiên, gói trong một ma trận và một vector. Ví dụ chọn đều ở Mát cho hàng (¾; ¼) và thưởng 1,5.
- **Khác Bài 02:** không đi theo quỹ đạo, chỉ nhìn một bước.
- **Chỗ vướng:** dòng "Trực quan. π tất định: hàng i là phân phối kế" (3-03) mâu thuẫn với dòng ngay trước đó ở 3-02: "Luôn nhanh có hàng Nóng (0; 0)". Luôn nhanh là chính sách tất định, nhưng (0; 0) không phải một phân phối.

**(b) Xếp các phương trình thành dạng ma trận (3-04)**
- Mỗi hàng là phương trình Bellman tại một trạng thái.
- Gom các số hạng theo trạng thái kế thì hệ số của v(sⱼ) là (P_π)ᵢⱼ.
- Dòng thay số: (3,5; 2,5) = (2; 1) + ½·(3; 3).
- Kể lại được. Lý do Quá nhiệt không có cột (vì v(Q) = 0) phải tự nhớ từ L03-1-06.

**(c) Viết giá trị thành chuỗi Neumann (3-05)**
- **Ý tưởng:** giá trị là tổng thưởng kỳ vọng ở từng bước, mỗi số hạng nhân γᵏ.
- **Các bước theo hình:**
  - Bắt đầu ở Mát, phân phối (1; 0).
  - Mỗi mũi tên "×P_π₁" đưa phân phối sang bước kế, ví dụ (1; 0)×P = (½; ½).
  - Lấy trung bình r theo phân phối đó, được Pᵏr: 2; 1,5; 1,5; …
  - Nhân 1; ½; ¼; ⅛, rồi chồng các khối thành cột cao 3,5 = v_π₁(M).
  - Hàng chọn đều có cùng phép tính, nhưng thưởng đổi theo bước nên tổng còn "?".
- **Vì sao giải được vấn đề:** chuỗi vẫn đúng khi thưởng kỳ vọng đổi theo bước. Chuỗi hình học của Bài 02 chỉ là trường hợp thưởng không đổi.
- **Kết luận:** vòng trước còn thiếu mũi tên ×P, nay đã có, nên kể lại được đầy đủ. Hai hàng chọn đều cùng nhãn "×γᵏ" nhưng chứa tích, không chứa thừa số như khối π₁. Phải tự suy ra (xem điểm trừ 4).

**(d) Chứng minh khả nghịch bằng chuẩn cực đại (3-06)**
- Mỗi thành phần của Px là tổng có trọng số ≥ 0 và tổng hàng ≤ 1, nên không vượt thành phần lớn nhất. Hình minh họa: |x| cao 1, |Px| cao 0,2, |γPx| cao 0,1.
- Nếu x = γPx thì max ≤ γ·max. Với γ < 1 điều đó buộc x = 0. Mũi tên "x = γPx?" trên hình cho thấy chỗ này.
- Hệ thuần nhất chỉ có nghiệm 0, nên ma trận khả nghịch. v_π là một nghiệm, nên là nghiệm duy nhất.
- Lời giải của câu hỏi nay có lý do: với γ = 1 chỉ còn ‖x‖ ≤ ‖x‖.
- Kể lại được.

**(e) Chứng minh đẳng thức chuỗi Neumann (3-09, trang mới)**
- **Ý tưởng:** nhân (I − γP) với K số hạng đầu thì các số hạng giữa triệt tiêu, chỉ còn I − (γP)ᴷ. Lặp bất đẳng thức (1) thì (γP)ᴷ làm vector co ít nhất γᴷ lần, nên về 0. Cho K → ∞ được nghịch đảo bằng chuỗi.
- **Kết luận:** kể lại được.
- **Chỗ phải tự nối:**
  - Để giới hạn của tổng riêng bằng nghịch đảo, cần đến tính khả nghịch ở 3-06. Trang không nhắc tới.
  - Dòng "Ví dụ." chỉ lặp lại các số của 3-05, không cho thấy (a) hay (b) trên số.

**(f) Phản ví dụ γ = 1 (3-07)**
- **Luôn chậm:** tổng hàng bằng 1, nên 𝟏 = P𝟏 với 𝟏 = (1; 1). Đây là một vector khác 0 có x = Px, nên dòng (2) hỏng. Hàng Mát cho v(M) = 1 + v(M), vô nghiệm. Hình ghi "+1 mãi: vô hạn → vô nghiệm".
- **Luôn nhanh:** mọi lượt đều tới Q, ma trận tam giác, có đúng một nghiệm (−6; −10).
- Kể lại được.
- **Không rút ra được từ trang chiếu (L03-3-01, L03-3-07):** khi nào hệ vô số nghiệm. 3-01 nêu khả năng này nhưng không trang nào minh họa.

**(g) Vận dụng (3-08):** mọi số hạng γᵏPᵏr đều ≥ 0 khi r ≥ 0, nên v_π ≥ 0. Kể lại được từ phương án b.

### 3. Các công thức chính

| Công thức (trang) | Kể lại bằng lời | Chỗ trang chưa đủ |
|---|---|---|
| (P_π)ᵢⱼ = Σ_a π(a\|sᵢ)p(sⱼ\|sᵢ,a) (3-03) | Xác suất chính sách chọn a, nhân xác suất sang sⱼ không kết thúc, cộng theo a. Chọn đều ở Mát: ½(1; 0) + ½(½; ½) = (¾; ¼). | Dòng Trực quan sai khi có cạnh sang trạng thái kết thúc (mâu thuẫn với 3-02) |
| (r_π)ᵢ = Σ_a π(a\|sᵢ)r(sᵢ,a) (3-03) | Thưởng một bước, trung bình theo chính sách: ½·1 + ½·2 = 1,5. | Đủ |
| v_π = r_π + γP_πv_π ⇔ (I − γP_π)v_π = r_π (3-04) | (1) thưởng một bước. (2) γ nhân trung bình giá trị trạng thái kế, ở ví dụ là ½·(3; 3). | Nhãn "(2) bước sau" mơ hồ, khác cách gọi "(4) giá trị kế, chiết khấu" ở L03-2-07 |
| v_π = (I − γP)⁻¹r = ΣγᵏPᵏr (3-05) | Mỗi bước nhân phân phối với P. Pᵏr là thưởng kỳ vọng ở bước k, γᵏ là chiết khấu, cộng lại được giá trị: 2 + 0,75 + 0,375 + … = 3,5. | Đủ |
| ‖Px‖∞ ≤ ‖x‖∞; x = γPx ⇒ x = 0 (3-06) | Trung bình có trọng số ≥ 0, tổng hàng ≤ 1, không vượt max. Một vector bằng chính nó sau khi co thì bằng 0. | Đủ |
| (a) tổng lồng, (b) ‖(γP)ᴷx‖ ≤ γᴷ‖x‖ (3-09) | Tích của (I − γP) với tổng riêng chỉ còn I trừ một số hạng, số hạng này co về 0. | Chưa có dòng thay số cho (a) hay (b) |
| (I − P_ch)𝟏 = 𝟎, 𝟏 = (1; 1) (3-07) | Có vector khác 0 bị đưa về 0, nên ma trận suy biến. | Hệ quả "vô số nghiệm" chưa có |
| (½ −½; 0 1)v = (2; −10) (3-07) | Hệ tam giác, thế ngược được (−6; −10). | Đủ |

---

## Đối chiếu với nhận xét lần trước

| # | Đề xuất lần trước | Đã làm? | Mức độ |
|---|---|---|---|
| 1 | Dòng chứng minh cho "nghịch đảo = chuỗi Neumann" | **Có**, theo phương án tách trang: L03-3-09 | Tốt: (a) tổng lồng, (b) lặp (1), kết luận cho K → ∞. Còn ba chỗ: dòng Ví dụ chỉ lặp số của 3-05; Kết luận không nhắc tính khả nghịch; trang chèn vào làm đứt nối 3-06 → 3-07 (điểm trừ 2). |
| 2 | 3-07 vượt trần âm tiết | **Có** | Lưu ý rút còn "luôn nhanh: ma trận tam giác: một nghiệm". Nhãn hình "+1 mãi: vô hạn →" ≤ 5 âm tiết. Trang còn khoảng 23/30. |
| 3 | 3-05: mũi tên ×P_π₁ | **Có, tốt** | Có thêm "(1; 0) × P = (½; ½)" dưới mũi tên đầu. Sinh viên tự kể được "Pᵏ là k bước". |
| 4 | 3-07: gọi tên 𝟏; khép nhánh "vô số nghiệm" | Một phần | Đã có 𝟏 = (1; 1). Nhánh "vô số nghiệm" vẫn chưa khép. |
| 5 | 3-06: lý do cho lời giải; đổi danh sách sang gạch đầu dòng | Một phần | Đã có lý do "còn ‖x‖∞ ≤ ‖x‖∞". Danh sách vẫn đánh số 1.–3., dễ lẫn với dòng (2). |
| — | 3-04: "v(Q) = 0: không cột" | Chưa | |
| — | 3-03: sửa dòng Trực quan | Chưa | Nay nâng thành điểm trừ, vì mâu thuẫn trực tiếp với 3-02 |
| — | 3-08: "B." → "b." | Chưa | |
| — | 3-01: nhắc "n trạng thái" | Chưa | Trang đã ở khoảng 40 âm tiết, không bắt buộc |

**Tóm lại:** ba sửa đổi lớn đều làm tốt: chứng minh chuỗi Neumann, mũi tên ×P, đưa 3-07 về trần. Hai chỗ hở thật sự của vòng trước đã khép. Phần còn lại là ba việc nhỏ chưa làm (3-03, 3-04, 3-08) và một tác dụng phụ về thứ tự trang do chèn 3-09.

---

## Kiểm trình tự NT-RL-14 (cả bài, bài khái niệm, vòng rút gọn)

| Bước | Trang | Tình trạng |
|---|---|---|
| 1. Bài toán, giới hạn Bài 02 để lại | L03-1-05 (ô "?" của chọn đều), L03-1-09 (chuỗi cần thưởng kỳ vọng không đổi) | Đạt |
| 2. Ví dụ chung xe đua | L03-1-06 | Đạt |
| 3. Ứng dụng có nguồn | L03-1-08 (Szepesvári 2010; Bertsekas 2020) | Đạt |
| 4. Tính chất | Mạch 2; **mạch 3** (tuyến tính, tổng hàng ≤ 1, duy nhất khi γ < 1, chuỗi Neumann không âm) | Đạt |
| 5. Ý tưởng, một bước tính tay | L03-4-01 | Đạt |
| 6. Listing chia hàm con | L03-4-02, L03-4-03 | Đạt |
| 7. Chạy tay hiện dần | L03-4-04 … L03-4-06 | Đạt |
| 8. Trang cài đặt | L03-4-07 | Đạt |
| 9. Hội tụ | L03-4-08 | Đạt |
| 10. Cải tiến, bài tập | Mạch 5–6; bài tổng hợp có lời giải ở L03-6-12/13, cuối mạch nội dung cuối | Đạt |

**Xét riêng mạch 3:**
- **Trình tự:** vấn đề (3-01) → trực giác và ví dụ có số (3-02) → phát biểu (3-03, 3-04, 3-05; riêng 3-05 có hình số trước định lý) → chứng minh (3-06, 3-09) → vận dụng (3-07) → kiểm tra (3-08). Đúng khung.
- **Hai chỗ lệch nhẹ:**
  - Trang chứng minh 3-09 chen giữa câu hỏi "γ = 1, dòng nào hỏng?" (3-06) và trang trả lời bằng ví dụ (3-07). Xem điểm trừ 2.
  - Ở 3-04, dòng Trực quan đứng sau Mệnh đề. Không trừ riêng, vì 3-01 đã đóng vai trực giác.
- **Câu hỏi:** có ở 3-06 và 3-08.
- **Ranh giới với Bài 02:** không định nghĩa lại MDP, lợi tức, v_π, q_π. Mệnh đề và định lý đều ghi "Giả thiết chung". γ = 1 chỉ xuất hiện như phản ví dụ, có ghi rõ. Đạt.
- **Trần trang:** deck khoảng 70 trang, dưới trần 72. Các đề xuất dưới đây không thêm trang.

---

## Điểm mạnh

- **L03-3-05:**
  - Chuỗi phân phối có mũi tên ×P_π₁ và dòng (1; 0)×P = (½; ½).
  - Các hàng Pᵏr, ×γᵏ, tích, cùng cột chồng 3,5, kể trọn câu "giá trị = tổng thưởng kỳ vọng có chiết khấu".
  - Hàng chọn đều với "?" nối thẳng về ô trống của L03-1-05.
- **L03-3-09** dùng lại đúng dòng (1) của 3-06, không thêm công cụ mới. Khoảng 25 âm tiết, gọn.
- **L03-3-07:**
  - Hai đồ thị cạnh nhau, nhãn "không tới Q" và "mọi lượt tới Q" cho thấy chỗ khác nhau giữa luôn chậm và luôn nhanh.
  - "+1 mãi: vô hạn → vô nghiệm" cho trực giác vì sao vô nghiệm.
  - 𝟏 = P𝟏 nối đúng với câu hỏi ở 3-06.
- **L03-3-06:** hình ba nhóm thanh, nhãn "trọng số ≥ 0, tổng hàng ≤ 1" và mũi tên "x = γPx?" kể được lập luận mà không cần đọc công thức.
- **Số liệu kiểm lại đều đúng:**
  - (¾; ¼), 1,5, (3; 3), (3,5; 2,5);
  - 0 và −3/16 → −3/64;
  - I − P_ch = (0 0; −½ ½);
  - (−6; −10).

---

## Điểm trừ

| # | Trang | Tiêu chí | Vấn đề | Cách sửa (trong luật) |
|---|---|---|---|---|
| 1 | L03-3-03 | Liên kết ví dụ–toán | Dòng "Trực quan. π tất định: hàng i là phân phối kế" sai khi có cạnh sang trạng thái kết thúc. Nó mâu thuẫn với dòng cuối của 3-02 ngay trước đó: luôn nhanh (tất định) có hàng Nóng (0; 0). Dòng này còn hẹp hơn ví dụ ngay dưới (chọn đều là chính sách ngẫu nhiên). | "Trực quan. Hàng $i$: xác suất sang từng trạng thái kế sau một bước." Bỏ "tất định" và bớt một ký hiệu π (trang đang ở trần 4 ký hiệu nội dòng). Khoảng 11 âm tiết, trang còn khoảng 36/40. Phần "thiếu ở hàng = xác suất kết thúc" đã có ở 3-02. |
| 2 | L03-3-06 → L03-3-09 → L03-3-07 | Mạch dẫn dắt | Câu hỏi "Với γ = 1, dòng nào hỏng?" ở 3-06 được trả lời bằng ví dụ ở 3-07, nhưng 3-09 nay chen giữa. Câu "dòng (2) hỏng" ở 3-07 trỏ về trang cách hai trang, trong khi trang vừa đọc (3-09) có dòng (a), (b). Chỗ chuyển 3-09 → 3-07 thiếu lý do. | Đổi thứ tự thành 3-06 → 3-07 → 3-09 → 3-08, không đổi chữ. Mỗi nửa định lý đi liền chứng minh rồi vận dụng: khả nghịch → phản ví dụ γ = 1; chuỗi Neumann → câu hỏi dấu (3-08 dùng đúng "chuỗi Neumann không âm"). |
| 3 | L03-3-09 | Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh | Dòng "Ví dụ." lặp lại số của 3-05 (2; 0,75; 0,375; …; 3,5), không cho thấy (a) hay (b) trên ví dụ. "Kết luận: cho K → ∞" ngầm dùng tính khả nghịch ở 3-06 mà không nói ra. | Thay bằng: "Ví dụ. $\pi_1$ từ Mát, $K=3$: tổng ba số hạng $3{,}125$; phần còn $(\gamma P_\pi)^3v_\pi=0{,}375\le\tfrac18\cdot3{,}5$, đúng (b)." Kiểm: P_π₁³ = P_π₁, P v = (3; 3), ⅛·3 = 0,375 ≤ 0,4375. Sửa Kết luận: "Kết luận: $I-\gamma P_\pi$ khả nghịch; cho $K\to\infty$ trong (a):". Trang còn khoảng 35/50. |
| 4 | L03-3-05 | Trực quan hóa | Ở khối π₁, hàng "×γᵏ" chứa thừa số (1; ½; ¼; ⅛), hàng "=" chứa tích. Ở khối chọn đều, hàng cũng ghi "×γᵏ" nhưng chứa tích (1,5; 0; −3/64). Cùng nhãn, hai nghĩa: sinh viên phải đoán. | Đổi nhãn hàng thứ hai của chọn đều thành "=" như khối π₁, hoặc chèn hàng thừa số 1; ½; ¼. Nhãn ≤ 5 âm tiết, không tính. Trang đang ở 30/30 nên không thêm chữ ngoài hình. |
| 5 | L03-3-01, L03-3-07 | Liên kết ví dụ–toán | 3-01 nêu "vô nghiệm hay vô số nghiệm", nhưng chỉ nhánh vô nghiệm có minh họa. Có (I − P)𝟏 = 𝟎 trên trang mà không rút ra hệ quả "cộng c𝟏". | Thêm dưới dòng "vô nghiệm" ở 3-07: "Thưởng 0: thêm $c\mathbf 1$ vẫn là nghiệm." (7 âm tiết, trang lên khoảng 30/30). Đây là một dòng kết quả trên ví dụ chung đổi tham số, như L03-6-10. |
| 6 | L03-3-06 | Mạch dẫn dắt (nhẹ) | Danh sách đánh số 1.–3. trùng nhãn với dòng (1), (2) của khối công thức. "Lời giải: dòng (2)" dễ bị đọc thành mục "2. Chỉ nghiệm 0: khả nghịch". | Đổi danh sách sang gạch đầu dòng. Không đổi âm tiết. |

**Lưu ý nhỏ (không trừ điểm):**
- **L03-3-04:**
  - "(2) bước sau" → "(2) giá trị kế, chiết khấu", cùng cách gọi với (4) ở L03-2-07 (+3 âm tiết).
  - "Quá nhiệt: không cột" → "$v(\mathrm Q)=0$: không cột" (−1 âm tiết).
  - Sau hai sửa đổi, trang khoảng 39/40.
- **L03-3-04:** tô hàng M của dòng thay số cùng màu với phương trình v(M) ở 3-01. Khi đó "mỗi hàng: Bellman tại một trạng thái" được nhìn thấy, không chỉ đọc.
- **L03-3-08:** phương án ghi a./b./c. mà lời giải ghi "B.". Nên thống nhất thành "b.". Trang đang khoảng 40 âm tiết nên không thêm chữ.
- **L03-3-09:** "tổng lồng" là thuật ngữ ít gặp. Theo luật tên tiếng Anh ở lần đầu, nên ghi "tổng lồng (telescoping)".
- **Mô tả hình trong `mach.md`, tức văn bản thay thế của hình, đã cũ:**
  - L03-3-05 vẫn ghi "nhãn thưởng trôi", không có mũi tên ×P.
  - L03-3-06 thiếu "tổng hàng ≤ 1" và mũi tên "x = γPx?".
  - L03-3-07 thiếu nhãn "+1 mãi: vô hạn".
  - Nên cập nhật cho người dùng trình đọc màn hình.

---

## Đề xuất trình bày (theo thứ tự ưu tiên; không thêm trang)

**A. Đổi thứ tự 3-06 → 3-07 → 3-09 → 3-08 (điểm trừ 2)**
- Câu hỏi γ = 1 có lời đáp bằng ví dụ ngay trang sau.
- Trang chứng minh chuỗi đứng ngay trước câu hỏi dùng chuỗi.
- Nếu muốn, ở 3-09 có thể thêm nhãn ngắn "γ = 1: (b) hỏng". Nhãn này nối "+1 mãi: vô hạn" ở 3-07 với số hạng không co về 0.

**B. L03-3-09: thay ví dụ lặp bằng ví dụ minh họa (a), (b) (điểm trừ 3)**
- Sinh viên thấy được: cộng ba số hạng được 3,125; phần còn đúng bằng (γP)³v = 0,375 và nằm dưới γ³·‖v‖ = 0,4375.
- Như vậy "co về 0" có số cụ thể, không chỉ là một mũi tên →.

**C. L03-3-03: sửa dòng Trực quan (điểm trừ 1)**
- Sửa xong, 3-02 và 3-03 hết mâu thuẫn.

**D. L03-3-05: thống nhất nhãn hàng (điểm trừ 4)**
- Khi nhãn thống nhất, sinh viên đọc hình chỉ theo một quy ước: "×γᵏ" là thừa số, "=" là tích.

**E. L03-3-07: khép nhánh "vô số nghiệm" (điểm trừ 5); L03-3-06: gạch đầu dòng (điểm trừ 6).**

**F. Các lưu ý nhỏ ở 3-04, 3-08, 3-09.**

---

## Câu hỏi cho tác giả

- Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định.
- **L03-3-03 (câu hỏi từ hai vòng trước, chưa có trả lời):** trang định nghĩa cùng lúc P_π và r_π. Cặp này có được tính là một phần tử mới ("hệ của π") không? Không trừ điểm vì chỗ này.
- **Thứ tự 3-07/3-09:** id `L03-3-09` đứng giữa 3-06 và 3-07 cho thấy trang được chèn có chủ ý. Nếu tác giả muốn giữ "hai trang chứng minh liền nhau", phương án thay cho đề xuất A là chuyển hộp "Câu hỏi: Với γ = 1, …" từ 3-06 sang cuối 3-09. Hỏi khi đó là "(2) hay (b) hỏng?", lời giải "cả hai: còn ‖x‖ ≤ ‖x‖; γᴷ = 1".

---

## Bảng điểm

So với vòng trước: Hiểu trực quan thuật toán (8,5 → 9) và Cân bằng trực giác–chứng minh (8,5 → 9) tăng. Mạch dẫn dắt giảm 0,5 (9 → 8,5), vì trang chèn 3-09 làm đứt chỗ nối 3-06 → 3-07. Trực quan hóa và Liên kết ví dụ–toán giữ 8,5, nhưng vì lý do khác vòng trước.

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 9 | Mốc 9: vấn đề (hệ cho mọi chính sách, cần đúng một nghiệm) và lý do (chuỗi hình học hỏng, hệ có thể suy biến) kể lại được từ 3-01 và kết luận ở 3-08; nhánh "vô số nghiệm" chưa khép chỉ là tinh chỉnh. |
| Hiểu trực quan thuật toán | 9 | Mốc 9: lập P, r, dạng ma trận, chuỗi Neumann (nay có mũi tên ×P), phép co, tổng lồng và phản ví dụ đều kể được bằng lời từ hình và chữ trên trang. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: mỗi trang đẩy câu hỏi thêm một bước, nhưng 3-09 chen giữa câu hỏi γ = 1 (3-06) và ví dụ trả lời (3-07), làm chỗ chuyển 3-09 → 3-07 thiếu lý do. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: mọi quá trình chính đã có hình đọc được một mình; còn nhãn "×γᵏ" hai nghĩa ở 3-05, và chỗ tương ứng hàng–phương trình ở 3-04 chỉ có chữ. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: công thức chính có dòng thay số, nhưng dòng Trực quan ở 3-03 mâu thuẫn với hàng (0; 0) ở 3-02, (a)/(b) ở 3-09 chưa có dòng thay số, và hệ quả "vô số nghiệm" của 𝟏 không rút ra được. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: dạng ma trận, nghiệm duy nhất và chuỗi Neumann đều có trực giác trên xe đua và ý tưởng chứng minh (3-04, 3-05/3-06, 3-09), cộng phản ví dụ γ = 1; còn lại chỉ là tinh chỉnh. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi bước của LẬP-HỆ, GIẢI-TUYẾN-TÍNH, KIỂM-PHẦN-DƯ gắn với một tính chất của mạch (mỗi cạnh một ô, Q không cột, A = I − γP, duy nhất khi γ < 1 và tổng hàng ≤ 1, chuẩn cực đại). |
