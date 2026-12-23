# Nhận xét của Claude CLI (thay Codex): mạch 4 "Lợi tức chiết khấu", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html` tại `561d03d`; 9 trang (L02-4-00, L02-4-01, L02-4-02, L02-4-04, L02-4-03, L02-4-05, L02-4-06, L02-4-07, L02-4-08).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach4-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 9,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,07).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Lợi tức chiết khấu" (mạch 4) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html#/4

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
Ảnh đính kèm là 9 trang của phần này, đúng thứ tự trình chiếu (L02-4-00, L02-4-01, L02-4-02, L02-4-04, L02-4-03, L02-4-05, L02-4-06, L02-4-07, L02-4-08), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L02-4-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
Tôi đã đọc đủ 9 ảnh trang, `mach.md`, `nhan-xet-truoc.md` và `cac-mach-khac.md`. Báo cáo ở dưới.

# Nhận xét bản sửa (vòng 3): mạch 4 "Lợi tức chiết khấu" (L02-4-00 → L02-4-08)

*Về nguồn đọc:* trong `mach.md`, mô tả hình của 4-05 vẫn là bản cũ (hàng thưởng "1, 1, 1, 1"). Ảnh thì đã dùng quỹ đạo mẫu 2, 1, 2, −10. Tôi đọc theo ảnh.

## Kể lại như sinh viên

*Tôi chỉ dựa vào chữ và hình của 9 trang, cộng những gì mạch 1–3 đã dạy.*

### 1. Ý đồ của phần này

Xe đua là nhiệm vụ tiếp diễn. Nếu luôn chậm, xe không bao giờ vào Q, tổng 1 + 1 + ⋯ vô hạn. Cách lái "nhanh ở Mát, chậm ở Nóng" cũng cho tổng vô hạn. Hai vô hạn thì không so được (L02-4-01).

Mạch nhân thưởng ở bước k với trọng số γ^k giảm dần, để tổng hữu hạn (4-01, 4-02). Sau đó mạch đi qua các bước:
- γ quyết định tầm nhìn gần hay xa (4-04);
- trạng thái hấp thụ biến lượt dừng thành dãy vô hạn, để một công thức dùng cho mọi lượt (4-03);
- γ^k đọc được như xác suất lượt còn chạy (4-05);
- hệ thức truy hồi cho phép tính lùi, và chặn R_max/(1−γ) bảo đảm lợi tức hữu hạn (4-06, 4-07).

Mạch dừng ở: lợi tức đã hữu hạn và tính được, nhưng xe có thể ở lại Mát, nên lợi tức ngẫu nhiên và chưa so được (4-08).

- Câu "chưa so được" ở 4-08 khép đúng lời "không so được" ở 4-01. Tốt.
- **Chỗ phải đoán (L02-4-02):** dòng "Nhanh, ở lại Mát mãi: … = 4" là một chính sách hay một lần chạy của cách lái thứ hai? Tôi chỉ đoán được là "một nhánh", nhờ vòng "nhánh khác, ½" ở 4-07 và câu cuối 4-08.
- **Chỗ phải đoán (L02-4-06):** chặn (b) chứng tỏ *mọi* cách lái đều có lợi tức hữu hạn. Sinh viên phải tự nối điều đó với vấn đề ở 4-01, vì dòng Ý nghĩa chỉ ghi "xe đua: … 20".

### 2. Các phương pháp xuất hiện

Đây là mạch khái niệm, không có thuật toán chính.

**a. Chiết khấu (4-01, 4-02, 4-04)**
- *Ý tưởng:* thưởng càng xa thì càng nhẹ. Chờ thêm một bước, trọng số nhân thêm γ.
- *Làm gì:* nhân thưởng đầu với 1, thưởng sau với γ, thưởng sau nữa với γ², rồi cộng hết.
- *Vì sao giải được vấn đề:* tổng trọng số hữu hạn (1; 2; 10 khi γ = 0; ½; 0,9). Thưởng bị chặn thì tổng có trọng số cũng hữu hạn.
- *Khác cách trước:* lợi tức nhắc lại ở L02-1-02 cộng đều tới T, nên chỉ dùng được khi lượt dừng.
- *Nối với ví dụ:* ô cam k = 3 ở 4-04 ghi "R₄ = −10 góp 0 / −1,25 / −7,29". Nhờ nhãn R₄, tôi nhận ra đây là thưởng cuối của quỹ đạo mẫu.

