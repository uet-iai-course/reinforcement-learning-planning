# Nhận xét của Claude CLI (thay Codex): mạch 2 "Mẫu chuyển và ranh giới tác tử–môi trường", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html` tại `7b542db` cộng thay đổi chưa commit; 8 trang (L02-2-00, L02-2-01, L02-2-02, L02-2-03, L02-2-04, L02-2-05, L02-2-06, L02-2-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach2-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 7,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,57).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Mẫu chuyển và ranh giới tác tử–môi trường" (mạch 2) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html#/2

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
# Báo cáo nhận xét bản sau chỉnh sửa: Bài 02, Mạch 2 "Mẫu chuyển và ranh giới tác tử–môi trường" (L02-2-00 … L02-2-07)

## Kể lại như sinh viên

*Chỉ dựa vào 8 ảnh trang và những gì các mạch trước đã dạy: đồ thị xe đua M/N/Q ở L02-1-06; "Thấy: đèn báo" và "Dừng"; câu hỏi "luôn chậm chạy mãi" ở L02-1-10; hai cờ terminated/truncated ở L02-1-08.*

### 1. Ý đồ của phần này

Mạch 1 cho thấy xe đua lái chậm mãi thì tổng $1+1+\cdots$ không dừng và không có cuối ván để chấm. Vì vậy tương tác phải được ghi theo từng bước: tác tử chọn hành động, môi trường trả phần thưởng và trạng thái kế. Mạch đi theo các chặng sau:

- một bước (L02-2-01);
- gói bước đó thành bộ bốn gọi là mẫu chuyển (2-02);
- vạch chỗ nào thuộc tác tử, chỗ nào thuộc môi trường (2-03);
- nối các bước thành quỹ đạo (2-04);
- phân biệt hai cách quỹ đạo dừng (kết thúc, cắt lượt) ở 2-05;
- xếp bài toán vào loại theo lượt hay tiếp diễn (2-06). Tiếp diễn thì tổng có thể vô hạn, đây là vấn đề để lại cho các mạch sau.

Chỗ không kể lại được:
- **Câu cuối "Chỉ thấy đèn: quan sát cuối không đủ."** Không rõ "không đủ" để làm gì. Câu này còn đi ngược câu hỏi vừa giải: ở bước 100 xe vào Q, đèn sáng, nên quan sát cuối *đủ* để biết lượt đã kết thúc. **Không rút ra được từ trang chiếu (L02-2-07).**

### 2. Các "phương pháp" (bài khái niệm, chấm theo cách đặc tả bài toán)

**(a) Ghi một bước thành mẫu chuyển (2-01, 2-02)**
- *Ý tưởng:* mỗi bước là một bản ghi gồm trạng thái, hành động, phần thưởng và trạng thái kế.
- *Cách làm:* ở thời điểm $t$, tác tử biết trạng thái (Mát) và chọn nhanh. Môi trường trả thưởng 2, rồi đưa xe sang Nóng hoặc giữ ở Mát, mỗi bên ½. Thưởng và trạng thái kế mang chỉ số $t+1$ vì chúng đến sau hành động. Ngoặc dưới bốn ô ở 2-02 chia rõ: "t: tác tử biết, chọn" và "t+1: môi trường trả".
- *Vì sao giải được vấn đề:* không cần chờ cuối ván, mỗi bước đã đủ để ghi.
- *Khác trước:* tic-tac-toe chấm theo ván, ở đây ghi theo bước.

**(b) Vạch ranh giới (2-03)**
- *Ý tưởng:* thứ gì tác tử không sửa tùy ý được thì thuộc môi trường.
- *Cách làm:* động cơ nằm trong xe nhưng người lái không đặt được nhiệt, nên động cơ thuộc môi trường. Luật thưởng (+1, +2, −10) người lái biết nhưng không sửa được, nên cũng thuộc môi trường.
- *Lý do:* nếu sửa được luật thưởng, tác tử sẽ tự nâng thưởng, và thưởng không còn đo việc lái.
- Chỗ phải đoán: dòng "giả thiết: thấy mức nhiệt" ở góc khung Xe. Mặt trang không nói vì sao phải đặt giả thiết này ở đây, chỉ đến 2-07 mới hiểu phần nào. Đây là chỗ phải đoán, chưa phải lỗ hổng.
- "Nóng theo cách lái" dưới ô động cơ cho thấy hành động có ảnh hưởng, nhưng không có số nào cho thấy môi trường quyết định.

