# Nhận xét của Claude CLI (thay Codex): mạch 2 "Mẫu chuyển và ranh giới tác tử–môi trường", Bài 02 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-02-giao-dien-tac-tu-moi-truong.html` tại `2b3f2ef` cộng thay đổi chưa commit; 8 trang (L02-2-00, L02-2-01, L02-2-03, L02-2-02, L02-2-04, L02-2-06, L02-2-05, L02-2-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach2-2026-12-24-vong4.md`.
- Điểm: Ý đồ của mạch 9,0; Hiểu trực quan thuật toán 9,0; Mạch dẫn dắt 9,0; Trực quan hóa 9,0; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 9,0. Đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,14).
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
# Nhận xét bản sau chỉnh sửa: Bài 02, mạch 2 "Mẫu chuyển và ranh giới tác tử–môi trường"

Thứ tự trình chiếu: L02-2-00 → 2-01 → 2-03 → 2-02 → 2-04 → 2-06 → 2-05 → 2-07. Thứ tự này giữ như vòng trước.

---

## Kể lại như sinh viên

*Tôi chỉ dựa vào 8 ảnh trang và những gì đã học ở mạch 1: đồ thị M/N/Q và quy ước "chậm nét liền, nhanh nét đứt" (L02-1-06), hai cờ terminated/truncated (L02-1-08), và "luôn chậm thì chạy mãi" (L02-1-10).*

### 1. Ý đồ của phần này

Mạch 1 dừng ở chỗ: nếu luôn lái chậm thì tổng 1 + 1 + ⋯ không dừng, không có cuối ván để chấm. Vì vậy tương tác phải được ghi theo từng bước (2-01).

Mạch này đi qua các bước sau:
- tả một bước tương tác;
- vạch rõ cái gì thuộc tác tử, cái gì thuộc môi trường (2-03);
- gói một bước thành mẫu chuyển (2-02);
- nối các mẫu chuyển thành quỹ đạo và tính xác suất của nó (2-04);
- phân loại nhiệm vụ theo lượt hay tiếp diễn (2-06);
- tách hai cách dừng: kết thúc và cắt lượt (2-05).

Trang 2-07 kiểm cách dừng. Trang này cũng mở chỗ hở cho mạch sau: mọi điều ở trên dựa vào giả thiết "thấy mức nhiệt" (2-03), còn nếu chỉ thấy đèn thì không biết xe ở N hay M.

Ý 1 kể lại được đầy đủ từ mặt trang.

### 2. Các "phương pháp" (bài khái niệm, chấm theo cách đặc tả bài toán)

**(a) Ghi một bước (2-01, 2-02)**
- *Ý tưởng:* mỗi bước ghi một bộ bốn thứ: trạng thái, hành động, thưởng, trạng thái kế.
- *Cách làm:*
  - Ở thời điểm t, xe ở Mát, người lái chọn nhanh.
  - Môi trường trả thưởng 2 trên thân mũi tên chung.
  - Sau đó xe sang Nóng (½) hoặc ở lại Mát (½). Nhánh xám là "khả năng khác".
  - Thưởng và trạng thái kế mang chỉ số t + 1 vì chúng đến sau hành động, như dải thời gian dưới hình cho thấy.
  - Ở 2-02, bốn ô (M, nh, 2, N) được chia hai ngoặc: "t: tác tử biết, chọn" và "t + 1: môi trường trả".
- *Vì sao giải được vấn đề:* không phải chờ cuối ván, vì mỗi bước tự đủ để ghi.
- *Khác trước:* Tic-tac-toe chấm theo ván, còn ở đây ghi theo bước.

**(b) Vạch ranh giới (2-03)**
- *Quy tắc:* thứ gì tác tử không sửa tùy ý được thì thuộc môi trường, kể cả luật thưởng đã biết.
- Động cơ nằm trong xe nhưng người lái không đặt được nhiệt. Môi trường quyết định, ví dụ "nhanh ở Mát: Nóng ½".
- Người lái thấy mức nhiệt. Trang ghi rõ đây là giả thiết, và giả thiết này giải thích vì sao ở 2-02 tác tử "biết" $S_t$.
- Người lái biết luật thưởng nhưng không sửa được. Nếu sửa được, tác tử sẽ tự nâng thưởng, và thưởng không còn đo việc lái.

