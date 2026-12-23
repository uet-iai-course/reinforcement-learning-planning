# Nhận xét của Claude CLI (thay Codex): mạch 5 "Chính sách, giá trị trạng thái và giá trị hành động", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html` tại `7b542db` cộng thay đổi chưa commit; 12 trang (L02-5-00, L02-5-01, L02-5-02, L02-5-03, L02-5-04, L02-5-05, L02-5-06, L02-5-07, L02-5-08, L02-5-09, L02-5-10, L02-5-11).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach5-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,43).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Chính sách, giá trị trạng thái và giá trị hành động" (mạch 5) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html#/5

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
Ảnh đính kèm là 12 trang của phần này, đúng thứ tự trình chiếu (L02-5-00, L02-5-01, L02-5-02, L02-5-03, L02-5-04, L02-5-05, L02-5-06, L02-5-07, L02-5-08, L02-5-09, L02-5-10, L02-5-11), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L02-5-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét bản sửa mạch 5: Chính sách, giá trị trạng thái và giá trị hành động (L02-5-00 → L02-5-11)

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Mạch 4 kết thúc bằng ý: xe có thể ở lại Mát, nên lợi tức là ngẫu nhiên. Ở L02-5-01, em thấy cùng cách lái "nhanh ở Mát, chậm ở Nóng" mà mỗi lần chạy cho một lợi tức khác, nằm trong khoảng 3 tới 4. Vì vậy mỗi cách lái và mỗi trạng thái xuất phát cần một con số đại diện là lợi tức trung bình, gọi là giá trị. Mạch đi theo thứ tự:
- chính sách chọn theo trạng thái;
- chính sách $\pi$ và hàm $p$ cho xác suất của mọi nhánh quỹ đạo;
- trung bình lợi tức, tức $v_\pi$;
- ấn định hành động đầu để có $q_\pi$;
- dùng các con số này để so hành động và chính sách (dự đoán và điều khiển).

Chỗ em chưa tự kể được: vì sao không so từng lần chạy với nhau. Trên hình của L02-5-01, mọi lần chạy của $\pi_1$ (3 tới 4) đều hơn luôn chậm (2), nên phép so đã có kết quả mà chưa cần trung bình. **Không rút ra được từ trang chiếu (L02-5-01).** Câu dẫn "cần một số" cũng không nói con số này để làm gì (để so).

### 2. Các phương pháp xuất hiện

Mạch không có thuật toán. Có hai cách tính và một cặp khái niệm.

**(a) Tính giá trị theo vị trí của xe ở từng bước (L02-5-03, L02-5-04, L02-5-06)**
- Ý tưởng: không liệt kê vô số quỹ đạo. Với mỗi bước, tìm xe đang ở đâu với xác suất bao nhiêu, lấy thưởng trung bình của bước đó, nhân trọng số $\gamma^k$ rồi cộng lại.
- Các bước bằng lời:
  - Vẽ cây. Ở mỗi tầng, tác tử chọn theo chính sách (cạnh tím), rồi môi trường rẽ nhánh (chấm đen). Xác suất của một nhánh là tích các xác suất dọc đường đi.
  - Gom các lá có cùng trạng thái để được cột "vị trí sau $k$ bước", ví dụ Mát ở bước 2 là ¼ + ¼.
  - Từ cột đó tính thưởng trung bình của bước. Từ bước 1 trở đi là $\frac12\cdot2+\frac12\cdot1=1{,}5$.
  - Nhân với trọng số của bước rồi cộng tất cả.
- Vì sao giải được vấn đề: đổi được chỗ kỳ vọng và tổng, nên trung bình của tổng bằng tổng các trung bình. Với $\pi_1$, từ Mát hay từ Nóng, bước sau đều là ½ Mát, ½ Nóng, nên thưởng trung bình đứng yên ở 1,5 và chuỗi cộng gọn được.
- Khác mạch 4: mạch 4 tính lợi tức của **một** quỹ đạo, đi ngược từ cuối. Ở đây là trung bình trên **mọi** quỹ đạo, đi xuôi theo bước.
- Chỗ phải đoán:
  - Ở L02-5-04, em không biết vì sao cột bước 3 vẫn là ½–½. Lý do "từ Mát hay Nóng, bước sau đều ½–½" chỉ xuất hiện ở L02-5-06, tức sau khi đã dùng.
  - Hình ở L02-5-04 thiếu hàng trọng số $\gamma^k$, nên phải đọc thêm công thức mới thấy đủ phép tính.