**(c) Nối mẫu chuyển thành quỹ đạo (2-04)**
- Bảng bốn dòng và đồ thị nhỏ có số tròn 0–3 trên cạnh cho thấy trạng thái kế của bước này là trạng thái đầu của bước sau: M→N→M→N→Q, nên $T=4$.
- Biết dãy hành động thì nhân các xác suất ở cột cuối: ½·½·½·1 = 1/8.
- **Vì sao được nhân, và 1/8 là xác suất của biến cố nào** (dãy trạng thái này, khi biết $S_0=\mathrm M$ và dãy hành động): **không rút ra được từ trang chiếu (L02-2-04).** Sinh viên đoán được "nhân như tung xu liên tiếp", nhưng trang không nói mỗi cạnh được tung riêng.

**(d) Kết thúc và cắt lượt (2-05)**
- Vào Q thì lượt kết thúc và hết thưởng (cờ terminated).
- Chương trình dừng ở $t=100$ khi xe còn ở N là cắt lượt (cờ truncated). Sau vạch dừng thưởng vẫn còn, chỉ là chưa quan sát. Quy ước của Bài 01 coi bước này là kết thúc nên bỏ mất thưởng (dấu ✗).
- Nếu giới hạn thuộc bài thì thêm số bước còn lại vào trạng thái, ví dụ (N, còn 0), và lúc đó dừng là kết thúc thật.
- **Khi nào giới hạn "thuộc bài", khi nào là "của chương trình":** trang không có ví dụ nào cho trường hợp thuộc bài. **Không rút ra được từ trang chiếu (L02-2-05).**

**(e) Theo lượt hay tiếp diễn (2-06)**
- Theo lượt nghĩa là dưới mọi chính sách, lượt chắc chắn kết thúc.
- Hình có ba dải. Luôn nhanh thì chắc chắn dừng ở Q. Luôn chậm thì chạy mãi. Chậm ở Nóng cũng chạy mãi. Vì có chính sách không dừng, xe đua là tiếp diễn.
- Tic-tac-toe dừng sau tối đa 9 nước với mọi cách chơi, nên là theo lượt.
- Tiếp diễn thì tổng có thể vô hạn (dải luôn chậm, +1 mỗi bước).
- Chỗ dễ vướng (xe có Q mà vẫn là tiếp diễn) nay kể lại được nhờ hình.

### 3. Các công thức

| Công thức | Kể lại từng thành phần | Chỗ thiếu |
|---|---|---|
| $1+1+\cdots$ (2-01) | Thưởng +1 mỗi bước khi lái chậm. Tổng không có số hạng cuối. | Không thiếu. |
| $(S_t,A_t,R_{t+1},S_{t+1})$ (2-02) | (1) trạng thái tác tử biết lúc chọn; (2) hành động tác tử chọn; (3) thưởng môi trường trả; (4) trạng thái kế. Thay số: (M, nh, 2, N). Ngoặc chia "tác tử biết, chọn" và "môi trường trả". | Không thiếu. |
| $S_0,A_0,R_1,S_1,\dots,S_T=\mathrm Q,\ T=4$ (2-04) | Dãy mẫu chuyển nối tiếp. $T$ là bước xe vào Q (dòng $t=3$ có $S_{t+1}=\mathrm Q$). | Công thức viết $S_T=\mathrm Q$ như thể quỹ đạo nào cũng dừng, trong khi 2-01 vừa nói luôn chậm thì không dừng. Đây là tinh chỉnh. |
| $\tfrac12\cdot\tfrac12\cdot\tfrac12\cdot1=\tfrac18$ (2-04) | Mỗi thừa số là xác suất của cạnh có số tròn $t$ trên đồ thị cùng trang. | Lý do được nhân và biến cố mà 1/8 đo: không rút ra được từ trang chiếu (L02-2-04). |

---

## Các đề xuất lần trước: đã làm gì, làm tốt đến đâu

