# Nhận xét của Claude CLI (thay Codex): mạch 6 "Thiết kế phần thưởng", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html` tại `561d03d`; 14 trang (L02-6-00, L02-6-01, L02-6-02, L02-6-03, L02-6-04, L02-6-05, L02-6-06, L02-6-07, L02-6-08, L02-6-09, L02-6-10, L02-6-11, L02-6-12, L02-6-13).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach6-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Thiết kế phần thưởng" (mạch 6) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html#/6

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

Phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14) cho bài khái niệm này, theo các điểm sau:
- Bài không có thuật toán chính.
- Mạch mở đầu nêu bài toán, ví dụ chung (xe đua) và ứng dụng thực tế có nguồn.
- Các mạch khái niệm đi theo vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra.
- Mỗi mạch nội dung có một "Câu hỏi:".
- Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối.
- $v_\pi$, $q_\pi$ tính không qua phương trình Bellman, vì phương trình này thuộc Bài 03.

Chỗ nào lệch trình tự thì nêu như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 14 trang của phần này, đúng thứ tự trình chiếu (L02-6-00, L02-6-01, L02-6-02, L02-6-03, L02-6-04, L02-6-05, L02-6-06, L02-6-07, L02-6-08, L02-6-09, L02-6-10, L02-6-11, L02-6-12, L02-6-13), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L02-6-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
Mình đã đọc xong 14 trang, `mach.md`, `cac-mach-khac.md` và nhận xét lần trước. Báo cáo ở dưới.

# Nhận xét mạch 6 "Thiết kế phần thưởng" (L02-6-00 … L02-6-13), vòng sau chỉnh sửa

## Kể lại như sinh viên

*(Chỉ dựa trên ảnh và chữ của 14 trang, cùng những gì mạch 1–5 đã dạy.)*

### 1. Ý đồ của phần này

Ở mạch 5 em đã tính được $v_{\pi_1}(\mathrm M)=3{,}5$. Con số đó chỉ đo phần thưởng do người thiết kế đặt. Đặt sai thì tác tử tối ưu sai thứ, như thuyền CoastRunners quay vòng ăn điểm mà không về đích (L02-6-01). Thưởng đúng ý (thắng ván) thì thưa: 39 nước được 0, nên học chậm. Thưởng dày (ăn quân) thì có thể lệch và dẫn tới thua (L02-6-02). Câu hỏi của mạch là: thêm thưởng thế nào để học nhanh hơn mà chính sách tốt hơn vẫn tốt hơn.

Mạch thử ba cách: cộng hằng số, thưởng mục tiêu phụ, định hình theo thế năng. Chỉ cách cuối giữ thứ tự với mọi chính sách. Mạch kết ở giới hạn: định hình không cứu được thưởng gốc sai, khi đó phải sửa đặc tả (L02-6-10, bài mê cung).

- **Phải đoán (L02-6-08):** nửa "học nhanh" trên xe đua chỉ còn dòng "Mát sang Nóng: $-1$ ngay." Em không thấy vì sao "ngay" lại có lợi. Ý cần thấy là thưởng gốc cho cạnh này $+2$ (trông có lợi), còn cái giá $-10$ chỉ đến muộn. Trang không nói điều đó.

### 2. Các phương pháp

**(a) Cộng hằng số (L02-6-03 → L02-6-05)**
- *Ý tưởng:* cộng cùng một số $b$ vào mọi phần thưởng, như một chi phí thời gian.
- *Cách làm:* mỗi bước nhận thêm $b$, nên lợi tức tăng thêm $b$ nhân tổng trọng số của các bước còn chạy.
  - Lượt không dừng: tổng trọng số là 2 với mọi chính sách, nên mọi giá trị dịch cùng một lượng. Với $b=-1$: $\pi_1$ từ 3,5 thành 1,5, luôn chậm từ 2 thành 0.
  - Lượt dừng được: chính sách dừng sớm bị cộng ít lần hơn. Hình cột cho thấy chậm ở Nóng có tổng 2 (thêm $-2c$), nhanh ở Nóng có tổng 1 (thêm $-c$). Khi $c>12{,}5$, lao vào Quá nhiệt lại thành lựa chọn tốt hơn (L02-6-04).