**(b) Ấn định hành động đầu (L02-5-07 → L02-5-09)**
- Ý tưởng: muốn biết lái chậm ở Mát có tốt hơn không thì cho chậm đúng một lần, sau đó quay lại theo $\pi_1$.
- Các bước bằng lời:
  - Bước 0 nhận thưởng của hành động ấn định (1).
  - Xe vẫn ở Mát nên $\pi_1$ chọn nhanh, được 2.
  - Từ bước 2 trở đi giống hệt $\pi_1$ (1,5).
  - Bảng hai hàng ở L02-5-08 cho thấy hai nhánh chỉ khác nhau ở hai cột đầu.
- Vì sao giải được vấn đề: chỉ lệch một bước nên phần sau dùng lại được kết quả cũ. Phép so 3,5 > 2,75 trả lời "ở Mát giữ nhanh".
- Khác (a): (a) cho mỗi trạng thái một số, còn (b) cho mỗi cặp trạng thái–hành động một số.
- Chỗ chưa có lý do: vì sao cần thêm $q$ trong khi đã có $v$. Ý "$v_{\pi_1}(\mathrm M)$ chỉ là một số cho Mát, không so được nhanh với chậm ở Mát" không có trên L02-5-07. **Không rút ra được từ trang chiếu (L02-5-07)**, em chỉ đoán được.

**(c) Dự đoán và điều khiển (L02-5-10)**
- Dự đoán: tính giá trị của một chính sách cho trước.
- Điều khiển: so giá trị các chính sách ở mọi trạng thái để tìm chính sách tốt nhất.
- Em kể lại được. Riêng số 2 ở thẻ "Nóng 2,5 > 2" (giá trị của luôn chậm khi xuất phát ở Nóng) không có đường tính trên trang nào. Em phải tự suy: luôn chậm thì mỗi bước được 1.

### 3. Các công thức chính

- **$\pi(a\mid s)\ge0,\ \sum_a\pi(a\mid s)=1$ (L02-5-02).** Ở mỗi trạng thái, chính sách là một bảng xác suất chọn hành động, các xác suất cộng lại bằng 1. Kể lại được.
  - Chữ "cố định" có thể đọc thành "tất định". Trang không nói đây là "không đổi theo $t$".
  - Hàng "$\pi$ ngẫu nhiên" chỉ có dòng Mát, nên chưa thành một chính sách đầy đủ.
- **$\Pr_\pi(\dots\mid S_0)=\prod\pi\cdot p$ (L02-5-03).**
  - (1) là xác suất tác tử chọn hành động.
  - (2) là xác suất môi trường trả thưởng và trạng thái kế.
  - Nhân dọc nhánh tô được $1\cdot\frac12\cdot1\cdot\frac12=\frac14$.
  - Câu dẫn cho biết kết luận: biết $\pi$ và $p$ là biết xác suất mọi nhánh, ở bước xuất phát nào cũng vậy. Kể lại được.
- **$\mathbb E_{\pi_1}[G_0\mid S_0=\mathrm M]=\sum_k\gamma^k\,\mathbb E[R_{k+1}]$ (L02-5-04).**
  - (1) là trọng số của bước $k$.
  - (2) là thưởng trung bình của bước $k$, lấy từ cột vị trí.
  - Thay số: $2+1{,}5\cdot1=3{,}5$. Kể lại được.
- **$v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$ (L02-5-05).**
  - (2) lợi tức: kể được.
  - (1) "theo chính sách": em không thấy trên trang rằng phép trung bình này lấy trên các nhánh có xác suất $\pi\cdot p$ của L02-5-03, phải tự nối.
  - (3) "bắt đầu, mọi bước": em đoán là "$v$ không phụ thuộc $t$", nhưng cách viết dễ đọc thành "ở $s$ tại mọi bước".
  - Vì sao $v_\pi$ hữu hạn (bảng tổng kết L02-7-03 ghi "xác định và hữu hạn"): **không rút ra được từ trang chiếu (L02-5-05)**, trừ khi em tự nhớ chặn $|G_t|\le20$ của mạch 4.