**b. Trạng thái hấp thụ (4-03)**
- *Ý tưởng:* sau khi kết thúc, coi như xe đứng mãi ở Q, mỗi bước nhận thưởng 0.
- *Làm gì:* dãy 2, 1, 2, −10 được nối thêm 0, 0, …; ngoặc "cả hai: dãy vô hạn" cho thấy hai loại lượt nay cùng dạng.
- *Vì sao giải được vấn đề:* công thức tổng tới ∞ ở 4-02 áp được cho cả lượt dừng, và G_T = 0.
- Nhãn "Q hấp thụ, ngoài S" giải được xung đột với "Q ∉ S" ở L02-3-09.

**c. Trọng số như xác suất còn chạy (4-05)**
- *Ý tưởng:* giả sử sau mỗi bước, lượt dừng độc lập với xác suất 1 − γ. Khi đó γ^k là xác suất lượt còn chạy tới bước k.
- *Làm gì:*
  1. Mỗi bước, lượt đi tiếp (mũi tên γ) hoặc rơi vào ô "dừng: hấp thụ, thưởng 0".
  2. Thưởng ở bước k chỉ nhận được nếu lượt còn chạy, nên nó góp "thưởng × xác suất còn chạy".
  3. Cộng 2·1 + 1·½ + 2·¼ − 10·⅛ được 1,75 = G₀.
- *Vì sao trọng số là lũy thừa:* xác suất dừng mỗi bước như nhau và các bước độc lập, như Giả thiết đã ghi.
- **Không rút ra được từ trang chiếu (L02-4-05):** vì sao mạch cần cách đọc này. Trang chỉ nói nó cho cùng số. Trang không nói nó đem lại gì: γ < 1 giống như thêm khả năng dừng mỗi bước, nên chiết khấu đóng vai "lượt chắc kết thúc". Đây đúng là cặp điều kiện "γ < 1 hoặc lượt chắc chắn kết thúc" ở L02-7-02.
- **Chỗ dễ hiểu sai (L02-4-05):** với γ = ½, các số 1, ½, ¼, ⅛ trùng đúng xác suất để xe đi theo quỹ đạo mẫu tới bước k. Mỗi chuyển M → N hay N → M có xác suất ½, và L02-2-04 đã tính ½·½·½·1 = ⅛. Hình lại ghi "bước 0: M → còn chạy γ → bước 1: N". Sinh viên rất dễ kết luận "trọng số = xác suất của quỹ đạo". Kết luận này sai: với γ = 0,9 trọng số là 1; 0,9; 0,81; 0,729, còn xác suất quỹ đạo vẫn là ½, ¼, ⅛.
- "Trung bình tổng thưởng" ở dòng cuối là trung bình theo gì? Theo lúc dừng giả định, không theo môi trường. Trang không phân biệt hai việc này với kỳ vọng của giá trị ở L02-1-02.

**d. Tính ngược lợi tức (4-06, 4-07)**
- *Ý tưởng:* lợi tức bây giờ bằng thưởng kế cộng γ lần lợi tức từ bước sau.
- *Làm gì:* bắt đầu từ G₄ = 0. Lùi từng bước: nhân với ½, rồi cộng thưởng của bước đó. Được −10; −3; −0,5; 1,75.
- *Vì sao đúng:* ngoặc (2) ở 4-06 chỉ ra phần sau thưởng kế chính là G_{t+1}.
- *Khác cách trước:* cộng chuỗi cũng ra 1,75, nhưng cách lùi cho mọi G_t trong một lượt, như trang đã ghi.
- **Chỗ phải đoán (L02-4-06):** dòng Trực quan "Luôn chậm: G₁ = 2". Vì sao G₁ = 2? Phải tự nhận ra rằng từ bước 1, dãy thưởng vẫn là 1, 1, …