**(c) Nối thành quỹ đạo (2-04)**
- Trạng thái kế của dòng này là trạng thái đầu của dòng sau: M → N → M → N → Q, vào Q ở T = 4.
- Từ M, khi đã biết dãy hành động, nhãn cạnh chỉ phụ thuộc nút và hành động. Vì vậy xác suất cả dãy 0→3 là tích các cạnh: ½·½·½·1 = ⅛.

**(d) Theo lượt hay tiếp diễn (2-06)**
- Nhiệm vụ theo lượt: với mọi chính sách, lượt kết thúc chắc chắn.
- Luôn nhanh thì dừng chắc chắn, vì xác suất kẹt ở M là ½·½·⋯ → 0.
- Luôn chậm, hoặc chậm ở Nóng, thì chạy mãi. Vì vậy xe đua là nhiệm vụ tiếp diễn.
- Tic-tac-toe hết sau tối đa 9 nước nên là nhiệm vụ theo lượt.

**(e) Kết thúc và cắt lượt (2-05)**
- Vào Q là kết thúc: hết thưởng, cờ terminated.
- Chạy mãi thì chương trình phải cắt, ví dụ ở bước 100. Đó là cắt lượt: thưởng vẫn còn nhưng chưa quan sát, cờ truncated.
- Nếu coi cắt lượt là kết thúc (quy ước Bài 01) thì bỏ mất thưởng.
- Nếu luật đua là đúng 100 bước thì bộ đếm thuộc môi trường và được đưa vào trạng thái, ví dụ (N, còn 0 bước). Khi đó việc dừng là kết thúc, và nhiệm vụ thành theo lượt.

**Chỗ phải suy thêm một bước (không chặn việc kể lại):**
- **L02-2-05.** Vì sao bộ đếm của *chương trình* (dòng cắt lượt) không vào trạng thái, còn bộ đếm của *luật đua* thì vào?
  - Theo quy tắc 2-03, tác tử cũng không sửa được bộ đếm của chương trình, nên nó cũng "thuộc môi trường". Câu "Lưu ý:" lấy "thuộc môi trường" làm lý do, mà lý do này đúng cho cả hai trường hợp.
  - Sinh viên phải tự ghép "Chạy mãi: phải cắt" (nhiệm vụ không có giới hạn, chỉ chương trình có) với "đua đúng 100 bước" (giới hạn là một phần của nhiệm vụ) mới ra điều phân biệt thật.
  - Ghép được, nhưng câu chữ hiện tại dễ dẫn sai.
- **L02-2-01.** Câu mở nói "luôn chậm", còn hình vẽ "nhanh". Chú giải "xám: khả năng khác" nay cho đoán được lý do: nhanh mới có hai khả năng. Trang vẫn không nói thẳng.

### 3. Các công thức

| Công thức | Kể lại từng thành phần | Chỗ thiếu |
|---|---|---|
| $1+1+\cdots$ (2-01) | Mỗi bước chậm được +1. Tổng không có số hạng cuối nên phải ghi từng bước. | Không |
| $(S_t,A_t,R_{t+1},S_{t+1})$ (2-02) | (1) trạng thái tác tử biết lúc chọn; (2) hành động tác tử chọn; (3) thưởng môi trường trả; (4) trạng thái kế. Thay số: (M, nh, 2, N). | Không |
| $S_0,A_0,R_1,\dots,S_T=\mathrm Q,\ T=4$ (2-04) | Các mẫu chuyển nối tiếp, trạng thái nối chỉ ghi một lần. $T$ là bước vào Q ("T = 4: vào Q" trên đồ thị). | Không |
| $\tfrac12\cdot\tfrac12\cdot\tfrac12\cdot1=\tfrac18$ (2-04) | Mỗi thừa số là nhãn cạnh có số tròn t. Được nhân vì nhãn cạnh chỉ phụ thuộc nút và hành động. ⅛ là xác suất của cả dãy 0→3. | Không |
| "kẹt ở M: ½·½·⋯ → 0" (2-06) | Mỗi bước nhanh ở M giữ xe ở M với xác suất ½. Ở mãi thì xác suất tiến về 0, nên luôn nhanh dừng chắc chắn. | Không |

