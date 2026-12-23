# Nhận xét của Claude CLI (thay Codex): mạch 2 "Mẫu chuyển và ranh giới tác tử–môi trường", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html` tại `2b3f2ef` cộng thay đổi chưa commit; 8 trang (L02-2-00, L02-2-01, L02-2-03, L02-2-02, L02-2-04, L02-2-06, L02-2-05, L02-2-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach2-2026-12-24-vong3.md`.
- Điểm: Ý đồ của mạch 9,0; Hiểu trực quan thuật toán 9,0; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,29).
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
Ảnh đính kèm là 8 trang của phần này, đúng thứ tự trình chiếu (L02-2-00, L02-2-01, L02-2-03, L02-2-02, L02-2-04, L02-2-06, L02-2-05, L02-2-07), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L02-2-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét bản sau chỉnh sửa: Bài 02, Mạch 2 "Mẫu chuyển và ranh giới tác tử–môi trường"

Thứ tự trình chiếu: L02-2-00 → 2-01 → 2-03 → 2-02 → 2-04 → 2-06 → 2-05 → 2-07. Thứ tự này giữ như vòng trước đã đề nghị.

---

## Kể lại như sinh viên

*Tôi chỉ dựa vào 8 ảnh trang và những gì đã học ở mạch 1: đồ thị M/N/Q (L02-1-06), quy ước "nét đứt: nhanh", hai cờ terminated/truncated (L02-1-08), và kết luận "luôn chậm thì chạy mãi" (L02-1-10).*

### 1. Ý đồ của phần này

Mạch 1 dừng ở chỗ: nếu luôn lái chậm, tổng $1+1+\cdots$ không dừng ở số nào và không có cuối ván để chấm. Vì vậy tương tác phải được ghi theo từng bước (2-01). Mạch này lần lượt:
- tả một bước;
- vạch ranh giới: cái gì thuộc tác tử, cái gì thuộc môi trường (2-03);
- gói một bước thành mẫu chuyển (2-02);
- nối các mẫu chuyển thành quỹ đạo và tính xác suất của quỹ đạo (2-04);
- phân loại nhiệm vụ theo lượt hay tiếp diễn (2-06);
- phân biệt hai cách dừng: kết thúc và cắt lượt (2-05).

Cuối mạch, 2-07 chỉ ra một chỗ hở cho mạch sau. Mọi điều trang này nói đều dựa trên giả thiết "thấy mức nhiệt" ở 2-03. Nếu chỉ thấy đèn thì không biết xe đang ở N hay M.

Toàn bộ ý 1 kể lại được từ mặt trang.

### 2. Các "phương pháp" (bài khái niệm, chấm theo cách đặc tả bài toán)

**(a) Ghi một bước (2-01, 2-02)**
- *Ý tưởng:* mỗi bước ghi một bộ gồm trạng thái, hành động, thưởng và trạng thái kế.
- *Cách làm:* ở thời điểm $t$, xe ở Mát và người lái chọn nhanh. Môi trường trả thưởng 2 trên thân mũi tên chung, rồi đưa xe sang Nóng hoặc giữ ở Mát, mỗi bên ½. Thưởng và trạng thái kế mang chỉ số $t+1$ vì chúng đến sau hành động (trục thời gian dưới hình). Ở 2-02, bốn ô (M, nh, 2, N) có hai ngoặc: "t: tác tử biết, chọn" và "t + 1: môi trường trả".
- *Vì sao giải được vấn đề:* không cần chờ cuối ván. Mỗi bước tự đủ để ghi.
- *Khác trước:* Tic-tac-toe chấm cả ván, ở đây ghi theo bước.

**(b) Vạch ranh giới (2-03)**
- *Quy tắc:* thứ gì tác tử không sửa tùy ý được thì thuộc môi trường, kể cả luật thưởng đã biết.
- Động cơ nằm trong xe nhưng người lái không đặt được nhiệt. Môi trường mới quyết định, ví dụ "nhanh ở Mát: Nóng ½".
- Người lái thấy mức nhiệt. Đây là một giả thiết, và nó giải thích vì sao ở 2-02 tác tử "biết" $S_t$.
- Người lái biết luật thưởng nhưng không sửa được. Nếu sửa được, tác tử sẽ tự nâng thưởng, và thưởng không còn đo việc lái.