**e. Chặn của lợi tức (4-06)**
- *Ý tưởng:* thưởng bị chặn bởi R_max thì lợi tức bị chặn bởi R_max nhân tổng trọng số.
- *Với xe đua:* chặn là 20. Bảng 4-07 kiểm lại: "Mọi G_t trong [−20, 20]: khớp chặn (b)".

### 3. Các công thức chính

- **G_t = Σ γ^k R_{t+k+1}** (4-02):
  - (1) γ^k là phần được tính của thưởng cách k bước.
  - (2) R_{t+k+1} là thưởng nhận sau k bước.
  - "T = ∞ ⇒ γ < 1": lượt không dừng thì buộc γ < 1.
  - Thay số: 1 + ½ + ¼ + ⋯ = 2 (4-01); 2 + ½·2 + ⋯ = 4 (4-02). Kể lại được.
- **R_k = 0 (k > T) ⇒ G_T = 0** (4-03): sau khi kết thúc chỉ còn thưởng 0, nên lợi tức tại lúc kết thúc bằng 0. Kể lại được.
- **Thưởng × xác suất còn chạy, cộng lại = G₀** (4-05):
  - Màu cam là thưởng, màu xanh là xác suất còn chạy.
  - Thay số ra 1,75.
  - Kể lại được, trừ chỗ "trung bình theo gì" đã nêu ở 2c.
- **G_t = R_{t+1} + γ G_{t+1}, G_T = 0** (4-06):
  - (1) là thưởng kế, nhận nguyên.
  - (2) là lợi tức từ bước sau, bị nhân γ.
  - G_T = 0 là điểm xuất phát khi lùi.
  - Thay số ở bảng 4-07. Kể lại được.
- **|G_t| ≤ R_max/(1−γ)** (4-06):
  - R_max chặn độ lớn mọi thưởng (|−10|).
  - (3) là tổng trọng số 1/(1−γ).
  - Thay số ra 20. Kể lại được.

## Đề xuất lần trước: đã làm gì, làm tốt đến đâu

| Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|
| 4-01: thống nhất tên "luôn chậm" (kể cả tiêu đề) | Đã làm | Tốt. 4-01, 4-06 và các mạch khác nay dùng cùng tên. |
| 4-02: thay dòng lặp "= 2" bằng "Nhanh, ở lại Mát mãi: … = 4" | Đã làm nguyên văn | Tốt: hết lần lặp số 2, có số cho cách lái thứ hai. Còn mơ hồ "chính sách hay một nhánh" (xem dưới). |
| 4-02: câu dẫn "Trọng số giảm, tổng hữu hạn." | Đã làm | Tốt. |
| 4-04: nhãn "R₄ = −10 góp …" | Đã làm cả ba biểu đồ | Tốt. Số đúng: 0; ⅛·(−10) = −1,25; 0,9³·(−10) = −7,29. |
| 4-03: nhãn "Q hấp thụ, ngoài S" | Đã làm | Tốt. Hết xung đột với L02-3-09. |
| 4-05: dùng quỹ đạo mẫu (2, 1, 2, −10; hàng góp; 1,75 = G₀) | Đã làm | Rất tốt. Phép nhân "thưởng × xác suất" hiện ra, nối thẳng 4-03 với 4-07. Nhưng phát sinh chỗ trùng ½ (xem dưới). |
| 4-05: tô màu hai thừa số | Làm một phần | Công thức dưới hình đã tô cam/xanh. Các ô "góp vào G₀" trong hình vẫn đen. |
| 4-05: bỏ dòng "Luôn chậm … = 2" | Đã làm | Tốt. |
| 4-05: nhãn ô xám "dừng: hấp thụ, thưởng 0" | Đã làm | Tốt. Chỗ nối 4-03 → 4-05 nay có chữ. |
| 4-06: Trực quan có lý do cho G₁ và ra G₀ = 2 | Làm một phần | Có G₁ = 2 và phép tính 1 + ½·2. Thiếu lý do của G₁ = 2. |
| 4-06: Ý nghĩa "mọi cách lái", bỏ hai dấu hai chấm | Chưa làm | Vẫn "Ý nghĩa: xe đua: …". Chặn chưa được nói là đóng vấn đề 4-01. |
| 4-06: tên tiếng Anh cho "hệ thức truy hồi" | Chưa làm | Nhỏ. |
| 4-07: "khớp chặn (b)" | Đã làm | Tốt. |
| 4-08: nối câu cuối với lời hứa 4-01 | Đã làm ("chưa so được") | Tốt. Mạch khép vòng: vô hạn → hữu hạn → còn ngẫu nhiên. |
| 4-08: thêm "(C) khi luôn chậm" vào Lời giải | Chưa làm | Nhỏ. Trang đã sát trần âm tiết, có thể bỏ qua. |

