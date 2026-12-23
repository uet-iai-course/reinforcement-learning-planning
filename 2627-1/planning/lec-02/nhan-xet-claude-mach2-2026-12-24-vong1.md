# Nhận xét của Claude CLI (thay Codex): mạch 2 "Mẫu chuyển và ranh giới tác tử–môi trường", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html` tại `7b542db` cộng thay đổi chưa commit; 8 trang (L02-2-00, L02-2-01, L02-2-02, L02-2-03, L02-2-04, L02-2-05, L02-2-06, L02-2-07).
- Điểm: Ý đồ của mạch 7,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Mẫu chuyển và ranh giới tác tử–môi trường" (mạch 2) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html#/2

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
Ảnh đính kèm là 8 trang của phần này, đúng thứ tự trình chiếu (L02-2-00, L02-2-01, L02-2-02, L02-2-03, L02-2-04, L02-2-05, L02-2-06, L02-2-07), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L02-2-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo góp ý — Bài 02, Mạch 2: Mẫu chuyển và ranh giới tác tử–môi trường (L02-2-00 … L02-2-07)

## Kể lại như sinh viên

*(Chỉ dựa vào 8 ảnh trang và những gì các mạch trước đã dạy: đồ thị xe đua M/N/Q ở L02-1-06, "Thấy: đèn báo" ở L02-1-05, hai cờ terminated/truncated ở L02-1-08, $G_t$ nhắc lại ở L02-1-02.)*

### 1. Ý đồ của phần này

Ở Bài 01, tic-tac-toe có cuối ván nên có thể chấm cả ván. Xe đua lái chậm mãi thì $G_0 = 1+1+\cdots$ không có cuối, nên tương tác phải được ghi theo từng bước. Mỗi bước gồm trạng thái, hành động, phần thưởng và trạng thái kế. Mạch đi từ một bước (L02-2-01, 2-02), sang câu hỏi ai giữ phần nào (2-03), rồi nối các bước thành quỹ đạo (2-04). Sau đó mạch xét cách quỹ đạo dừng: kết thúc hay cắt lượt (2-05), và phân loại bài toán thành theo lượt hay tiếp diễn (2-06).

Phần mặt trang không cho biết:
- **Vì sao phải phân loại theo lượt hay tiếp diễn.** Hệ quả "tiếp diễn thì tổng thưởng có thể vô hạn" không có trên L02-2-06. Không rút ra được từ trang chiếu (L02-2-06).
- **Câu cuối mạch "Quỹ đạo dài dần, chỉ giữ quan sát thì thiếu".** Cả mạch chỉ dùng $S_t$, chưa có trang nào nói người lái thấy gì, nên câu này không nối được với phần trước. Không rút ra được từ trang chiếu (L02-2-07).

### 2. Các "phương pháp" xuất hiện

Mạch không có thuật toán. Những gì có thể kể như một cách làm:

**(a) Ghi một bước thành mẫu chuyển (L02-2-01, 2-02)**
- *Ý tưởng:* gói những gì xảy ra trong một bước thành bộ bốn.
- *Cách làm:* ở thời điểm $t$, tác tử biết trạng thái và chọn hành động. Môi trường trả phần thưởng, rồi tung xác suất để ra trạng thái kế: Mát–nhanh cho thưởng 2, sang Nóng ½ hoặc ở lại Mát ½. Phần thưởng và trạng thái kế mang chỉ số $t+1$ vì chúng đến sau hành động.
- *Vì sao giải được vấn đề:* không cần chờ cuối ván, mỗi bước đã là một bản ghi đầy đủ.
- *Khác Bài 01:* Bài 01 chấm theo ván, ở đây ghi theo bước.

**(b) Vạch ranh giới tác tử–môi trường (L02-2-03)**
- *Ý tưởng:* thứ gì tác tử không sửa tùy ý được thì thuộc môi trường.
- *Cách làm:* người lái chỉ chọn chậm hay nhanh. Động cơ nằm trong xe nhưng người lái không đặt được nhiệt, nên động cơ thuộc môi trường. Luật thưởng người lái biết nhưng không sửa được, nên cũng thuộc môi trường.
- *Vì sao:* hình gợi ý rằng nếu sửa được luật thưởng thì tác tử sẽ tự nâng thưởng.
- Những chỗ không rút ra được từ trang chiếu (L02-2-03):
  - Nhãn "như CoastRunners": CoastRunners chỉ được giới thiệu ở mạch 6.
  - Nhãn "đồng hồ nhiệt" đứng riêng, không nối với ai. Mạch 1 nói người lái chỉ thấy **đèn báo**, nên không rõ đồng hồ này để làm gì.