- **$v_{\pi_1}(\mathrm N)=1+1{,}5\cdot(\frac12+\frac14+\cdots)=2{,}5$ (L02-5-06).** Chỉ thưởng đầu khác Mát (1 thay vì 2). Kể lại được nhờ nhãn "sang: ½ Mát, ½ Nóng" trên hình.
- **$1+\frac12\cdot2+1{,}5(\frac14+\cdots)=2{,}75$ và Diễn giải $-0{,}75$ (L02-5-08).** Kể lại được. Trang không ghi rằng $-0{,}75=2{,}75-3{,}5$, nhưng thấy ngay.
- **$q_\pi(s,a)=\mathbb E_\pi[G_t\mid S_t=s,A_t=a]$ (L02-5-09).** (1) là hành động đầu bị ấn định. Hình hai nhánh cho $q=3{,}5=v(\mathrm M)$ vì đó là lựa chọn của $\pi_1$, và $q=2{,}75$ cho nhánh lệch. Kể lại được.

### Những chỗ cần sửa trước hết
1. L02-5-01: ví dụ không cho thấy chỗ mà so từng lần chạy không quyết được.
2. L02-5-07: thiếu lý do cần $q$ khi đã có $v$.
3. L02-5-05: nghĩa của (1) và (3), và lý do $v_\pi$ hữu hạn.
4. L02-5-04: lý do vị trí đứng yên ở ½–½; hình thiếu hàng $\gamma^k$.

---

## Đối chiếu với nhận xét lần trước

| Trang | Đề xuất trước | Trạng thái | Đánh giá |
|---|---|---|---|
| 5-01 | Hình trục số thay bảng | Một phần | Đã có trục số với "Nóng lâu ≈ 3", "Mát lâu ≈ 4" và đầu mút rỗng, vẽ tốt. Nhưng bảng vẫn giữ, nên hai thành phần nói cùng một ý và trang sát trần (~28/30 âm tiết). |
| 5-01 | Hàng luôn nhanh và dải chồng nhau "so từng lần chạy: không quyết được" | Chưa làm | Đây là phần mang lý do phải lấy trung bình, nên lỗ hổng D1 vẫn còn. |
| 5-01 | Câu dẫn "…; so cách lái cần một số" | Một phần | Đã rút thành "cần một số" và mất mất mục đích "so cách lái". |
| 5-01 | Ghi "mỗi bước sau: 1 hoặc 2" | Chưa làm | Không có lý do vì sao mọi lần chạy rơi vào [3, 4]. |
| 5-02 | Câu dẫn nối với tính Markov | Đã làm tốt | "Trạng thái đủ để dự báo, nên chính sách chọn theo trạng thái." |
| 5-02 | $\sum_a$ thay $\sum_{a\in\mathcal A(s)}$; thêm "cố định" | Đã làm | "Cố định" chưa nói rõ là "không đổi theo $t$". |
| 5-02 | Thêm dòng "$\pi$ ngẫu nhiên, Nóng" | Chưa làm | Hàng ngẫu nhiên vẫn lẻ và không được dùng về sau. |
| 5-03 | Câu dẫn "π và p cho xác suất mọi nhánh, …" | Đã làm đúng | Câu này nay mang lý do vì sao giá trị xác định. |
| 5-04 | Cột chồng Mát/Nóng theo $k$ | Đã làm tốt | Hình mạnh: ô Mát ở bước 2 viền xanh, ghi "¼ + ¼", nối với cây ở 5-03. Còn thiếu hàng $\gamma^k$. |
| 5-04 | Lưu ý nói rõ đổi chỗ kỳ vọng và tổng | Đã làm | Thiếu chữ "vô hạn", nên chưa thấy vì sao việc đổi chỗ cần điều kiện. |
| 5-04 | Câu quy trình chung | Không làm dạng chữ | Chấp nhận được vì hình đã có hàng vị trí và hàng thưởng trung bình. |
| 5-05 | Chú thích (1) "quỹ đạo theo π và p", (3) "bắt đầu ở s, mọi t" | Một phần | (3) thành "bắt đầu, mọi bước", vẫn mơ hồ. (1) không đổi. |
| 5-05 | Nêu $\lvert v_\pi\rvert\le20$ | Chưa làm | Kết quả "hữu hạn" ở bảng tổng kết vẫn chưa có trong mạch. |
| 5-05 | Rút gọn dòng Trực quan | Đã làm | |
| 5-06 | Nhãn "bước sau: ½ Mát, ½ Nóng" | Đã làm tốt | Nhãn "sang: ½ Mát, ½ Nóng" ở cả hai nút. |
| 5-06 | Viết lại Lưu ý | Đã làm | "cộng gọn nhờ thưởng trung bình không đổi; luôn nhanh: cộng từng bước." Hết hiểu nhầm "không tính được". |
| 5-07 | Câu dẫn "chậm một lần, rồi theo $\pi_1$" | Đã làm | Hết hiểu nhầm "đổi hẳn". Dòng cuối "nhánh chậm lệch một bước" hỗ trợ tốt. |
| 5-09 | Dùng lại hình hai nhánh, điền số | Đã làm tốt | Dấu "?" ở 5-07 được lấp bằng 2,75. Nhãn chưa ghi đối số $q(\mathrm M,\cdot)$. |
| 5-10 | Thẻ so ở cả Mát và Nóng | Đã làm | Số 2 ở Nóng chưa có đường tính. |
| 5-11 | Câu chuyển "Giá trị chỉ đo phần thưởng đã đặt." | Đã làm | Khớp câu mở đầu L02-6-01. Lời giải nay chỉ giải thích (A), bỏ (C). |