**(c) Nối thành quỹ đạo (2-04)**
- Trạng thái kế của dòng này là trạng thái đầu của dòng sau: M→N→M→N→Q.
- Vào Q ở $T=4$.
- Từ M, biết dãy hành động. Nhãn cạnh chỉ phụ thuộc nút và hành động, nên xác suất của cả dãy 0→3 là tích các cạnh: ½·½·½·1 = ⅛.

**(d) Theo lượt hay tiếp diễn (2-06)**
- Nhiệm vụ theo lượt: mọi chính sách đều kết thúc chắc chắn.
- Luôn nhanh dừng chắc chắn, vì kẹt ở M có xác suất ½·½·⋯ → 0.
- Luôn chậm, hay chậm ở Nóng, thì chạy mãi. Vì vậy xe đua là nhiệm vụ tiếp diễn.
- Tic-tac-toe hết sau tối đa 9 nước nên là nhiệm vụ theo lượt.

**(e) Kết thúc và cắt lượt (2-05)**
- Vào Q là kết thúc: hết thưởng, cờ terminated.
- Chương trình dừng ở bước 100 là cắt lượt: thưởng vẫn còn nhưng chưa quan sát, cờ truncated. Coi trường hợp này là kết thúc (quy ước Bài 01) thì bỏ mất thưởng.
- Nếu luật đua là đúng 100 bước thì bộ đếm thuộc môi trường. Đưa bộ đếm vào trạng thái, ví dụ (N, còn 0 bước), thì việc dừng thành kết thúc và nhiệm vụ thành theo lượt.

Còn hai chỗ nhỏ phải đoán:
- **Tên "quỹ đạo mẫu".** Tên này dùng ở 2-02 ("t = 0, quỹ đạo mẫu") và 2-06 ("Quỹ đạo mẫu dừng"), nhưng 2-04 chỉ gọi là "một quỹ đạo". Sinh viên phải tự đoán đó là bảng ở 2-04.
- **Vì sao hình 2-01 vẽ "nhanh"** trong khi câu mở nói "luôn chậm". Điều này không rút ra được từ trang chiếu (L02-2-01). Lý do (nhanh có hai kết quả) không ghi trên trang, nhưng chỗ này không cản việc kể lại.

### 3. Các công thức

| Công thức | Kể lại từng thành phần | Chỗ thiếu |
|---|---|---|
| $1+1+\cdots$ (2-01) | Mỗi bước chậm được +1. Tổng không có số hạng cuối, nên phải ghi từng bước. | Không |
| $(S_t,A_t,R_{t+1},S_{t+1})$ (2-02) | (1) trạng thái tác tử biết lúc chọn; (2) hành động tác tử chọn; (3) thưởng môi trường trả; (4) trạng thái kế. Thay số: (M, nh, 2, N). | Không |
| $S_0,A_0,R_1,\dots,S_T=\mathrm Q,\ T=4$ (2-04) | Các mẫu chuyển nối tiếp, không lặp trạng thái nối. $T$ là bước vào Q, có nhãn trên đồ thị. | Không (chỗ nối chưa được tô, là tinh chỉnh) |
| $\tfrac12\cdot\tfrac12\cdot\tfrac12\cdot1=\tfrac18$ (2-04) | Mỗi thừa số là nhãn cạnh có số tròn $t$. Được nhân vì nhãn cạnh chỉ phụ thuộc nút và hành động. ⅛ là xác suất của cả dãy 0→3. | Không |
| "kẹt ở M: ½·½·⋯ → 0" (2-06) | Mỗi bước nhanh ở M giữ xe ở M với xác suất ½. Ở mãi thì xác suất tiến về 0, nên luôn nhanh dừng chắc chắn. | Không |

Ý 3 làm được đầy đủ.

---

## Các đề xuất lần trước: đã làm gì, làm tốt đến đâu