| # | Đề xuất lần trước | Trạng thái | Nhận xét |
|---|---|---|---|
| 1 | 2-02: ngoặc dưới bộ bốn, "t: tác tử biết, chọn" / "t+1: môi trường trả" | **Đã làm, tốt** | Có thêm bốn ô với giá trị (M, nh, 2, N), ô thưởng tô cùng màu với $R$. Ý "biết gì lúc chọn" nay nằm trên hình. |
| 2 | 2-02: chuyển "Trực quan." lên trước Định nghĩa | **Đã làm** | Nội dung vẫn chỉ nói thứ tự thời gian. Chấp nhận được, vì ngoặc của hình đã mang ý này. |
| 3 | 2-03: bỏ "như CoastRunners" | **Đã làm** | Nay là "thưởng không đo việc lái". Mất chữ "còn" nên câu đọc như một khẳng định chung. Nên viết "thưởng không còn đo việc lái". |
| 4 | 2-03: thay "đồng hồ nhiệt" bằng ô quan sát, mũi tên "thấy", giả thiết thấy mức nhiệt | **Đã làm** | Ô "đèn báo, mức nhiệt" có mũi tên "thấy", và giả thiết đã ghi trên hình. Nhãn giả thiết đặt xa mũi tên "thấy" (xem góp ý dưới). |
| 5 | 2-03: câu mở nêu vấn đề | **Đã làm, tốt** | "Động cơ trong xe, nhưng người lái không đặt nhiệt được." |
| 6 | 2-03: thêm số từ ví dụ cho mũi tên "đặt nhiệt: không" | **Chưa làm** | Chỉ có "nóng theo cách lái", không có số. |
| 7 | 2-04: vẽ việc nối các dòng, đổi câu mở | **Làm theo cách khác, đạt mục đích** | Câu mở dễ hiểu nhầm đã bỏ. Việc nối được đồ thị có số tròn 0–3 mang, tốt hơn mũi tên chéo trong bảng. |
| 8 | 2-04: cột "xác suất chuyển" và đồ thị nhỏ đánh số | **Đã làm, tốt** | Đọc được ½, ½, ½, 1 ngay trên trang. |
| 9 | 2-04: dòng ⟨bấm 5⟩ nêu lý do của phép nhân | **Một phần** | Có điều kiện "Biết dãy hành động". Thiếu $S_0=\mathrm M$ và lý do vì sao được nhân. |
| 10 | 2-05: Lưu ý nêu điều kiện "giới hạn thuộc bài" | **Đã làm** | Điều kiện có trên trang nhưng chưa có ví dụ (xem góp ý dưới). |
| 11 | 2-05: rút Lưu ý thành nhãn hình | Không làm | Lựa chọn hợp lệ. Trang vẫn dưới trần. |
| 12 | 2-06: thay bảng bằng ba dải quỹ đạo và dòng đối chứng Tic-tac-toe | **Đã làm, rất tốt** | Chữ "mọi chính sách" nay nhìn thấy được trên hình. |
| 13 | 2-06: thêm hệ quả "tổng có thể vô hạn" | **Đã làm** | "Tiếp diễn: tổng có thể vô hạn." |
| 14 | 2-07: xử lý phương án (C) khi hai cờ cùng bật | **Một phần** | Lời giải có lý do "$S_{100}=\mathrm Q$ đã kết thúc", nhưng chưa nói vì sao (C) sai. |
| 15 | 2-07: câu bắc cầu sang tính Markov | **Đã đổi, chưa đạt** | Câu mới mơ hồ và ngược với câu hỏi vừa giải (xem mục 1). |
| 16 | Đổi thứ tự: 2-03 lên trước 2-02 | **Chưa làm** | Xem mục Mạch dẫn dắt. |

Tóm lại, các đề xuất về hình được làm kỹ: 2-02, 2-04 và 2-06 nay mang ý chính bằng hình. Phần chưa xong nằm ở thứ tự trang và ở hai câu chữ then chốt: lý do phép nhân ở 2-04 và câu bắc cầu ở 2-07.

---

## Kiểm trình tự NT-RL-14 cho bài khái niệm

| Điểm kiểm | Kết quả | Ghi chú |
|---|---|---|
| Bài không có thuật toán chính | ✓ | Không có listing trong cả bài. |
| Mạch mở đầu nêu bài toán, ví dụ chung, ứng dụng có nguồn | ✓ | L02-1-05, 1-06 (xe đua), 1-07 (Szepesvári 2010), 1-08 (Gymnasium 1.4.0). |
| Mạch khái niệm đi vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | **Lệch một phần** | Mẫu chuyển và cắt lượt đủ chuỗi. Ranh giới thiếu ví dụ có số, vận dụng và kiểm tra. Theo lượt/tiếp diễn mở bằng phát biểu, không có vấn đề. Chi tiết ở các điểm trừ dưới đây. |
| Mỗi mạch nội dung có một "Câu hỏi:" | ✓ | L02-2-07. |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | ✓ | L02-6-12, 6-13. |
| $v_\pi$, $q_\pi$ tính không qua phương trình Bellman | ✓ | L02-5-04, 5-06, 5-08 cộng thưởng trung bình có trọng số. Bài 03 chỉ được nhắc ở trang Tài liệu. |