**(c) Nối mẫu chuyển thành quỹ đạo và tính xác suất (L02-2-04)**
- *Cách làm:* trạng thái kế của bước này là trạng thái đầu của bước sau. Ví dụ M→N→M→N→Q dừng ở $T=4$. Với dãy hành động đã cho, nhân các xác suất ở cột cuối được 1/8.
- Phần không rút ra được từ trang chiếu (L02-2-04):
  - Vì sao được nhân các xác suất từng bước. Mặt trang không nói mỗi bước chỉ phụ thuộc trạng thái và hành động lúc đó.
  - Cột "xác suất (đồ thị)" cần mở lại đồ thị ở mạch 1, vì đồ thị không có trên trang.
  - Phải đoán thêm: dòng "Trạng thái kế thành trạng thái đầu" dễ đọc nhầm "trạng thái đầu" thành $S_0$.

**(d) Phân biệt kết thúc với cắt lượt, rồi đổi cắt lượt thành kết thúc (L02-2-05)**
- *Ý tưởng:* vào Q thì hết thưởng thật. Dừng vì giới hạn của chương trình thì thưởng sau đó vẫn còn, chỉ là chưa quan sát.
- *Cách làm:*
  - Gặp cờ terminated thì phần sau bằng 0.
  - Gặp cờ truncated thì không được coi là 0. Quy ước của Bài 01 coi đó là kết thúc, làm bỏ mất thưởng.
  - Nếu giới hạn thuộc chính bài toán, đưa số bước còn lại vào trạng thái, ví dụ (N, còn 0). Khi đó dừng trở thành kết thúc thật.
- Hình có ô "giới hạn thuộc bài", nhưng dòng Lưu ý không nêu điều kiện này. Sinh viên dễ hiểu là luôn làm được.

**(e) Phân loại theo lượt hay tiếp diễn (L02-2-06)**
- Theo lượt nghĩa là dưới mọi chính sách, lượt chắc chắn kết thúc. Tic-tac-toe theo lượt. Xe đua tiếp diễn vì lái chậm mãi thì không dừng.
- Sinh viên dễ vướng: xe đua có trạng thái kết thúc Q (vừa thấy ở 2-05) mà vẫn là tiếp diễn. Lời giải thích nằm ở chữ "mọi" trong định nghĩa, nhưng bảng chỉ có một ô "không" và không cho thấy chính sách nào dừng, chính sách nào không.

### 3. Các công thức

| Công thức | Kể lại thành phần | Chỗ thiếu |
|---|---|---|
| $G_0=1+1+\cdots$ (2-01) | Lợi tức từ bước 0. Mỗi bước lái chậm cho +1, và tổng không có số hạng cuối. | Không thiếu. |
| $(S_t, A_t, R_{t+1}, S_{t+1})$ (2-02) | (1) trạng thái lúc chọn, (2) hành động tác tử chọn, (3) thưởng môi trường trả, (4) trạng thái kế. Thay số: (M, nh, 2, N). | Không thiếu. |
| $S_0, A_0, R_1, S_1, \dots, S_T=\mathrm Q,\ T=4$ (2-04) | Dãy nối các mẫu chuyển. $T$ là bước vào trạng thái kết thúc, gắn với $G_t=\dots+R_T$ đã nhắc ở L02-1-02. | Không thiếu. |
| $\tfrac12\cdot\tfrac12\cdot\tfrac12\cdot1=\tfrac18$ (2-04) | Mỗi thừa số là xác suất chuyển của một dòng trong bảng. | Lý do được nhân và điều kiện ($S_0=\mathrm M$, dãy hành động cố định): không rút ra được từ trang chiếu (L02-2-04). |

---

## Kiểm trình tự NT-RL-14 cho bài khái niệm

| Điểm kiểm | Kết quả | Ghi chú |
|---|---|---|
| Bài không có thuật toán chính | ✓ | Mạch 2 không có listing. Mạch 3–6 cũng không. |
| Mạch mở đầu nêu bài toán, ví dụ chung (xe đua), ứng dụng có nguồn | ✓ | L02-1-05, 1-06; tồn kho (Szepesvári 2010) ở 1-07; Gymnasium 1.4.0 ở 1-08. |
| Mạch khái niệm đi vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | **Lệch một phần** | Xem 5 điểm trừ của "Mạch dẫn dắt" bên dưới. |
| Mỗi mạch nội dung có một "Câu hỏi:" | ✓ | L02-2-07. |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | ✓ | L02-6-12, 6-13. |
| $v_\pi$, $q_\pi$ tính không qua phương trình Bellman | ✓ | L02-5-04, 5-06 và 5-08 cộng thưởng trung bình nhân trọng số. Hệ thức ở 4-06 là của lợi tức, không phải Bellman. Bài 03 chỉ được nhắc ở trang Tài liệu. |