| # | Đề xuất (vòng trước) | Trạng thái | Nhận xét |
|---|---|---|---|
| 1 | 2-04: lý do của phép nhân | **Đã làm** | Dùng đúng câu được đề nghị. Tác dụng phụ: câu dài nên ⅛ rơi xuống một dòng riêng, dấu "=" treo ở cuối dòng trên (xem L02-2-04). |
| 2 | 2-04: nhãn "cả dãy 0→3: ⅛" | **Đã làm, tốt** | ⅛ nay có tên biến cố. |
| 3 | 2-04: tô màu cặp ô nối giữa các dòng (tinh chỉnh) | Không làm | Chấp nhận được. |
| 4 | 2-03: "thấy mức nhiệt (giả thiết)" | **Đã làm, tốt** | Chữ đậm, nằm sát mũi tên. Nối được 2-03 với "tác tử biết" ở 2-02 và "Chỉ thấy đèn" ở 2-07. |
| 5 | 2-02: "Trực quan. Ghi từng bước: mỗi bước một bộ." | **Đã làm** | Nối lại vấn đề của 2-01 sau khi có trang 2-03 chen giữa. |
| 6 | 2-05: nhãn "bộ đếm: môi trường" | **Đã làm, chưa tới** | Nhãn nằm ở góc phải, chữ nghiêng xám, xa ô "(N, còn 0 bước)", nên đọc như chú thích phụ. Sinh viên khó thấy đây là một lần vận dụng quy tắc ranh giới. |
| 7 | 2-05: "→ theo lượt" | **Đã làm, tốt** | Nối 2-05 với 2-06. |
| 8 | 2-05: nét nối tiếp sau vạch cắt | **Một phần** | Đã có nhãn "thưởng vẫn có / chưa quan sát". Nhưng nút M sau vạch vẫn viền đứt, đoạn nối vẫn là "nét đứt mờ", trong khi chú giải cùng trang ghi "nét đứt: nhanh". |
| 9 | 2-06: "kẹt ở M: ½·½·⋯ → 0" | **Đã làm, tốt** | "Dừng chắc chắn" nay có lý do, và dùng lại ngay phép nhân vừa học ở 2-04. |
| 10 | 2-07: đổi câu hỏi để kiểm cả ranh giới | **Không làm** | Câu hỏi giữ nguyên, nên ranh giới vẫn không có câu kiểm tra (xem mục kiểm trình tự). |
| 11 | 2-05: rút gọn câu "Lưu ý:" vì lặp hình (tinh chỉnh) | Không làm | Nay câu này càng thừa, vì dòng hình đã có thêm "→ theo lượt" và "bộ đếm: môi trường". |
| 12 | 2-01: nhánh "Mát, ½" đổi sang nét liền mờ (vòng trước nữa) | Vẫn làm theo cách khác | Chú giải "nét đứt: khả năng khác" ở 2-01 vẫn trái với "nét đứt: nhanh" ở 2-04, 2-05, 2-06 và L02-1-06. |

**Tóm lại:** ba đề xuất ưu tiên đầu (lý do phép nhân, nội dung giả thiết, "kẹt ở M") đã làm tốt và lấp hết chỗ hở của phần Kể lại. Ba việc còn lại:
- ranh giới chưa có câu kiểm tra;
- nét đứt đang mang ba nghĩa trong cùng một mạch;
- vài chỗ dàn trang ở 2-04 và 2-05.

---

## Kiểm trình tự NT-RL-14 cho bài khái niệm

| Điểm kiểm | Kết quả | Ghi chú |
|---|---|---|
| Bài không có thuật toán chính | ✓ | Không có listing. |
| Mạch mở đầu nêu bài toán, ví dụ chung, ứng dụng có nguồn | ✓ | L02-1-05 (bài toán), 1-06 (xe đua, CS188), 1-07 (tồn kho, Szepesvári 2010), 1-08 (Gymnasium 1.4.0). |
| Vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | **Lệch một chỗ nhỏ** | Mẫu chuyển, quỹ đạo, theo lượt/tiếp diễn và cắt lượt đi đủ chuỗi, có kiểm tra chung ở 2-07. **Ranh giới** nay có vận dụng (nhãn "bộ đếm: môi trường" ở 2-05) nhưng vẫn không có câu kiểm tra. |
| Mỗi mạch nội dung có một "Câu hỏi:" | ✓ | L02-2-07. |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | ✓ | L02-6-12, 6-13. |
| $v_\pi$, $q_\pi$ tính không qua phương trình Bellman | ✓ | L02-5-04, 5-06, 5-08 cộng thưởng trung bình có trọng số. Bài 03 chỉ được nhắc ở trang Tài liệu. |