**Tóm lại:** 10 đề xuất làm đủ, 3 làm một phần, 3 chưa làm (đều nhỏ). Các sửa về hình đều làm tốt, nhất là 4-05. Còn ba chỗ hở:
1. 4-05 chưa nói cách đọc xác suất để làm gì, và dễ bị đọc nhầm thành xác suất quỹ đạo.
2. Dòng Trực quan 4-06 thiếu lý do của G₁ = 2.
3. Chặn (b) chưa được gắn với "mọi cách lái".

## Kiểm trình tự học phần (NT-RL-14)

| Điểm kiểm | Kết quả |
|---|---|
| Bài không có thuật toán chính | Đạt. Không có trang "Thuật toán." hay listing. Tính ngược ở 4-07 là phép tính tay. |
| Mở đầu: bài toán, ví dụ xe đua, ứng dụng có nguồn | Đạt (ngoài phạm vi chấm): L02-1-05; 1-06 (CS188); 1-07 (Szepesvári 2010); 1-08 (Gymnasium 1.4.0). |
| Vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | **Đạt về khung, còn một lệch nhỏ.** Khung: vấn đề có số (4-01) → trực giác và định nghĩa (4-02) → trực giác về γ có số (4-04) → khái niệm phụ hấp thụ (4-03) → diễn giải có số (4-05) → trực giác và mệnh đề (4-06) → vận dụng (4-07) → kiểm tra (4-08). Lệch: 4-05 vẫn là một trạm không có "kết luận để dùng". Không trang sau nào dùng ý "dừng ngẫu nhiên". "Cách khác" ở 4-07 nay lặp nguyên phép cộng của 4-05. Trừ ở "Mạch dẫn dắt". |
| Mỗi mạch nội dung có "Câu hỏi:" | Đạt: L02-4-08. Câu hỏi kiểm đúng giả thiết "T = ∞ ⇒ γ < 1". |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | Đạt (ngoài phạm vi): L02-6-12, 6-13. Bài 02.11–02.14 được xếp cho mạch 4 ở L02-7-05. |
| v_π, q_π không qua phương trình Bellman | Đạt. Dòng Trực quan 4-06 nay là phép kiểm số (G₀ = 1 + ½·2), không còn dạng giải G₀ = 1 + ½G₀. Mạch chỉ có truy hồi trên G_t của một dãy thưởng cho sẵn. |

## Nhận xét và đề xuất theo trang

Các đề xuất xếp theo mức ưu tiên trong từng trang.

### L02-4-05: xác suất còn chạy (ưu tiên cao nhất)

**1. Tách γ khỏi xác suất chuyển** (Hiểu trực quan thuật toán, Liên kết ví dụ–toán).
- Bỏ tên trạng thái trong nhãn cột: "bước 0: M" thành "bước 0", tương tự cho các bước sau. Hàng thưởng 2, 1, 2, −10 và nhãn "quỹ đạo mẫu" đã đủ để nhận ra quỹ đạo.
- Đặt nhãn ngắn "đồng xu riêng" (≤ 5 âm tiết, không tính vào số đếm) cạnh mũi tên "còn chạy γ" đầu tiên.
- Đổi Giả thiết thành "Giả thiết: mỗi bước dừng độc lập với xe, xác suất 1 − γ." (thêm 2 âm tiết).