**Các chỗ lệch trình tự trong mạch 2 (điểm trừ "Mạch dẫn dắt"):**

1. **L02-2-03 chen giữa mẫu chuyển (2-02) và quỹ đạo (2-04).**
   - Câu đầu 2-04 "Trạng thái kế thành trạng thái đầu" nối trực tiếp với 2-02, nhưng giữa hai trang lại là trang ranh giới.
   - Ranh giới thực ra trả lời câu hỏi mà hình 2-01 vừa đặt ra: ai chọn, ai trả.
   - Chuỗi 2-04 → 2-05 thì liền mạch, vì quỹ đạo dừng ở Q dẫn thẳng sang chuyện dừng.
2. **Khái niệm ranh giới (L02-2-03) thiếu vấn đề, ví dụ có số và kiểm tra.**
   - Trang mở bằng phát biểu ngay ("Tác tử chọn $A_t$, môi trường trả phần còn lại"), không nêu tình huống gây khó, ví dụ "động cơ nằm trong xe".
   - Không có con số nào gắn với ranh giới.
   - Câu hỏi 2-07 chỉ kiểm phần kết thúc/cắt lượt.
3. **"Trực quan." đặt sau "Định nghĩa." và ví dụ ở L02-2-02.** Ngoài ra câu này nói về thứ tự thời gian, chưa phải trực giác vì sao cần một bộ bốn.
4. **L02-2-06 thiếu bước vận dụng.** Không nêu hệ quả của việc phân loại (tiếp diễn thì tổng có thể vô hạn), nên sinh viên không thấy trang này phục vụ câu hỏi trung tâm "mỗi cách hành động có một giá trị xác định".
5. **Chuyển ra khỏi mạch đột ngột ở L02-2-07.** "Chỉ giữ quan sát thì thiếu" dùng chữ "quan sát", trong khi cả mạch dùng $S_t$ và hình 2-01 vẽ người lái nhận $S_{t+1}=$ Nóng, tức là như thấy được mức nhiệt. Mạch chưa nêu giả thiết "tạm coi người lái thấy trạng thái", nên câu bắc cầu không có chỗ dựa.

---

## Góp ý theo trang

### L02-2-00 (tiêu đề mạch)
Đúng luật NT-RL-18: có số mạch, tên mạch và 5 cụm từ khóa. Không góp ý.

### L02-2-01 — Một bước tương tác
**Điểm tốt:**
- Hình đủ thành phần.
- Thân mũi tên chung ghi $R_{t+1}=2$ rồi tách hai nhánh ½, cho thấy thưởng không phụ thuộc nhánh.
- Trục thời gian giải thích vì sao chỉ số là $t+1$.

**Vấn đề:** hình cho người lái nhận $S_{t+1}$ = Nóng, tức là như thấy được mức nhiệt. Mạch 1 thì ghi "Thấy: đèn báo". Mâu thuẫn này về sau làm câu cuối của 2-07 rơi vào khoảng trống.

**Đề xuất:** cách sửa đặt ở hình L02-2-03 (mục dưới), không thêm chữ vào trang này vì trang đã khoảng 23/30 âm tiết.

### L02-2-02 — Mẫu chuyển
**Vấn đề:** trang thuần chữ. Ý "biết gì lúc chọn" chỉ nằm trong một dòng Trực quan.

**Đề xuất:** vẽ hai ngoặc dưới bộ bốn, dùng cùng màu với trục thời gian của 2-01:
- ngoặc trái ôm $S_t, A_t$, nhãn "lúc $t$: tác tử biết, chọn";
- ngoặc phải ôm $R_{t+1}, S_{t+1}$, nhãn "lúc $t+1$: môi trường trả".

Khi đó dòng "Trực quan." có thể bỏ, vì hình đã mang ý đó, và số âm tiết giảm. Nếu giữ dòng này thì đặt trước Định nghĩa.

### L02-2-03 — Ranh giới tác tử–môi trường
Trang đang khoảng 27–30/30 âm tiết, nên mọi đề xuất dưới đây là đổi nhãn, không thêm dòng.