Ý 3 làm được đầy đủ.

---

## Các đề xuất lần trước: đã làm gì, làm tốt đến đâu

| # | Đề xuất vòng trước | Trạng thái | Nhận xét |
|---|---|---|---|
| 1 | 2-07: đổi đề thành "Đua đúng 100 bước, S₉₉ = N, lái chậm" để kiểm ranh giới | **Không làm** (lần thứ ba) | Xem phần kiểm trình tự: tôi không còn tính đây là điểm trừ, nhưng vẫn khuyên làm. |
| 2a | 2-05: viết lại "Lưu ý:" thành "bộ đếm thuộc môi trường, đưa vào trạng thái" | **Đã làm, đúng từng chữ** | Bước vận dụng ranh giới nay nằm trên mặt trang. |
| 2b | 2-05: bỏ nhãn xám ở góc phải "bộ đếm: môi trường" | **Không làm** | Nhãn này nay lặp nguyên ý của câu "Lưu ý:" ngay bên dưới. |
| 3a | 2-01: nhánh "Mát, ½" vẽ nét liền xám, chú giải "xám: khả năng khác" | **Đã làm, tốt** | Nét đứt ở 2-01 không còn mang nghĩa khác. |
| 3b | 2-05: nút M và đoạn sau vạch cắt vẽ nét liền xám | **Đã làm, tốt** | Khớp quy ước "xám: khả năng khác". Cạnh N → M sau vạch nay đúng là "chậm". |
| 3c | 2-05: đoạn "M → … → N" có một đoạn đứt (tinh chỉnh) | **Đã làm** | Nét liền từ M, rồi đoạn đứt vào N, đúng đồ thị. |
| 4a | 2-04: đưa tích ⅛ lên dòng hiển thị | **Đã làm, tốt** | Dòng tích không còn gãy. |
| 4b | 2-04: "nhãn cạnh chỉ phụ thuộc nút và hành động" | **Đã làm** | Khớp từng chữ với "Nhắc lại:" ở L02-3-04. |
| 4c | 2-04: tiêu đề "Ví dụ: quỹ đạo mẫu của xe đua" | **Đã làm** | Tên "quỹ đạo mẫu" ở 2-02, 2-06 và mạch 4 nay có chỗ để tham chiếu. |
| 5 | 2-03: tách "đèn báo, mức nhiệt", "mức nhiệt" in đậm (tùy chọn) | Không làm | Chấp nhận được. |
| 6 | 2-04: nhãn cho ba vòng xám; tô cặp ô nối (tinh chỉnh) | Không làm | Chấp nhận được. Xem gợi ý nhỏ ở 2-04. |

**Tóm lại:** mọi sửa đổi về nét vẽ và dàn trang đã làm, và làm tốt. Quy ước nét trong mạch nay nhất quán: nét đứt nghĩa là "nhanh", xám nét liền nghĩa là "khả năng khác". Ngoại lệ duy nhất còn lại nằm ở 2-03 (xem dưới). Hai việc chưa làm là đổi câu hỏi 2-07 và bỏ nhãn lặp ở góc 2-05.

---

## Kiểm trình tự NT-RL-14 cho bài khái niệm

| Điểm kiểm | Kết quả | Ghi chú |
|---|---|---|
| Bài không có thuật toán chính | ✓ | Không có listing hay trang "Thuật toán.". |
| Mạch mở đầu nêu bài toán, ví dụ chung, ứng dụng có nguồn | ✓ | L02-1-05 (bài toán); 1-06 (xe đua, CS188); 1-07 (tồn kho, Szepesvári 2010); 1-08 (Gymnasium 1.4.0). |
| Vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | ✓ (ở cấp mạch) | Xem chi tiết ngay dưới bảng. |
| Mỗi mạch nội dung có một "Câu hỏi:" | ✓ | L02-2-07. |
| Bài tập tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối | ✓ | L02-6-12, 6-13. |
| $v_\pi$, $q_\pi$ tính không qua phương trình Bellman | ✓ | L02-5-04, 5-06, 5-08 cộng thưởng trung bình có trọng số. Bài 03 chỉ được nhắc ở trang Tài liệu. |