**Điểm trừ "Mạch dẫn dắt": ranh giới thiếu bước kiểm tra (L02-2-03 → L02-2-07).**

Câu hỏi hiện tại (xe đang ở N, lái nhanh, vào Q nên là kết thúc) chỉ kiểm định nghĩa kết thúc, và đáp án gần như hiển nhiên. Cách sửa nằm trong luật: giữ nguyên ba phương án và câu bắc cầu, chỉ đổi đề và lời giải:

> **Câu hỏi:** Đua đúng 100 bước, $S_{99}=\mathrm N$, lái chậm: dừng thế nào?
> **Lời giải:** (A): bộ đếm thuộc môi trường, nằm trong trạng thái; cắt lượt chỉ khi chưa kết thúc.

Lý do nên đổi:
- Lái chậm thì xe không vào Q, nên lý do duy nhất để dừng là bộ đếm.
- (B) bẫy được người lẫn luật của cuộc đua với giới hạn của chương trình. Đây là phân biệt khó nhất của 2-05.
- (C) bị loại bằng chính định nghĩa.
- Câu "Chỉ thấy đèn: chưa biết N hay M." vẫn đúng, vì đề vẫn dùng $S_{99}=\mathrm N$.
- Số âm tiết tương đương câu hiện tại, khoảng 40/40.

**Điểm trừ phụ "Mạch dẫn dắt": tên "quỹ đạo mẫu" dùng trước khi được gắn với bảng (L02-2-02, L02-2-06).** Đổi tiêu đề L02-2-04 thành "Ví dụ: quỹ đạo mẫu của xe đua". Tiêu đề không tính âm tiết. Khi đó 2-06 ("Quỹ đạo mẫu dừng") và mạch 4 (L02-4-03, 4-05, 4-07) đều có chỗ để tham chiếu. Nhãn ở 2-02 có thể giữ, vì nó báo trước cho trang kế.

---

## Góp ý theo trang

### L02-2-00 (tiêu đề mạch)
Đúng NT-RL-18. Từ khóa theo thứ tự trang. Không cần sửa.

### L02-2-01 — Một bước tương tác của xe đua
- Tốt: thưởng $R_{t+1}=2$ nằm trên thân chung trước khi mũi tên tách hai nhánh ½. Trục thời gian giải thích chỉ số $t+1$.
- **Nét đứt mang nghĩa khác phần còn lại của mạch (Trực quan hóa).** Ở đây chú giải ghi "nét đứt: khả năng khác". Ở L02-1-06, 2-04, 2-05 và 2-06, nét đứt nghĩa là "nhanh". Sinh viên vừa học quy ước của 1-06 dễ đọc nhánh xám "Mát, ½" thành "một hành động nhanh khác".
  - Cách sửa: vẽ nhánh này bằng **nét liền mảnh, màu xám**, và đổi chú giải thành "xám: khả năng khác" (4 âm tiết, không tính).
  - Với cách này, màu xám giữ một nghĩa duy nhất trong mạch (khả năng khác, chưa quan sát), còn nét đứt trên đồ thị chỉ còn nghĩa "nhanh".

### L02-2-03 — Ranh giới tác tử–môi trường
- Nhãn "thấy mức nhiệt (giả thiết)" đã nối được 2-03 với 2-02 và 2-07. Nhánh "nếu sửa được → tự nâng thưởng → không còn đo việc lái" vẫn là lý do rõ nhất của mạch.
- **Tinh chỉnh (tùy chọn):** ô "đèn báo, mức nhiệt" nên tách thành hai dòng, "mức nhiệt" đậm và "đèn báo" xám. Khi đó sinh viên thấy ngay giả thiết là chọn đọc mức nhiệt thay vì chỉ đọc đèn, khớp với câu cuối của 2-07. Việc này chỉ đổi kiểu chữ trong hình, không đổi số âm tiết.