Tổng thể: 13/20 đề xuất đã làm (gần đủ hoặc đủ), 4 làm một phần, 3 chưa làm. Ba chỗ chưa làm hoặc làm dở (hàng luôn nhanh ở 5-01, chú thích và chặn ở 5-05, dòng Nóng ở 5-02) đều thuộc nhóm "lý do". Phần hình ảnh tiến bộ rõ nhất: 5-01, 5-04, 5-06 và 5-09.

---

## Đối chiếu trình tự NT-RL-14

| Điểm kiểm | Kết quả |
|---|---|
| Bài không có thuật toán chính | Đạt. Mạch chỉ có khái niệm và phép tính tay. |
| Mở đầu: bài toán, ví dụ chung, ứng dụng có nguồn | Đạt ở mạch 1 (L02-1-05 → L02-1-08: Szepesvári 2010, Gymnasium 1.4.0). Mạch 5 dùng đúng ví dụ xe đua. |
| Vấn đề → trực giác → ví dụ số → phát biểu → vận dụng → kiểm tra | Với $v$: 5-01 → 5-02/5-03 → 5-04 → 5-05 → 5-06, đủ khuôn. Với $q$: 5-07 → 5-08 → 5-09 → 5-10 → 5-11, đủ khuôn. **Lệch về chất lượng** ở hai trang vấn đề: 5-01 (ví dụ không bộc lộ chỗ cần trung bình) và 5-07 (không nêu vì sao $v$ chưa đủ). |
| Mỗi mạch một "Câu hỏi:" | Đạt (L02-5-11). |
| Bài tập tổng hợp có "Lời giải:" cuối mạch nội dung cuối | Không áp cho mạch 5. Mạch 6 có 02.21 kèm lời giải. |
| $v_\pi$, $q_\pi$ không qua Bellman | Đạt. 5-04, 5-06, 5-08 đều cộng chuỗi theo bước. Diễn giải ở 5-08 là hiệu trực tiếp. Lời giải 5-11 là một bước tới trạng thái kết thúc, không phải hệ thức giữa các giá trị. |

---

## Góp ý theo trang

Mạch vẫn có 12 trang. Mọi đề xuất dưới đây sửa trên trang cũ, không thêm trang.

### L02-5-01: Mạch dẫn dắt (D1), Ý đồ của mạch, Trực quan hóa
**Vấn đề:**
- Hình chỉ có luôn chậm (2) và $\pi_1$ ([3, 4]). Hai miền không chồng nhau, nên sinh viên kết luận được ngay mà không cần trung bình.
- Bảng nhắc lại đúng những gì hình đã có.
- Tên cách lái không thống nhất: bảng ghi "nhanh ở Mát, chậm ở Nóng", hình ghi "Mát nhanh, Nóng chậm".
- Tiêu đề "Hai cách lái từ Mát: một cách lái, nhiều lợi tức" tự mâu thuẫn khi đọc lướt.

**Đề xuất:**
- Bỏ bảng. Đưa dãy thưởng thành nhãn ngắn ở đầu mút trên hình.
- Mở rộng trục $G_0$ từ −4 tới 4, giữ ba hàng:
  - **luôn chậm**: một chấm đặc tại 2, nhãn "1, 1, 1, …".
  - **nhanh ở Mát, chậm ở Nóng**: đoạn [3, 4], hai đầu rỗng. Đầu trái ghi "2, 1, 1, …", đầu phải ghi "2, 2, 2, …". Dưới đoạn ghi "sau bước đầu: 1 hoặc 2".
  - **luôn nhanh** (hàng mới): các chấm rời tại −3; 0,5; 2,25; 3,125; … dồn về 4. Cỡ chấm tỉ lệ với xác suất ½, ¼, ⅛, 1/16. Chấm −3 ghi "2, −10".
  - Một dải tô mờ phủ đoạn từ 2 tới 4, ghi "từng lần chạy: lúc hơn, lúc kém".