- **Nhãn "như CoastRunners":** tham chiếu tới mạch 6, sinh viên chưa biết. Đổi thành "thưởng không còn đo việc lái".
- **Nhãn "đồng hồ nhiệt":** đứng riêng và mâu thuẫn với "đèn báo" ở mạch 1. Đổi thành ô "đèn báo / mức nhiệt" có mũi tên "thấy" tới người lái, kèm nhãn nhỏ "tạm giả thiết: thấy mức nhiệt". Như vậy 2-07 có chỗ để nói "bỏ giả thiết này thì thiếu".
- **Mũi tên "đặt nhiệt: không":** thêm số từ ví dụ chung để có ví dụ có số: "Mát–nhanh: sang Nóng ½, môi trường quyết".
- **Câu mở trang:** đổi thành một câu nêu vấn đề, không dùng câu hỏi tu từ, ví dụ "Động cơ nằm trong xe, nhưng người lái không đặt được nhiệt." Câu "Tác tử chọn $A_t$, môi trường trả phần còn lại" chuyển xuống thành nhãn hình.

### L02-2-04 — Ví dụ: một quỹ đạo
- **Bảng không cho thấy việc nối các bước.** Vẽ mũi tên chéo từ ô $S_{t+1}$ của mỗi dòng xuống ô $S_t$ của dòng sau. Thay câu mở trang bằng "$S_{t+1}$ của dòng này là $S_t$ của dòng sau".
- **Tiêu đề cột "xác suất (đồ thị)":** đổi thành "xác suất chuyển". Thêm một đồ thị xe đua thu nhỏ bên phải, tô bốn cạnh đã dùng và đánh số 0–3 trên cạnh. Sinh viên thấy ngay số ½, ½, ½, 1 lấy từ đâu.
  - Thêm hình thì trang chịu trần 30. Bù bằng cách rút gọn câu mở trang (mục trên) và dòng quỹ đạo.
- **Dòng ⟨bấm 5⟩ thiếu lý do của phép nhân.** Viết lại khoảng cùng độ dài: "Từ $S_0=\mathrm M$, mỗi bước đọc xác suất theo $(S_t,A_t)$ trên đồ thị, nhân lại: $\tfrac18$."
- **Số phần tử mới:** trang có cả "quỹ đạo" lẫn "xác suất quỹ đạo", dễ vượt luật ≤ 1 phần tử mới. Phép nhân được trình bày như đọc đồ thị, không tách thành định nghĩa (L02-5-03 sẽ chính thức hóa), là cách giữ nó ở mức vận dụng.

### L02-2-05 — Kết thúc và cắt lượt
**Điểm tốt:** hình hai dòng rất tốt. Có nét đứt "thưởng vẫn có, chưa quan sát", và dấu ✗ đánh vào quy ước của Bài 01.

**Vấn đề và đề xuất:**
- **Lưu ý thiếu điều kiện.** Hình có ô "giới hạn thuộc bài", nhưng chữ thì không. Viết lại: "Lưu ý: giới hạn thuộc bài thì đưa số bước còn lại vào trạng thái: cắt lượt thành kết thúc." Câu này thêm khoảng 4 âm tiết; bù bằng cách bỏ nhãn "số dưới nút: bước", vì số dưới nút đã là $t$ rõ ràng.
- **Phép đổi trạng thái là phần tử mới thứ hai của trang.** Hình đã mang trọn ý này qua dòng dưới cùng, nên có thể rút dòng Lưu ý thành nhãn hình để trang chỉ còn một định nghĩa.

### L02-2-06 — Nhiệm vụ theo lượt và tiếp diễn
**Vấn đề:**
- Bảng hai dòng có/không không thể hiện chữ "mọi chính sách", là ý quyết định của định nghĩa.
- Trang thiếu hệ quả, tức thiếu bước vận dụng.

**Đề xuất hình** (thay bảng), ba dải quỹ đạo từ Mát:
- *luôn nhanh:* M → (M hoặc N) → … → Q, ghi "dừng chắc chắn";
- *luôn chậm:* M → M → M → …, thưởng +1 mỗi bước, ghi "chạy mãi";
- *chậm ở Nóng:* M ⇄ N …, ghi "chạy mãi".

Ngoặc bên phải ghi "không phải mọi chính sách dừng → tiếp diễn". Một dòng đối chứng: "Tic-tac-toe: mọi cách chơi dừng trong ≤ 9 nước → theo lượt".

**Chữ:** gộp "Còn lại là tiếp diễn" vào cùng câu Định nghĩa. Bỏ dòng mở "Luôn chậm thì không dừng" vì hình đã nói. Thêm "Ý nghĩa: tiếp diễn thì tổng thưởng có thể vô hạn, như $1+1+\cdots$." Dòng này nối lại 2-01 và mở sang lợi tức chiết khấu. Ước lượng khoảng 28–30 âm tiết, vừa trần trang có hình.