**Các chỗ lệch trình tự (điểm trừ "Mạch dẫn dắt")**

1. **L02-2-03 vẫn chen giữa mẫu chuyển (2-02) và quỹ đạo (2-04).**
   - 2-04 mở bằng "Quỹ đạo: dãy mẫu chuyển nối tiếp", tức nối thẳng với 2-02. Trang ranh giới chen giữa làm đứt mạch.
   - Ranh giới trả lời câu hỏi mà hình 2-01 đặt ra (ai chọn, ai trả), nên chỗ tự nhiên của nó là ngay sau 2-01.
2. **Từ L02-2-05 sang 2-06 thiếu lý do, và 2-06 mở bằng "Định nghĩa."**
   - Trang không nêu vấn đề nào trước định nghĩa.
   - Vấn đề thật đã có sẵn trong mạch: quỹ đạo mẫu vào Q, nhưng luôn chậm thì không bao giờ vào Q.
3. **Mở trang L02-2-05 yếu.** "Xe vào Q: dừng." không nói vì sao cần phân biệt hai cách dừng. Lý do (thưởng sau đó hết hay còn) chỉ nằm trên hình.
4. **Ranh giới (L02-2-03) chưa đủ chuỗi.**
   - Không có ví dụ có số cho phần môi trường quyết định.
   - Không có bước vận dụng ở các trang sau. Chỗ vận dụng tự nhiên là bộ đếm bước ở 2-05: giới hạn thuộc bài thì môi trường giữ bộ đếm, nên phải đưa nó vào trạng thái.
   - Phần kiểm tra ghi riêng ở mục Câu hỏi cho tác giả.
5. **Câu bắc cầu L02-2-07 chuyển ra khỏi mạch đột ngột.** Xem mục 1 ở phần Kể lại.

---

## Góp ý theo trang

### L02-2-00 (tiêu đề mạch)
Đúng NT-RL-18. Nếu đổi thứ tự như ở mục Đề xuất tổng thể thì đổi theo thứ tự cụm từ khóa: "ranh giới · mẫu chuyển · quỹ đạo · theo lượt và tiếp diễn · kết thúc và cắt lượt".

### L02-2-01 — Một bước tương tác
- **Điểm tốt:** thân mũi tên chung ghi $R_{t+1}=2$ rồi mới tách hai nhánh ½, và trục thời gian giải thích chỉ số $t+1$.
- **Tinh chỉnh (Trực quan hóa):** trang này dùng nét đứt xám cho nhánh khác (Mát, ½). Ở 2-04 và 2-06, nét đứt lại nghĩa là "nhanh". Nên đổi nhánh "Mát, ½" sang nét liền mờ để nét đứt chỉ còn một nghĩa trong cả mạch.
- Trang đang ở khoảng 30/30 âm tiết, không thêm chữ.

### L02-2-02 — Mẫu chuyển
- Hình đã tốt.
- **Tinh chỉnh:** đổi nhãn "bước đầu của xe" thành "t = 0 của quỹ đạo mẫu", để sinh viên nhận ra đây chính là dòng đầu của bảng 2-04.

### L02-2-03 — Ranh giới tác tử–môi trường
- **Thiếu ví dụ có số (Liên kết ví dụ–toán).** Đổi nhãn "nóng theo cách lái" dưới ô động cơ thành "nhanh ở Mát: Nóng ½". Nhãn này 5 âm tiết nên không tính vào số đếm. Nó nối lại số ½ của 2-01 và cho thấy hành động có ảnh hưởng nhưng môi trường tung kết quả.
- **Nhãn "giả thiết: thấy mức nhiệt" đặt sai chỗ (Trực quan hóa).** Hiện nó nằm cạnh chữ "ranh giới" ở góc khung Xe, dễ đọc như một phần của ranh giới. Nên chuyển xuống sát mũi tên "thấy", ví dụ "thấy (giả thiết: mức nhiệt)". Khi đó hình tách rõ hai ý: biết hay thấy được không làm một thứ thành của tác tử, chỉ quyền sửa mới làm được.
- **"thưởng không đo việc lái"** đổi thành "thưởng không còn đo việc lái", để rõ đây là hệ quả của nhánh "nếu sửa được".