### L02-2-02 — Mẫu chuyển
- Câu "Trực quan." mới nối đúng vấn đề của 2-01. Hình bốn ô kèm hai ngoặc mang ý chính. Không cần sửa thêm, ngoài việc gắn tên "quỹ đạo mẫu" ở 2-04 như đã nêu.

### L02-2-04 — Ví dụ: một quỹ đạo của xe đua
- **Dòng tích bị gãy (Trực quan hóa).** Câu ⟨bấm 5⟩ dài nên "= ⅛" rơi xuống dòng riêng. Đây lại là con số mà 2-06 dùng tiếp. Trang mới có một công thức hiển thị, nên được thêm một công thức nữa:
  - giữ chữ: "Từ M, biết dãy hành động: nhãn cạnh chỉ phụ thuộc nút và hành động, nên nhân:";
  - đưa tích lên dòng hiển thị: $\tfrac12\cdot\tfrac12\cdot\tfrac12\cdot1=\tfrac18$.

  "Nhãn cạnh chỉ phụ thuộc" thay cho "cạnh chỉ theo" làm câu ở đây khớp từng chữ với "Nhắc lại:" của L02-3-04. Số âm tiết tăng khoảng 1, giảm 1 vì công thức nội dòng chuyển thành hiển thị, nên trang vẫn khoảng 27/30.
- Tiêu đề: "Ví dụ: quỹ đạo mẫu của xe đua" (xem mục kiểm trình tự).
- **Tinh chỉnh:** ba vòng xám trên đồ thị (M–chậm, N–chậm ½, M–nhanh ½) không có nhãn. Có thể để nguyên, vì nhãn "số tròn: bước t" cho biết chỉ các cạnh có số tròn mới thuộc quỹ đạo.

### L02-2-06 — Nhiệm vụ theo lượt và nhiệm vụ tiếp diễn
- Nhãn "kẹt ở M" làm "dừng chắc chắn" có lý do, và phân biệt được hai kiểu dừng: dừng với xác suất 1 (xe đua, luôn nhanh) và dừng sau số bước bị chặn (Tic-tac-toe). Hình đọc được mà không cần chữ ở trang khác. Không cần sửa.

### L02-2-05 — Kết thúc và cắt lượt
- **Câu "Lưu ý:" lặp dòng hình, và trang có thể vượt trần (Mạch dẫn dắt; mật độ).**
  - Ước tính: phần chữ khoảng 30 âm tiết, thêm nhãn "giới hạn của chương trình" (6 âm tiết, tính đủ) là khoảng 36, quá trần 30 của trang có hình. deck_lint sẽ xác nhận con số chính xác.
  - Đề nghị viết lại câu "Lưu ý:" để nó gánh luôn việc vận dụng ranh giới, rồi bỏ nhãn xám ở góc phải:
    > **Lưu ý:** đua đúng 100 bước: bộ đếm thuộc môi trường, đưa vào trạng thái.

    Câu mới khoảng 13 âm tiết, ngắn hơn câu cũ khoảng 1.
  - Khi đó quy tắc của 2-03 được dùng một cách tường minh trên mặt trang, không còn là chú thích nghiêng dễ bỏ qua.
- **Nét đứt sau vạch cắt (Trực quan hóa).** Nút M viền đứt và đoạn nối "nét đứt mờ" đứng cạnh chú giải "nét đứt: nhanh". Nhưng từ N, nhanh chỉ dẫn vào Q, nên đọc theo chú giải thì cạnh N→M này không thể có. Đề nghị:
  - vẽ nút M và đoạn nối bằng **nét liền xám**;
  - dùng chung quy ước "xám: khả năng khác, chưa quan sát" với 2-01.
- **Tinh chỉnh:** ở dòng "Cắt lượt", "M → … → N" vẽ toàn nét liền (chậm). Từ M lái chậm thì không tới N được. Dấu "…" che được chỗ này, nhưng nên vẽ một đoạn đứt trong "…" cho đúng quy ước.