Khi đó mũi tên γ không còn trông như cạnh M → N có xác suất ½. Con số ⅛ của −10 cũng không bị đọc thành xác suất ⅛ của quỹ đạo ở L02-2-04.

**2. Nói cách đọc này dùng để làm gì** (Ý đồ, Mạch dẫn dắt). Thay dòng cuối "Bước k còn chạy: xác suất γ^k; trung bình tổng thưởng là lợi tức chiết khấu." bằng:

> **Ý nghĩa:** γ < 1 như dừng ngẫu nhiên; G₀ là trung bình tổng thưởng theo lúc dừng.

Dòng mới:
- cho thấy chiết khấu đóng vai "lượt chắc kết thúc", báo trước cặp điều kiện ở Tổng kết;
- nói rõ trung bình theo lúc dừng, không theo môi trường;
- dài khoảng 16 âm tiết, như dòng cũ. Ý "bước k còn chạy: γ^k" đã nằm ở tiêu đề và các cột ½, ¼, ⅛.

**3. Tinh chỉnh:** tô màu các ô "góp vào G₀" như công thức dưới hình (thừa số thưởng màu cam, thừa số xác suất màu xanh). Hình khi đó đọc được mà không cần dòng công thức.

### L02-4-06: truy hồi và chặn

**1. Dòng Trực quan** (Liên kết ví dụ–toán). Thay bằng phép tách đuôi, đúng hình dạng của ngoặc (2):

> **Trực quan.** Luôn chậm: ½ + ¼ + ⋯ = ½·(1 + ½ + ⋯), nên G₀ = 1 + ½·2.

- Số đều lấy từ bảng 4-01.
- Không cần đoán G₁ = 2.
- Thấy ngay "γ nhân với lợi tức từ bước sau".
- Số âm tiết không đổi (khoảng 7).

**2. Dòng Ý nghĩa** (Ý đồ của mạch). Đổi thành:

> **Ý nghĩa:** mọi cách lái, |G_t| ≤ |−10|/(1 − ½) = 20.

Dòng mới bỏ hai dấu hai chấm, ngắn hơn khoảng 2 âm tiết, và nói thẳng rằng vấn đề 4-01 đã được giải cho mọi cách lái.

**3. Văn phong:** thêm tên tiếng Anh ở tiêu đề: "Hệ thức truy hồi (recursion) và chặn của lợi tức". Tiêu đề không tính âm tiết.

### L02-4-02: định nghĩa

Gắn dòng cuối với cách lái thứ hai của 4-01: **"Nhanh ở Mát, xe ở lại Mát mãi: 2 + ½·2 + ¼·2 + ⋯ = 4."** (thêm khoảng 2 âm tiết).
- Bù lại bằng cách rút Trực quan thành "Chờ thêm một bước: nhân thêm γ." (bớt 2).
- Sinh viên sẽ đọc dòng này là một nhánh của cách lái đã nêu, không phải chính sách "luôn nhanh". Dòng này cũng báo trước "nhánh khác, ½" (4-07) và "Xe có thể ở lại Mát" (4-08).

### L02-4-07: tính ngược

"Cách khác: 2 + ½·1 + ¼·2 + ⅛·(−10) = 1,75" nay lặp nguyên công thức dưới hình 4-05.
- Đề xuất rút thành **"Cách khác: cộng chuỗi, cùng 1,75."** (thêm 3 âm tiết, trang khoảng 28/30).
- Dòng này nhắc lại kết quả của trang xác suất còn chạy thay vì tính lại. Nó cũng đối lại "không cộng chuỗi" ở 4-06.
- Các phần còn lại của trang (chuỗi lùi, bảng hiện dần, "Một lượt lùi cho mọi G_t", "khớp chặn (b)") giữ nguyên. Đây vẫn là trang tốt nhất của mạch.

### L02-4-04: trọng số theo γ