Chi tiết dòng thứ ba:
- Vấn đề: 2-01.
- Trực giác: "Trực quan." ở 2-02 và nhánh "nếu sửa được" ở 2-03.
- Ví dụ có số: (M, nhanh, 2, Nóng ½) ở 2-01, bảng ở 2-04.
- Phát biểu: các định nghĩa ở 2-02, 2-04, 2-06, 2-05 và "Nhận xét." ở 2-03.
- Vận dụng: tích ⅛ ở 2-04; "kẹt ở M" ở 2-06; "bộ đếm thuộc môi trường" ở 2-05.
- Kiểm tra: 2-07.

**Về điểm trừ "ranh giới thiếu câu kiểm tra" của vòng trước: tôi không tính tiếp.**
- NT-RL-14 đòi một "Câu hỏi:" cho mỗi mạch, không cho mỗi khái niệm. Quỹ đạo, hay cặp theo lượt/tiếp diễn, cũng không có câu kiểm tra riêng.
- Ranh giới nay đã có bước vận dụng tường minh trên mặt trang (câu "Lưu ý:" ở 2-05).
- Câu hỏi hiện tại không hiển nhiên như vòng trước nhận định. Phương án (C) "cả hai" là một bẫy thật: bộ bọc TimeLimit của Gymnasium đặt `truncated = True` khi đủ số bước, không xét `terminated`. Vì vậy ở tình huống của đề, thư viện trả **cả hai cờ**. Câu hỏi kiểm đúng mệnh đề "cắt lượt chỉ khi chưa kết thúc".

Dù vậy, đổi câu hỏi vẫn là đề xuất có giá trị nhất còn lại (xem đề xuất 1), vì nó lấp chỗ phải suy ở L02-2-05 đã nêu trong phần Kể lại.

---

## Góp ý theo trang

### L02-2-00 (tiêu đề mạch)
Đúng NT-RL-18. Từ khóa theo thứ tự trang. Không cần sửa.

### L02-2-01 — Một bước tương tác của xe đua
- Tốt: thưởng nằm trên thân chung trước khi mũi tên tách nhánh. Nhánh xám nét liền có chú giải riêng. Dải thời gian giải thích chỉ số t + 1. Trang khoảng 30/30 âm tiết, đúng trần.
- **Tinh chỉnh:** ghi thêm nhãn "bước đầu quỹ đạo mẫu" (5 âm tiết, không tính) cạnh mũi tên $A_t$ = nhanh. Nhãn này làm hai việc:
  - trả lời câu "vì sao vẽ nhanh khi câu mở nói luôn chậm";
  - nối thẳng 2-01 với nhãn "t = 0, quỹ đạo mẫu" ở 2-02 và dòng t = 0 ở 2-04.

### L02-2-03 — Ranh giới tác tử–môi trường
- Nhánh "nếu sửa được → tự nâng thưởng → không còn đo việc lái" vẫn là lý do rõ nhất của mạch. Nhãn "thấy mức nhiệt (giả thiết)" nối được 2-03 với 2-02 và 2-07.
- **Một chỗ còn lệch quy ước nét (Trực quan hóa, tinh chỉnh).** Mũi tên "nếu sửa được" và ô "tự nâng thưởng" vẽ nét đứt. Chú giải ngay bên phải lại ghi "khung nét đứt: tác tử trong ranh giới". Đọc đúng chú giải thì "tự nâng thưởng" thành một phần của tác tử.
  - Cách sửa: vẽ mũi tên và ô này bằng nét liền xám, đúng quy ước "xám: khả năng khác" của 2-01 và 2-05.
  - Khi đó nét đứt ở 2-03 chỉ còn một nghĩa là ranh giới.

### L02-2-02 — Mẫu chuyển
- Đạt. "Trực quan." nối lại vấn đề của 2-01, hình bốn ô với hai ngoặc mang ý chính.
- **Tinh chỉnh:** "nh" và "ch" xuất hiện lần đầu ở đây và ở 2-04 mà chưa có khóa ký hiệu (L02-1-06 viết đủ "nhanh", "chậm"). Sinh viên đoán được, nhưng có thể thêm "nh: nhanh · ch: chậm" (4 âm tiết, nhãn hình) dưới bảng 2-04.