### L02-2-07 — Câu hỏi: kết thúc hay cắt lượt
- Lời giải đúng và dẫn định nghĩa để loại (C). Câu bắc cầu "Chỉ thấy đèn" nay khớp với giả thiết ở 2-03.
- Đổi câu hỏi theo đề nghị ở mục kiểm trình tự để kiểm cả ranh giới.

---

## Đề xuất tổng thể (theo thứ tự ưu tiên, không thêm trang)

1. **L02-2-07:** đổi đề thành "Đua đúng 100 bước, $S_{99}=\mathrm N$, lái chậm" và lời giải "bộ đếm thuộc môi trường". Việc này lấp bước kiểm tra còn thiếu của ranh giới.
2. **L02-2-05:** viết lại câu "Lưu ý:" thành "bộ đếm thuộc môi trường, đưa vào trạng thái" và bỏ nhãn góc phải. Việc này làm rõ bước vận dụng và đưa trang về dưới trần.
3. **L02-2-01 và L02-2-05:** quy ước một nghĩa cho mỗi nét trong cả mạch: nét đứt là "nhanh", màu xám nét liền là "khả năng khác, chưa quan sát", khung đứt đậm là ranh giới (chỉ ở 2-03).
4. **L02-2-04:** đưa tích ⅛ lên dòng hiển thị, đổi chữ thành "nhãn cạnh chỉ phụ thuộc", và đổi tiêu đề thành "Ví dụ: quỹ đạo mẫu của xe đua".

Mọi sửa đổi trên là đổi nhãn hoặc nét vẽ, đổi tiêu đề, hoặc thay câu với số âm tiết tương đương hay ít hơn.

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định.

Có một câu hỏi về lựa chọn. Vòng trước đã đề nghị đổi câu hỏi ở L02-2-07, nhưng bản này giữ câu cũ. Nếu đó là chủ ý (muốn một câu dễ để kiểm định nghĩa), xin xác nhận. Khi đó khái niệm ranh giới sẽ không có câu kiểm tra nào trong mạch, và điểm trừ nhỏ ở "Mạch dẫn dắt" vẫn còn.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 9 | Mốc 9: vấn đề ở 2-01, lý do của ranh giới, phân loại và cắt lượt, cùng câu bắc cầu ở 2-07 gắn với giả thiết "thấy mức nhiệt" đều kể lại được chỉ từ mặt trang. |
| Hiểu trực quan thuật toán | 9 | Mốc 9: năm bước đặc tả (ghi bước, vạch ranh giới, nối quỹ đạo, phân loại, hai cách dừng) kể lại được bằng lời và mỗi bước đều có lý do trên trang, kể cả phép nhân và "dừng chắc chắn". |
| Mạch dẫn dắt | 8,5 | Mốc 8, lên 8,5: mỗi chỗ chuyển nay có lý do; còn lệch NT-RL-14 vì ranh giới có vận dụng nhưng không có câu kiểm tra (2-07), và tên "quỹ đạo mẫu" chưa gắn với 2-04. |
| Trực quan hóa | 8,5 | Mốc 8, lên 8,5: mọi trang nội dung có hình mang ý chính; nhưng nét đứt mang ba nghĩa trong mạch (2-01 khả năng khác, 2-05 vừa nhanh vừa chưa quan sát), và dòng tích ⅛ ở 2-04 bị gãy. |
| Liên kết ví dụ–toán | 9 | Mốc 9: bộ bốn, quỹ đạo, tích ⅛ (có tên biến cố và lý do) và giới hạn "kẹt ở M" đều có dòng thay số xe đua trên trang; ý 3 làm được đầy đủ. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: mỗi kết quả (ranh giới, phép nhân, dừng chắc chắn, cắt lượt, đưa bộ đếm vào trạng thái) có trực giác trên xe đua và một dòng lý do trên mặt trang. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: hai cờ terminated/truncated và quy tắc đưa bộ đếm vào trạng thái gắn trực tiếp với định nghĩa cắt lượt và quy tắc ranh giới; phần còn lại chỉ là tinh chỉnh. |