- *Vì sao trả lời được câu hỏi:* cách này cho biết khi nào thứ tự giữ và khi nào đổi. Nó không giúp học nhanh, vì "hằng số không chỉ hướng" (L02-6-06).

**(b) Thưởng mục tiêu phụ (L02-6-06)**
- *Ý tưởng:* thưởng khi tới gần mục tiêu phụ, không trừ khi ra xa.
- *Cách làm:* xe đạp đi vòng quanh điểm xuất phát. Nửa vòng tới gần được "+", nửa vòng ra xa được 0, nên mỗi vòng lãi +1. Tác tử học cách đi vòng thay vì tới cờ.
- *Khác (a):* thưởng phụ thuộc trạng thái nên chỉ được hướng đi. Đổi lại, nó tạo vòng thưởng dương nên lệch.

**(c) Định hình theo thế năng (L02-6-07 → L02-6-10)**
- *Ý tưởng:* gán cho mỗi trạng thái một thế năng, bằng 0 khi kết thúc. Thưởng thêm là thế năng sau (có chiết khấu) trừ thế năng trước.
- *Cách làm:*
  - Đi lên thì được cộng, đi xuống thì bị trừ, nên một vòng kín không lãi.
  - Cộng dọc một quỹ đạo, phần "sau" của bước này khử phần "trước" của bước kế (các ô gạch chéo ở L02-6-08). Chỉ còn lại âm thế năng của trạng thái xuất phát.
  - Luôn chậm và quỹ đạo mẫu cùng xuất phát từ Mát nên cùng bị trừ 1.
- *Vì sao giải được:* lượng trừ chỉ phụ thuộc trạng thái đầu, như nhau cho mọi chính sách. Chênh lệch giữ, nên thứ tự giữ. Bảng L02-6-10 và dòng $q'$ ($1{,}75<2{,}5$) xác nhận điều này.
- *Khác (b):* đi xuống bị trừ, nên đi vòng không lãi. Bảng L02-6-11 cho thấy: theo đề bài, vòng Mát→Nóng→Mát lãi $\tfrac12$; theo thế năng, vòng đó lỗ $\tfrac34$.
- **Phải đoán (L02-6-07):** hình ghi "Φ tăng dần về đích" và "đích Φ = 0". Muốn hai điều này cùng đúng thì Φ phải âm ở mọi chỗ khác, nhưng hình không ghi. Ở xe đua thì ngược lại: $\Phi(\mathrm M)=1>0$. Quy tắc "cao ở trạng thái tốt, 0 khi kết thúc" khớp cả hai trường hợp, nhưng em phải tự suy ra mới thấy.
- **Phải đoán (L02-6-11):** lời giải ghi "thêm 1", còn bảng ghi $\tfrac12$ cho cùng vòng ấy. Một số là không chiết khấu, một số có chiết khấu, và trang không nói rõ. Trang cũng không nói *vì sao* "không chắc giữ": thưởng này không có dạng thế năng, nên mệnh đề L02-6-09 không áp dụng được.

**(d) Sửa đặc tả (L02-6-10, L02-6-12 → L02-6-13).** Mê cung có $\gamma=1$, mọi đường thoát đều có lợi tức 1. Có hai cách sửa: thêm chi phí mỗi bước, hoặc lấy $\gamma<1$. Định hình không sửa được.
- **Không rút ra được từ trang chiếu (L02-6-13 ↔ L02-6-09):** dòng "Thế năng giữ thứ tự" dùng cho mê cung với $\gamma=1$, nhưng mệnh đề L02-6-09 chỉ phát biểu cho $\gamma<1$. Từ mặt trang, em không biết kết luận đó có còn đúng hay không. Hình L02-6-07 ("γ = 1: tổng 0") cũng nằm ngoài giả thiết.
- **Phải đoán (L02-6-13):** dòng "(c) Chi phí 1 mỗi bước: $G_0=-k$" không nói rõ thưởng +1 khi thoát còn hay bỏ. Nếu giữ +1 thì $G_0=1-k$. Trang cũng không nói đây chính là cộng hằng số khi lượt kết thúc được (L02-6-05), lần này dùng để cố ý đổi thứ tự.