### L02-2-04 — Ví dụ: một quỹ đạo
- **Lý do của phép nhân (Cân bằng trực giác–chứng minh; Liên kết ví dụ–toán).** Viết lại dòng ⟨bấm 5⟩:
  > "Từ M, biết dãy hành động: mỗi bước tung riêng theo cạnh, nhân lại: $\tfrac12\cdot\tfrac12\cdot\tfrac12\cdot1=\tfrac18$."

  Dòng mới thêm khoảng 6 âm tiết, trang lên khoảng 26/30. Cách viết này giữ phép nhân ở mức đọc đồ thị, không giới thiệu tính Markov trước mạch 3.
- **Tinh chỉnh:** trong công thức quỹ đạo, "$S_T=\mathrm Q,\ T=4$" là của quỹ đạo mẫu. Có thể thêm nhãn nhỏ trên đồ thị cạnh Q: "T = 4: vào Q". Nhãn này cũng chuẩn bị cho 2-05.

### L02-2-05 — Kết thúc và cắt lượt
- **"Giới hạn thuộc bài" chưa có ví dụ (Hiểu trực quan; Từ lý thuyết đến thuật toán).** Thay cụm này bằng một trường hợp cụ thể của xe đua:
  - nhãn hình: "đua đúng 100 bước";
  - ô trạng thái: "(N, còn 0 bước)" thay cho "(N, còn 0)";
  - Lưu ý: "Lưu ý: đua đúng 100 bước thì thêm bước còn lại vào trạng thái: thành kết thúc."

  Số âm tiết gần như giữ nguyên. Sinh viên sẽ thấy hai tình huống khác nhau: cuộc đua có luật 100 bước, và chương trình chỉ chạy thử 100 bước.
- **Quy ước nét (Trực quan hóa).** Dòng "Kết thúc" vẽ mọi cạnh nét liền, kể cả ba cạnh nhanh, trong khi trang kế ghi "nét liền: chậm". Nên vẽ cạnh nhanh nét đứt như ở 2-04 và 2-06.
- **Câu mở:** xem mục Đề xuất tổng thể.

### L02-2-06 — Nhiệm vụ theo lượt và tiếp diễn
- Hình tốt và đọc được mà không cần chữ ở trang khác.
- **Thiếu vấn đề trước định nghĩa (Mạch dẫn dắt).** Thêm câu mở: "Quỹ đạo mẫu vào Q; luôn chậm thì không."
- Để bù số âm tiết, chuyển "Tiếp diễn: tổng có thể vô hạn." thành nhãn cạnh dải luôn chậm: "chạy mãi, tổng vô hạn". Trang giữ khoảng 30/30 âm tiết, và hệ quả nằm ngay trên dải có +1 mỗi bước.

### L02-2-07 — Câu hỏi: kết thúc hay cắt lượt
- **Câu bắc cầu (Ý đồ; Mạch dẫn dắt).** Viết lại bằng chính số của câu hỏi:
  > "Chỉ thấy đèn tắt ở bước 99: chưa biết có vào Q."

  Câu này nói được quan sát thiếu ở đâu (M hay N, khi đèn cùng tắt) và dẫn thẳng vào L02-3-01. Câu hiện tại "quan sát cuối không đủ" lại trái với tình huống vừa giải: ở bước 100 đèn sáng, đủ để biết đã vào Q.
- **Phương án (C) (Từ lý thuyết đến thuật toán).** L02-1-08 đã dạy hai cờ. Trong Gymnasium, khi bước thứ 100 vào Q thì cờ truncated cũng có thể cùng bật, nên sinh viên đọc kỹ có lý do để chọn (C). Lời giải nên dẫn định nghĩa ở 2-05:
  > "Lời giải: (A): $S_{100}=\mathrm Q$; cắt lượt chỉ khi chưa kết thúc."

  Với câu bắc cầu mới, trang khoảng 39/40 âm tiết.
- **Tinh chỉnh (tùy chọn):** thêm hình một dải như dòng "Cắt lượt" của 2-05: N ở bước 99, cạnh nhanh nét đứt sang Q ở bước 100, vạch giới hạn ở 100. Câu hỏi khi đó đọc được bằng hình.

---

## Đề xuất tổng thể

**Thứ tự đề nghị, không thêm trang:**