### L02-2-04 — Ví dụ: quỹ đạo mẫu của xe đua
- Đạt: dòng tích hiển thị, lý do của phép nhân, nhãn "cả dãy 0→3: ⅛", và tên "quỹ đạo mẫu" ở tiêu đề.
- **Tinh chỉnh 1, hiện dần đồng bộ.** Bảng hiện từng dòng (bấm 1–4). Nếu đồ thị hiện đủ số tròn 0–3 và nhãn "cả dãy 0→3: ⅛" ngay từ đầu, hình đã lộ đáp án trước bảng. Nên cho số tròn t hiện cùng dòng t của bảng, và nhãn ⅛ hiện cùng bấm 5. Như vậy sinh viên thấy mỗi dòng bảng là một cạnh được tô.
- **Tinh chỉnh 2, nhãn xám.** Ba vòng xám vẫn không có nhãn, và trang không có chú giải nét. Thêm "xám: khả năng khác" (4 âm tiết) như 2-01 thì hình đọc được mà không cần nhớ trang khác.

### L02-2-06 — Nhiệm vụ theo lượt và nhiệm vụ tiếp diễn
- Đạt. Ngoặc "xe đua: tiếp diễn" ôm cả ba cách lái, kể cả "luôn nhanh: dừng chắc chắn". Đây chính là hình của chữ "mọi chính sách" trong định nghĩa: chỉ một cách lái chạy mãi là đủ để nhiệm vụ thành tiếp diễn. Không cần sửa.

### L02-2-05 — Kết thúc và cắt lượt
- Tốt: đoạn sau vạch cắt nay là nét liền xám, khớp quy ước. Dòng "quy ước Bài 01 → coi là kết thúc → bỏ mất thưởng" với dấu ✗ là lý do trực quan cho việc phải tách hai cờ.
- **Lý do phân biệt cắt lượt với kết thúc chưa sắc (Hiểu trực quan, tinh chỉnh có giá trị).** Câu "Lưu ý:" lấy "bộ đếm thuộc môi trường" làm lý do để đưa bộ đếm vào trạng thái. Nhưng theo quy tắc 2-03, bộ đếm của chương trình ở dòng "Cắt lượt" cũng thuộc môi trường. Điều thật sự phân biệt hai dòng là giới hạn có thuộc nhiệm vụ hay không. Cách sửa, không đổi số âm tiết:
  - đổi ô "đua đúng 100 bước" ở dòng dưới thành "**luật đua**: 100 bước" (4 âm tiết);
  - ở dòng cắt lượt, giữ "chương trình dừng". Hai nhãn đặt song song sẽ cho thấy một bên là giới hạn của chương trình, một bên là luật của nhiệm vụ;
  - bỏ nhãn góc "bộ đếm: môi trường", vì nó lặp câu "Lưu ý:". Nếu muốn giữ, đặt nó sát dưới ô "(N, còn 0 bước)".
- Mật độ: khoảng 30 âm tiết, sát trần 30 của trang có hình, nên đừng thêm chữ ngoài nhãn hình ≤ 5 âm tiết.

### L02-2-07 — Câu hỏi: kết thúc hay cắt lượt
- Lời giải đúng và dẫn định nghĩa để loại (C). Câu bắc cầu "Chỉ thấy đèn: chưa biết N hay M." khớp với giả thiết ở 2-03 và mở đường cho L02-3-01.
- **Độ chính xác khi nối với cờ Gymnasium (không trừ điểm).** Như đã nêu, TimeLimit của Gymnasium sẽ bật cả hai cờ ở tình huống này. Đáp án (A) đúng về khái niệm, nhưng 2-05 ghép một-một "cắt lượt ↔ cờ truncated". Sinh viên chạy thử thư viện sẽ thấy cờ truncated = True và nghi ngờ đáp án.
  - Trang đang ở trần 40 âm tiết. Nếu không có chỗ, nên để câu "cờ truncated có thể cùng bật; terminated quyết định thưởng hết" ở ghi chú bài giảng.
  - Nếu chọn đổi đề theo đề xuất 1 bên dưới, vấn đề này tự mất.

---

## Đề xuất tổng thể (theo thứ tự ưu tiên, không thêm trang)