### L02-2-07 — Câu hỏi: kết thúc hay cắt lượt
- **Phương án (C) dễ gây tranh cãi.** Mạch 1 (L02-1-08) đã dạy hai cờ của Gymnasium. Với TimeLimit, khi số bước chạm giới hạn thì cờ truncated được bật bất kể môi trường có kết thúc ở cùng bước hay không. Ở đây $S_{100}=\mathrm Q$ đúng vào bước 100, nên cả hai cờ có thể cùng bật, và người đọc kỹ sẽ chọn (C).
  - **Đề xuất:** viết lại lời giải là "(A): $S_{100}=\mathrm Q$ là kết thúc; cờ truncated có cùng bật cũng vậy, thưởng sau Q bằng 0". Hoặc đổi đề thành "giá trị sau bước 100 lấy bằng 0 hay không?" để kiểm đúng hệ quả.
- **Câu bắc cầu cuối trang.** Sau khi 2-03 đã nêu "tạm giả thiết: thấy mức nhiệt", câu này có thể viết lại là "Bỏ giả thiết thấy mức nhiệt: chỉ có đèn và quỹ đạo dài dần."
- **Hình (tùy chọn):** dùng lại dải "cắt lượt" của 2-05 với N ở bước 99, mũi tên nhanh sang Q ở bước 100 và vạch giới hạn tại 100. Câu hỏi khi đó đọc được bằng hình.

---

## Đề xuất tổng thể

**Thứ tự mới, không thêm trang:** 2-00 → 2-01 → **2-03** → 2-02 → 2-04 → 2-05 → 2-06 → 2-07.
- Hình tương tác (ai chọn, ai trả) đi thẳng tới ranh giới (vì sao động cơ và luật thưởng thuộc môi trường).
- Sau đó mới đóng gói thành bộ bốn, nối thành quỹ đạo, xét quỹ đạo dừng ở Q, rồi phân loại bài toán.

**Ngân sách trang:** cả bài đang có 71/72 trang. Mọi đề xuất ở trên đều là đổi nhãn, đổi hình hoặc rút chữ, không cần trang mới.

## Câu hỏi cho tác giả

1. **Kiểm tra riêng cho khái niệm ranh giới.** Trình tự đòi mỗi khái niệm có bước "kiểm tra", nhưng luật học phần chỉ định một "Câu hỏi:" cho mỗi mạch. Thêm câu hỏi thứ hai cho ranh giới sẽ đi ngược luật này. Phần trừ do thiếu kiểm tra ranh giới vì vậy không tính vào điểm. Tác giả có muốn gộp ranh giới vào câu hỏi duy nhất ở 2-07 không, ví dụ thêm vế "giới hạn 100 bước do tác tử hay môi trường đặt"?

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 7,5 | Giữa mốc 7 và 8: thấy vì sao cần ghi từng bước (2-01), nhưng không thấy vì sao cần ranh giới và phân loại theo lượt/tiếp diễn (2-03, 2-06), và câu cuối 2-07 cần kiến thức ngoài trang. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: cách đặc tả (mẫu chuyển, ranh giới, dừng) kể lại được bằng lời, nhưng bước tính xác suất quỹ đạo ở 2-04 chỉ có phép nhân, không có lý do. |
| Mạch dẫn dắt | 7 | Mốc 7: các trang đúng, nhưng 2-03 chen giữa mẫu chuyển và quỹ đạo, 2-06 thiếu hệ quả, và chuyển ra ở 2-07 đột ngột. |
| Trực quan hóa | 8 | Mốc 8: hình 2-01, 2-03, 2-05 mang ý chính, nhưng 2-02 và 2-06 còn viết bằng chữ, bảng 2-04 không vẽ việc nối các bước, và nhãn 2-03 có chỗ khó hiểu. |
| Liên kết ví dụ–toán | 8 | Mốc 8: bộ bốn và quỹ đạo đều có dòng thay số từ xe đua, còn các thừa số của $\tfrac18$ phải đọc đồ thị ở mạch khác và không có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: ranh giới và cắt lượt có cả trực giác lẫn lý do trên hình, còn phép nhân xác suất ở 2-04 thiếu lý do. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: kết thúc/cắt lượt gắn đúng với cờ terminated/truncated và cách đổi trạng thái, nhưng câu hỏi 2-07 chưa tính đến trường hợp hai cờ cùng bật. |