### 3. Các công thức chính

| Trang | Công thức | Kể lại |
|---|---|---|
| L02-6-03 | $G'=G+b\sum\gamma^k=G+\frac b{1-\gamma}$ | $b$ là lượng cộng mỗi bước; (1) là tổng trọng số các bước, bằng 2 khi $\gamma=\tfrac12$; mọi lợi tức dịch cùng lượng. Kể được. |
| L02-6-04 | $q'_{\pi_1}(\mathrm N,\mathrm{ch})=2{,}5-2c$, $q'_{\pi_1}(\mathrm N,\mathrm{nh})=-10-c$ | Chậm thì trả phí mãi, nhanh thì trả một lần; hai đường cắt nhau ở $c=12{,}5$. Kể được. |
| L02-6-05 | $v'_\pi=v_\pi+b\,\mathbb E_\pi[\sum_0^{T-1}\gamma^k]$ | (1) đã có chú giải trên hình ("γ^k tới lúc dừng"); cột phải nối với $-2c$, $-c$. Kể được. |
| L02-6-07 | $F=\gamma\Phi(s')-\Phi(s)$ | (1) là thế năng sau, có chiết khấu; (2) là thế năng trước. Kể được. Dấu của Φ trên hình xe đạp phải đoán. |
| L02-6-08 | $F(\mathrm M,\mathrm{ch},\mathrm M)=-\tfrac12$ | Mỗi ô là $\gamma^kF$; số trùng nhau thì khử; tổng tiến về $-\Phi(\mathrm M)$. Kể được. |
| L02-6-09 | $v'_\pi=v_\pi-\Phi(s)$, $q'_\pi=q_\pi-\Phi(s)$ | (1) chung cho mọi chính sách; dòng thay số $q'$ ở L02-6-10. Kể được. Giả thiết $\gamma<1$ hẹp hơn chỗ dùng ở L02-6-13. |
| L02-6-13 | $G_0=1$; $-k$; $\gamma^{k-1}$ | Cách tính $\gamma^{k-1}$ kể được. $-k$ phải đoán (xem trên). |

Tôi đã kiểm lại các số sau và tất cả đều đúng: nhãn $F$ trên cạnh, các tổng tích lũy $-\tfrac12,\dots,-\tfrac{31}{32}$ và $-1,-\tfrac34,-1,-1$, giao điểm 12,5, bảng L02-6-10, bảng L02-6-11. Chỉ dòng (c) ở L02-6-13 có số không khớp đề nếu +1 vẫn được giữ.

---

## Đối chiếu với nhận xét lần trước

| # | Đề xuất trước | Đã làm? | Mức độ, phần còn lại |
|---|---|---|---|
| 1 | L02-6-11: đặt thưởng đề bài cạnh dạng thế năng; chuyển "thưởng gốc sai…" sang L02-6-10 | Có | Bảng hai cột "Đề bài / Thế năng" rõ, câu chuyển đã sang L02-6-10, có thêm "Kết luận:". Còn thiếu: lý do "không có dạng thế năng"; chỗ lệch "thêm 1" so với $\tfrac12$. |
| 2 | L02-6-08: "Mát sang Nóng: −1 ngay, trước khi gặp −10"; đổi tiêu đề | Phần lớn | Tiêu đề đã đổi. Dòng mở bị rút mất vế "trước khi gặp −10", nên mất luôn lý do vì sao $-1$ ngay là có lợi. |
| 3 | L02-6-07: định nghĩa "cao ở trạng thái tốt, 0 khi kết thúc"; bỏ dòng thừa | Có | Còn thiếu: hình chưa cho thấy Φ âm trước đích. |
| 4 | L02-6-13: nối (c) với cộng hằng số; dòng cuối nhắc thế năng | Một nửa | Dòng cuối đã nhắc thế năng. (c) chưa nối với L02-6-05. Bỏ chữ "Bỏ +1" (do chính đề xuất trước gợi ý) làm $G_0=-k$ thành mơ hồ. |
| 5 | L02-6-05, L02-6-09: "γ<1 hoặc luôn kết thúc"; chú giải (1); nối $-c$ | Một nửa | Chú giải (1) và "b = −c: −2c, −c" đã làm tốt. Giả thiết vẫn là $\gamma<1$, nay thành lỗ hổng thật, vì L02-6-13 dùng mệnh đề với $\gamma=1$. |
| 6 | L02-6-10: vẽ chênh lệch, hoặc thêm dòng $q'$ | Phương án phụ | Đã có dòng $q'$. Chênh lệch vẫn chỉ nói bằng chữ. |
| 7 | L02-6-02: tách hai yêu cầu; nhãn "39 nước: 0" | Có, đầy đủ | Tốt. |
| 8 | L02-6-03: nêu chính sách không vào Q | Có, đầy đủ | Gộp vào dòng ví dụ, gọn. |
| 9 | L02-6-06: nêu đủ bước "chỉ hướng nhưng có thể lệch" | Có | Viết thành "chỉ, nhưng dễ lệch". Chữ "chỉ" đứng một mình dễ đọc nhầm thành "duy nhất". |

Kết luận: 9/9 đề xuất đã được xử lý ở mức nào đó; 4 đề xuất làm đầy đủ. Hai đề xuất làm một nửa (4, 5) nay gặp nhau ở L02-6-13: trang vận dụng một mệnh đề ngoài giả thiết của nó, và có một con số mơ hồ.

---

## Kiểm trình tự (NT-RL-14) cho bài khái niệm

| Điểm kiểm | Kết quả |
|---|---|
| Không có thuật toán chính | Đạt. |
| Mạch mở đầu nêu bài toán, ví dụ chung, ứng dụng có nguồn | Đạt ở mạch 1 (L02-1-05 … L02-1-08). Trong mạch 6, CoastRunners và xe đạp đều có nguồn trên trang. |
| Vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | Cụm hằng số đi L02-6-03 → 04 → 05. Cụm thế năng đi L02-6-07 → 08 → 09 → 10 → 11. Cả hai đúng thứ tự. **Lệch (Mạch dẫn dắt):** khâu vận dụng ở L02-6-13 dùng mệnh đề L02-6-09 ngoài giả thiết $\gamma<1$; lời giải (c) không gắn với mệnh đề L02-6-05. Cụm mục tiêu phụ lấy ví dụ có số ở L02-6-11, chấp nhận được. |
| Mỗi mạch nội dung có một "Câu hỏi:" | Đạt (L02-6-11). |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | Đạt (L02-6-12, L02-6-13). |
| $v_\pi$, $q_\pi$ không qua phương trình Bellman | Đạt. L02-6-04 dùng $v_{\pi_1}(\mathrm N)=2{,}5$ cộng phép dịch tổng trọng số. L02-6-08 cộng theo quỹ đạo. L02-6-10 lấy 2,75 từ L02-5-08 rồi trừ Φ. |

---

## Nhận xét theo trang

**Điểm mạnh**
- **L02-6-05.** Chú giải "(1): γ^k tới lúc dừng" và cột "b = −c: −2c, −c" nối hình cột với hai đường thẳng ở L02-6-04. Nhờ đó mệnh đề, ví dụ và giao điểm 12,5 đọc thành một chuỗi.
- **L02-6-11.** Bảng hai cột "Đề bài / Thế năng" trên cùng các cạnh Mát⇄Nóng cho thấy chỗ khác nhau: thế năng trừ lại khi rời Mát. Đây là phép so mà vòng trước còn thiếu.
- **L02-6-10.** Dòng $q'_{\pi_1}(\mathrm M,\mathrm{ch})=1{,}75<2{,}5$ cho công thức $q'$ một dòng thay số và nối với phép so $3{,}5>2{,}75$ của mạch 5. Câu "thưởng gốc sai thì sửa đặc tả" đặt cạnh CoastRunners là đúng chỗ.
- **L02-6-08** vẫn là trang mạnh nhất: các ô gạch chéo và vạch $-\Phi(\mathrm M)$ cho thấy ngay vì sao hai quỹ đạo cùng bị trừ 1.

**Vấn đề và đề xuất** (không thêm trang; số âm tiết là ước tính)

1. **L02-6-09 và L02-6-13: giả thiết $\gamma$ (Từ lý thuyết đến thuật toán, Liên kết ví dụ–toán, Mạch dẫn dắt).**
   - *Vấn đề:* mệnh đề đòi $\gamma<1$. Hình L02-6-07 ("γ = 1: tổng 0") và lời giải mê cung ($\gamma=1$, "Thế năng giữ thứ tự") lại dùng nó với $\gamma=1$.
   - *Đề xuất:* đổi giả thiết thành "Với $\gamma<1$, hoặc lượt chắc kết thúc dưới $\pi$, mọi $\pi$:". Điều kiện này trùng định nghĩa $v_\pi$ ở L02-5-05. Đổi dòng chứng minh thành "Tổng chiết khấu của $F$ co lại còn $\Phi(S_T)-\Phi(S_0)=-\Phi(S_0)$". Trang không có hình, đang khoảng 25 âm tiết, thêm khoảng 6 vẫn dưới trần 40.
   - Khi sửa, hàng "Thế năng" ở L02-7-03 cũng cần đổi theo cho khớp (ngoài phạm vi chấm).

2. **L02-6-11: lý do "không chắc giữ" (Hiểu trực quan, Mạch dẫn dắt).**
   - *Đề xuất:* thay "Lời giải: thêm 1; không chắc giữ." bằng "Lời giải: thêm 1, không có dạng thế năng: không chắc giữ." Với $\gamma=1$, vòng kín theo thế năng có tổng 0 (hình L02-6-07); vòng này cho 1, nên mệnh đề L02-6-09 không áp dụng.
   - Đổi nhãn hàng cuối của bảng thành "$\mathrm M\to\mathrm N\to\mathrm M$, $\gamma=\tfrac12$" để thấy $\tfrac12$ là bản có chiết khấu của "thêm 1".
   - Trang tăng khoảng 5 âm tiết, lên khoảng 40, sát trần. Nếu cần, rút "Kết luận:" thành "Thế năng trừ khi rời Mát."

3. **L02-6-08: "học nhanh" trên ví dụ chung (Ý đồ của mạch).**
   - *Đề xuất:* sửa dòng mở thành "Mát sang Nóng: $-1$ ngay, không chờ $-10$." (thêm khoảng 3 âm tiết).
   - Để bù: rút dòng cuối thành "Luôn chậm: lợi tức 2 thành $2-1=1$." Vế "tổng tiến về $-1$" đã có trên hình ("−Φ(M)", "cùng −1").

4. **L02-6-07: dấu của Φ trên hình xe đạp (Liên kết ví dụ–toán, Trực quan hóa).**
   - *Đề xuất:* thay nhãn "Φ tăng dần về đích" bằng thang số trên mũi tên: "Φ: −3 · −2 · −1 · 0 (đích)".
   - Thang này cho thấy quy tắc "cao ở trạng thái tốt, 0 khi kết thúc" áp cho cả hai ví dụ. Đích tốt nhất nên 0 là cao nhất và các chỗ khác âm. Quá nhiệt xấu nhất nên 0 là thấp nhất và Mát dương (L02-6-08). Nhãn chữ ngắn đi, nên không thêm âm tiết.

5. **L02-6-13, lời giải (c) (Từ lý thuyết đến thuật toán, Liên kết ví dụ–toán).**
   - *Đề xuất:* sửa thành "(c) Cộng $b=-1$ mỗi bước, lượt kết thúc được: $G_0=1-k$." Như vậy +1 khi thoát vẫn giữ và số khớp đề. Lời giải dùng lại đúng tên mệnh đề L02-6-05, lần này để đổi thứ tự có chủ ý. Thêm khoảng 5 âm tiết, trang lên khoảng 35/40.
   - *Tùy chọn (Trực quan hóa):* thay bốn gạch đầu dòng bằng một hình nhỏ: mê cung có hai đường thoát, $k=4$ và $k=10$. Dưới hình là bảng $G_0$, hai cột theo độ dài đường:
     - gốc: 1 | 1
     - $b=-1$: −3 | −9
     - $\gamma=0{,}9$: 0,73 | 0,39
     - thế năng: $1-\Phi(s_0)$ | $1-\Phi(s_0)$

     Số trong ô bảng không tính âm tiết. Cách sửa nào đổi được thứ tự sẽ hiện ngay bằng mắt.

6. **L02-6-10: chênh lệch (Trực quan hóa).**
   - *Đề xuất:* thêm hàng "$\pi_1-\pi_{\mathrm{ch}}$": ở Mát ghi "1,5 (gốc 1,5)", ở Nóng ghi "0,5 (gốc 0,5)". Số trong ô không tính âm tiết. Câu "Chênh lệch giữ nguyên" khi đó có số để kiểm.

7. **L02-6-06: câu mở và trần (Mạch dẫn dắt, nhỏ).**
   - Trang có hình, ước tính đã khoảng 31–33 âm tiết, có thể vượt trần 30.
   - *Đề xuất:* sửa câu mở thành "Hằng số không chỉ hướng; thưởng theo trạng thái thì chỉ hướng." Bỏ vế ": vòng thưởng dương" khỏi "Nhận xét.", vì tiêu đề và nhãn "mỗi vòng: +1" đã nói ý này. Trang còn khoảng 28 âm tiết.

**Thứ tự ưu tiên:** đề xuất 1 và 5 trước, vì chúng lấp chỗ "không rút ra được" và con số mơ hồ ở trang vận dụng cuối. Sau đó làm 2 và 3. Các đề xuất 4, 6, 7 là tinh chỉnh.

---

## Câu hỏi cho tác giả

1. **Bằng chứng "học nhanh".** Điểm này giữ nguyên từ vòng trước và không tính vào điểm. Muốn có một đường cong học trên xe đua thì cần một thuật toán chưa dạy, mà luật không cho nêu tên bài sau, hoặc cần một ví dụ thứ hai tính tay đủ, mà TB25 không cho. Đề xuất 3 là phương án nằm trong luật. Nếu tác giả muốn thêm một dòng kết quả có nguồn (ví dụ "Randløv, Alstrøm 1998: có định hình, tới đích sau ít lượt hơn"), tài liệu này cần được thêm vào L02-7-06. Hiện nó chỉ được trích trên hình L02-6-06.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích và hai yêu cầu kể lại được từ L02-6-01, L02-6-02 và điểm kết L02-6-10, nhưng nửa "học nhanh" trên xe đua (L02-6-08) vẫn phải đoán. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: ba cách thêm thưởng kể được bằng lời kèm lý do; còn phải đoán lý do "không chắc giữ" (L02-6-11), và L02-6-13 dùng mệnh đề ngoài giả thiết $\gamma<1$. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: trình tự vấn đề → … → kiểm tra đúng ở cả hai cụm và lượt bấm lạc ý ở L02-6-11 đã sửa; còn khâu vận dụng L02-6-13 chưa nối (c) với L02-6-05 và vượt giả thiết của L02-6-09. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: các so sánh chính đều có hình, nhưng chênh lệch ở L02-6-10 và ba cách sửa mê cung (L02-6-13) vẫn chỉ bằng chữ; hình L02-6-07 thiếu thang Φ. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi công thức có dòng thay số đúng và (1) ở L02-6-05 đã có nghĩa; còn dấu của Φ trên hình xe đạp và $G_0=-k$ ở L02-6-13 phải đoán. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: cả hai mệnh đề có trực giác bằng hình, ví dụ số trên xe đua và dòng chứng minh; việc nới giả thiết cho $\gamma=1$ chỉ là tinh chỉnh một dòng. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: L02-6-11 và dòng cuối L02-6-13 đã gắn với mệnh đề thế năng; còn lời giải (c) chưa gắn với mệnh đề cộng hằng số, và dòng cuối dùng mệnh đề ngoài giả thiết. |