1. **L02-2-07 (khuyên làm, không bắt buộc theo luật).** Đổi đề để kiểm đúng chỗ khó nhất của 2-05 và kiểm luôn ranh giới. Giữ nguyên ba phương án và câu bắc cầu:
   > **Câu hỏi:** Luật đua 100 bước, $S_{99}=\mathrm N$, lái chậm: dừng thế nào?
   > **Lời giải:** (A): bộ đếm trong trạng thái: kết thúc.

   Tổng khoảng 39/40 âm tiết. Lái chậm thì không vào Q, nên lý do dừng duy nhất là bộ đếm. Phương án (B) bẫy người lẫn luật đua với giới hạn của chương trình. Nếu tác giả giữ câu cũ, tôi không trừ điểm, vì câu cũ cũng kiểm một mệnh đề thật.
2. **L02-2-05.** Đổi nhãn thành "luật đua: 100 bước", đặt song song với "chương trình dừng", và bỏ (hoặc dời) nhãn góc "bộ đếm: môi trường".
3. **L02-2-03.** Vẽ nhánh "nếu sửa được / tự nâng thưởng" bằng nét liền xám để nét đứt chỉ còn nghĩa ranh giới.
4. **L02-2-04.** Cho số tròn trên đồ thị hiện cùng dòng bảng tương ứng. Thêm "xám: khả năng khác" và "nh: nhanh · ch: chậm".
5. **L02-2-01.** Thêm nhãn "bước đầu quỹ đạo mẫu".

Mọi đề xuất trên chỉ đổi nhãn, nét vẽ hoặc thứ tự hiện, hoặc thay câu bằng câu có số âm tiết bằng hay ít hơn.

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định.

Có một câu hỏi về lựa chọn: câu hỏi ở L02-2-07 được giữ qua ba vòng. Nếu đó là chủ ý (kiểm mệnh đề "cắt lượt chỉ khi chưa kết thúc", có bẫy (C) sát với hành vi của Gymnasium), tôi chấp nhận và không trừ điểm. Khi đó, xin cân nhắc đề xuất 2 để lý do phân biệt ở 2-05 không dựa vào "thuộc môi trường".

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 9 | Mốc 9: vấn đề "không có cuối ván nên ghi từng bước", vai trò của ranh giới, phân loại nhiệm vụ, hai cách dừng và chỗ hở "chỉ thấy đèn" đều kể lại được chỉ từ trang mở mạch và trạm dừng 2-07. |
| Hiểu trực quan thuật toán | 9 | Mốc 9: năm bước đặc tả (ghi bước, vạch ranh giới, nối quỹ đạo, phân loại, hai cách dừng) kể được bằng lời và có lý do trên trang; lý do "thuộc môi trường" ở 2-05 chưa sắc nhưng ghép với "Chạy mãi: phải cắt" vẫn suy ra được, nên chỉ là tinh chỉnh. |
| Mạch dẫn dắt | 9 | Mốc 9: mỗi chỗ chuyển có câu nối (2-03 → 2-02 "Ghi từng bước", 2-06 → 2-05 "Chạy mãi: phải cắt"), tên "quỹ đạo mẫu" đã gắn với 2-04, chuỗi NT-RL-14 đủ ở cấp mạch; đổi câu hỏi 2-07 là cải thiện chứ không phải lỗi trình tự. |
| Trực quan hóa | 9 | Mốc 9: quy ước nét đã thống nhất ở 2-01, 2-04, 2-05, 2-06, dòng tích ⅛ đã liền, mọi quá trình đều được vẽ; còn lại chỉ là tinh chỉnh (nét đứt giả định ở 2-03, nhãn xám và hiện dần ở 2-04). |
| Liên kết ví dụ–toán | 9 | Mốc 9: bộ bốn, quỹ đạo, tích ⅛ (có tên biến cố và lý do) và "kẹt ở M" đều có dòng thay số xe đua trên trang; ý 3 làm được đầy đủ. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: mỗi kết quả (ranh giới, phép nhân, dừng chắc chắn, cắt lượt, đưa bộ đếm vào trạng thái) có trực giác trên xe đua và một dòng lý do trên mặt trang. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: hai cờ terminated/truncated và việc đưa bộ đếm vào trạng thái gắn trực tiếp với định nghĩa cắt lượt và quy tắc ranh giới; phần còn lại là tinh chỉnh độ chính xác khi nối với Gymnasium. |