Tốt. Một tinh chỉnh: chú thích trục "trọng số γ^k của R_{t+k+1}" có thể thêm "(t = 0)" để R₄ ở k = 3 không phải suy ra. Trang khoảng 29 âm tiết chưa kể nhãn hình. Nếu `deck_lint.py` tính nhãn "tổng tới ∞ = 1/(1 − γ) = …", nên kiểm lại trần 30.

### L02-4-03, L02-4-08

Đạt. Không có đề xuất bắt buộc.

## Ghi chú không tính điểm

Mô tả hình (alt) trong `mach.md` chưa theo kịp ảnh. Nên cập nhật để ghi chú bài giảng và bản trợ năng khớp với trang:

| Trang | Mô tả hình còn ghi | Ảnh hiện tại |
|---|---|---|
| 4-05 | "Hàng thưởng nhận dưới các cột: 1, 1, 1, 1"; không có hàng "góp vào G₀" | Thưởng 2, 1, 2, −10; có hàng "góp vào G₀" |
| 4-04 | Chưa nhắc ô cam k = 3 và nhãn R₄ | Có ô cam k = 3, nhãn "R₄ = −10 góp …" |
| 4-03 | "Q hấp thụ" | "Q hấp thụ, ngoài S" |

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Còn hai điểm cần xác nhận, không ảnh hưởng điểm:

1. `deck_lint.py` có tính nhãn hàng của bảng ở L02-4-01 ("phần thưởng", "tổng có trọng số", …) vào số âm tiết không? Nếu có, trang khoảng 40/40.
2. Ở L02-4-04, các nhãn trong hình dạng "tổng tới ∞ = 1/(1 − γ) = 2" có bị tính là nhãn dài hơn 5 âm tiết không? Chữ trên trang đã khoảng 29/30.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8: vấn đề (4-01) và trạm dừng "chưa so được" (4-08) nay khép vòng, nhưng phần Kể lại còn một chỗ không rút ra được (vai trò của 4-05), dòng 4-02 chưa gắn với cách lái thứ hai, và chặn ở 4-06 chưa nói "mọi cách lái". |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8: chiết khấu, hấp thụ, xác suất còn chạy và tính ngược đều kể được bằng lời; còn thiếu lý do cần cách đọc xác suất ở 4-05, hình 4-05 dễ khiến đọc γ^k thành xác suất quỹ đạo (½ trùng xác suất chuyển), và G₁ = 2 ở 4-06 không có lý do. |
| Mạch dẫn dắt | 8,5 | Mốc 8: thứ tự 4-02 → 4-04 → 4-03 → 4-05 → 4-06 → 4-07 nay đẩy câu hỏi từng bước với chung quỹ đạo mẫu; còn 4-05 không để lại kết luận cho trang sau dùng, và "Cách khác" ở 4-07 lặp nguyên phép cộng của 4-05. |
| Trực quan hóa | 9 | Mốc 9: bảng hiện dần, ba biểu đồ γ có ô R₄, dòng thời gian hấp thụ, sơ đồ còn chạy với hàng góp và chuỗi lùi mang đủ cấu trúc và quá trình; còn lại là tinh chỉnh (tô màu ô góp, bỏ tên trạng thái ở nhãn cột 4-05). |
| Liên kết ví dụ–toán | 8,5 | Mốc 8: mọi công thức chính có dòng thay số xe đua (2; 4; G_T = 0; 1,75; −10, −3, −0,5, 1,75; 20; −5); còn G₁ = 2 ở dòng Trực quan 4-06 là một con số không có đường tính. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: định nghĩa, hấp thụ, diễn giải xác suất (giả thiết và hàng góp) và mệnh đề (a)(b) đều có trực giác trên ví dụ cùng dòng chứng minh nằm trong ngoặc; phần còn lại chỉ là tinh chỉnh. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi bước tính ngược ở 4-07 gắn với một tính chất đã nêu (G_T = 0 ở 4-03, ×γ rồi +R ở 4-06, kiểm [−20, 20] bằng chặn (b)), và lợi ích "một lượt lùi cho mọi G_t" đã ghi trên trang. |