2-00 → 2-01 → **2-03** → 2-02 → 2-04 → **2-06** → **2-05** → 2-07

Mỗi chỗ chuyển khi đó có lý do:

| Chuyển | Lý do nối |
|---|---|
| 2-01 → 2-03 | Hình một bước đặt câu hỏi ai chọn, ai trả. Ranh giới vạch rõ: động cơ và luật thưởng thuộc môi trường. |
| 2-03 → 2-02 | Phần người lái chọn và phần môi trường trả được gói thành bộ bốn. |
| 2-02 → 2-04 | Nối các bộ bốn thành quỹ đạo, quỹ đạo mẫu dừng ở Q. |
| 2-04 → 2-06 | "Quỹ đạo mẫu vào Q; luôn chậm thì không": phân loại theo lượt hay tiếp diễn, hệ quả là tổng có thể vô hạn. |
| 2-06 → 2-05 | Câu mở mới của 2-05: "Chạy mãi thì chương trình phải cắt." Từ đó phân biệt cắt lượt với kết thúc. Câu mới khoảng 6 âm tiết, trang khoảng 29/30. |
| 2-05 → 2-07 | Câu hỏi kiểm đúng khái niệm vừa học, rồi bắc cầu sang tính Markov. |

**Ngân sách:** deck đang có 71/72 trang. Mọi đề xuất trên là đổi thứ tự, đổi nhãn hoặc đổi câu, đều đã tính trong trần âm tiết của từng trang.

## Câu hỏi cho tác giả

1. **Kiểm tra riêng cho khái niệm ranh giới.** Trình tự đòi mỗi khái niệm có bước kiểm tra, nhưng mạch chỉ có một trang "Câu hỏi:" (2-07). Trang này đã gần trần 40 âm tiết. Thêm một vế như "bộ đếm 100 bước thuộc tác tử hay môi trường?" (theo kiểu hai vế của L02-5-11) sẽ vượt trần. Thêm trang riêng thì phải bỏ một trang khác, vì deck đang ở 71/72. Vì sao chỉ sửa được bằng cách vượt luật nên điểm trừ này không tính vào điểm. Tác giả có muốn đổi trọng tâm câu hỏi 2-07 sang một tình huống kiểm cả hai khái niệm không? Ví dụ: "đua đúng 100 bước: dừng ở bước 100 là gì, bộ đếm thuộc ai?"

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8, lên 8,5: lý do của từng khái niệm nay có trên trang (2-01, nhánh "nếu sửa được" ở 2-03, hệ quả ở 2-06), nhưng câu ở trạm dừng 2-07 mơ hồ và trái với câu hỏi vừa giải, nên phần kể lại chưa trọn. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8, lên 8,5: cách đặc tả (mẫu chuyển, ranh giới, quỹ đạo, hai cách dừng, phân loại) kể lại được bằng lời, còn phải đoán lý do phép nhân ở 2-04 và nghĩa của "giới hạn thuộc bài" ở 2-05. |
| Mạch dẫn dắt | 7,5 | Mốc 7, lên 7,5: từng trang đã có vấn đề riêng, nhưng còn hai chỗ chuyển thiếu lý do (2-03 chen giữa 2-02 và 2-04; 2-05 sang 2-06, nơi 2-06 mở bằng định nghĩa), và ranh giới chưa đủ chuỗi ví dụ có số, vận dụng. |
| Trực quan hóa | 8,5 | Mốc 8, lên 8,5: mọi trang nội dung đã có hình mang ý chính (2-02, 2-04, 2-06 cải thiện rõ), nhưng dòng cuối hình 2-05 cần chữ ở Lưu ý mới đọc được, và quy ước nét đứt không thống nhất giữa 2-01, 2-05 và 2-06. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8, lên 8,5: bộ bốn, quỹ đạo và các thừa số của 1/8 đều có số từ xe đua ngay trên trang, nhưng biến cố mà 1/8 đo và lý do được nhân chưa có, và ranh giới chưa có số. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8, lên 8,5: ranh giới, cắt lượt và phân loại đều có cả trực giác lẫn lý do trên hình, còn phép nhân ở 2-04 chỉ có cách làm. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8, lên 8,5: hai cờ terminated/truncated và cách đưa bước còn lại vào trạng thái gắn đúng với định nghĩa, nhưng "giới hạn thuộc bài" thiếu ví dụ và lời giải 2-07 chưa trả lời trường hợp hai cờ cùng bật. |