- Câu dẫn: "Lợi tức đổi theo lần chạy; so cách lái cần một số."
- Tiêu đề: "Một cách lái, nhiều lợi tức".
- Khi bỏ bảng, số âm tiết giảm từ khoảng 28 xuống dưới 15. Hàng luôn nhanh còn cho Lưu ý ở 5-06 một chỗ dựa: sinh viên đã thấy xác suất còn chạy giảm dần theo bước.

### L02-5-02: Liên kết ví dụ–toán (tinh chỉnh)
- Thêm dòng "$\pi$ ngẫu nhiên, Nóng | 1 | 0" để bảng cho thấy một chính sách trọn vẹn.
- Trong định nghĩa đổi "phân phối cố định" thành "phân phối không đổi theo $t$". Cách viết này tránh đọc "cố định" thành "tất định", và khớp thẻ "chính sách cố định" ở L02-7-01.

### L02-5-04: Hiểu trực quan, Trực quan hóa
- Dưới hàng "thưởng trung bình" của hình, thêm hàng "trọng số $\gamma^k$: 1, ½, ¼, ⅛", căn cột như bảng ở 5-08. Khi đó hình mang đủ ba thừa số của phép tính, và hai trang 5-04, 5-08 có cùng bố cục.
- Giữa các cột $k=1,2,3$, vẽ mũi tên nhỏ ghi "từ Mát hay Nóng: ½–½". Nhãn này đưa lý do vị trí đứng yên về đúng trang đang dùng nó.
- Lưu ý: "Lưu ý: thưởng bị chặn, $\gamma<1$: $\lvert G_0\rvert\le20$, nên đổi được chỗ kỳ vọng và tổng vô hạn." Câu này lấp luôn ý "hữu hạn" còn thiếu ở 5-05. Trang có hình nên trần là 30, và sau khi thêm vẫn dưới trần.

### L02-5-05: Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh
- Chú thích: "(1) trung bình trên các nhánh $\pi\cdot p$ · (2) lợi tức · (3) xuất phát ở $s$, $t$ bất kỳ".
- Dòng cuối: "$v_{\pi_1}(\mathrm M)=3{,}5$; luôn chậm: $v_{\pi_{\mathrm{ch}}}(\mathrm M)=v_{\pi_{\mathrm{ch}}}(\mathrm N)=2$." Chỉ thêm một vế trong cùng công thức, không thêm âm tiết. Dòng này cho thẻ "Nóng 2,5 > 2" ở 5-10 một đường tính.
- Trang đang gần trần 40, nên giữ ý "hữu hạn" ở Lưu ý của 5-04 như trên, không thêm ở đây.

### L02-5-06: Liên kết ví dụ–toán (tinh chỉnh)
Câu dẫn: "Từ Nóng, chỉ thưởng đầu khác Mát: 1 thay vì 2." Cách viết này làm rõ "khác" là so với cái gì, và giải thích luôn vì sao $2{,}5=3{,}5-1$.

### L02-5-07: Mạch dẫn dắt (D3), Ý đồ của mạch
**Vấn đề:** "Kiểm tra lệch ở Mát" chưa nói vì sao cần kiểm tra. $v$ đã có, và phép so $\pi_1$ với luôn chậm (3,5 > 2) cũng đã có ở 5-05.

**Đề xuất:** câu dẫn "$v$ cho Mát một số; so nhanh với chậm: chậm một lần, rồi theo $\pi_1$."

Dòng cuối có thể đổi thành "Đổi hẳn sang chậm là luôn chậm (2), đổi cả các bước sau." Câu này cho thấy vì sao so cả chính sách khác với so một hành động. Số âm tiết tương đương dòng hiện tại.

### L02-5-08: tinh chỉnh
Nối Diễn giải: "… $=-0{,}75=2{,}75-3{,}5$." Sinh viên thấy ngay hiệu ở hai cột đầu chính là khoảng cách giữa hai giá trị.

### L02-5-09: Trực quan hóa, Liên kết ví dụ–toán (tinh chỉnh)
- Nhãn hình: "$q(\mathrm M,\mathrm{nh})=3{,}5=v(\mathrm M)$" và "$q(\mathrm M,\mathrm{ch})=2{,}75$", cùng cách ghi với thẻ "q(M, ch) = 2,75" ở 5-10.
- Chuyển chú thích "(1) hành động đầu ấn định" xuống ngay dưới ngoặc (1) của công thức. Hiện chú thích nằm dưới đoạn chữ bên trái, cách xa ngoặc.

### L02-5-11: tinh chỉnh
Lời giải: "(B), dự đoán: nhận −10, hết lượt. (A) là $v_{\pi_1}(\mathrm N)$, (C) là giá trị của Quá nhiệt." Phương án nhiễu (C) cần được giải thích như (A); bản trước đã có ý này.

---

## Điểm trừ "Mạch dẫn dắt"
- **D1 (L02-5-01):** trang vấn đề chưa bộc lộ chỗ so từng lần chạy thất bại, và "cần một số" thiếu mục đích "để so". Còn lại từ lần trước, đã giảm nhờ trục số.
- **D3 (L02-5-07):** chuyển từ $v$ sang $q$ thiếu lý do ($v$ chỉ cho mỗi trạng thái một số).

Đã gỡ từ lần trước: D2 (5-02 có lý do chọn theo trạng thái) và D4 (câu chuyển ở 5-11).

## Điểm tốt
- Cây hai bước (5-03), cột vị trí (5-04) và đồ thị có giá trị (5-06) nối liền nhau bằng màu và bằng nhãn "¼ + ¼", "½ Mát, ½ Nóng".
- Cặp hình 5-07 → 5-09, đi từ "?" tới "2,75", cho trang định nghĩa $q$ một hình mang số.
- Bảng hai hàng ở 5-08 có hai cột đầu tô vàng; Diễn giải chỉ đúng phần khác nhau.
- Mọi số đều có đường tính (trừ số 2 ở Nóng tại 5-10). Không dùng Bellman. Giới hạn "luôn nhanh: cộng từng bước" nêu đúng luật.

---

## Câu hỏi cho tác giả
1. Đẳng thức $v_\pi(s)=\sum_a\pi(a\mid s)\,q_\pi(s,a)$ không phải phương trình Bellman. Nó giải thích "$q(\mathrm M,\mathrm{nh})=v(\mathrm M)$" ở 5-09, và cho hàng chính sách ngẫu nhiên ở 5-02 một chỗ dùng. Tác giả xếp đẳng thức này vào Bài 02 hay Bài 03?
2. Có muốn nêu (không chứng minh) rằng xét chính sách chỉ dùng trạng thái là đủ khi trạng thái có tính Markov không? Nếu không, câu dẫn 5-02 giữ ở mức trực giác như hiện nay.
3. Giá trị của luôn nhanh ($v(\mathrm M)=-\tfrac23$, tính được bằng cách cộng từng bước) sẽ làm rõ Lưu ý ở 5-06. Nhưng một trang tính tay cho nó vượt trần 72 trang khi chưa có trang nào được gộp. Đề xuất ở trên chỉ đưa luôn nhanh vào hình 5-01, không thêm trang.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: kể lại được vấn đề và lộ trình từ mặt trang, nhưng lý do phải lấy trung bình (L02-5-01) và lý do cần $q$ (L02-5-07) vẫn phải đoán. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: cách tính theo bước kể được bằng lời nhờ cây và cột vị trí, nhưng lý do vị trí đứng yên ½–½ chỉ có ở L02-5-06, sau khi đã dùng ở L02-5-04. |
| Mạch dẫn dắt | 8 | Mốc 8: đủ khuôn vấn đề → ví dụ → phát biểu → vận dụng → kiểm tra cho cả $v$ và $q$, còn hai chỗ chuyển thiếu lý do (D1 L02-5-01, D3 L02-5-07). |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: 5-01, 5-04, 5-09 đã có hình mang ý chính, nhưng hình 5-01 chưa vẽ ra phép so thất bại và hình 5-04 thiếu hàng $\gamma^k$. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi công thức có dòng thay số, còn chú thích (1), (3) ở L02-5-05 chưa có nghĩa rõ và số 2 ở Nóng (L02-5-10) chưa có đường tính. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: tính xác định có lý do (câu dẫn L02-5-03), đổi chỗ kỳ vọng và tổng có điều kiện, nhưng "hữu hạn" ở bảng tổng kết chưa được nêu hay giải thích trong mạch. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: mỗi bước tính gắn với một tính chất (tích $\pi\cdot p$, đổi chỗ kỳ vọng và tổng, chuỗi hình học) và giới hạn đã nêu ở L02-5-06, còn bước "vị trí đứng yên" chưa gắn với tính chất ngay trang dùng nó. |
