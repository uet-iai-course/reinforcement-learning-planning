# Nhận xét của Claude CLI (thay Codex): storyboard mạch 7 "Tổng kết", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-03/storyboard.md` tại `81b77c9`; 11 trang (L03-7-00, L03-7-01, L03-7-07, L03-6-12, L03-6-13, L03-1-04, L03-7-02, L03-7-03, L03-7-04, L03-7-05, L03-7-06).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach7-2026-12-24-vong1.md`.
- Điểm: Ý đồ của mạch 8,0; Trả lời câu hỏi trung tâm 8,5; Mạch dẫn dắt 8,5; Bảng phương pháp và giới hạn 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,5; Câu hỏi tự kiểm tra 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,50).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem storyboard của mạch 7 "Tổng kết", Bài 03: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mục "Mặt trang" và hình dự kiến, và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mục "Mặt trang" và hình dự kiến.
Chỗ nào mục "Mặt trang" và hình dự kiến không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Phần chung của storyboard (câu hỏi trung tâm, bảng mạch, danh sách trang) ở `storyboard-chung.md`. Nội dung nguồn là ghi chú bài giảng, tệp `ghi-chu.md`.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-7-07). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Trả lời câu hỏi trung tâm; Mạch dẫn dắt; Bảng phương pháp và giới hạn; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Câu hỏi tự kiểm tra. "Ý đồ của mạch" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mục "Mặt trang" và hình dự kiến. "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.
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
Tôi đã đọc xong bốn tệp. Dưới đây là báo cáo.

# Nhận xét storyboard Bài 03, mạch 7 "Tổng kết" (bản sau chỉnh sửa, `L03-7-00` … `L03-7-07`)

Báo cáo dựa trên `storyboard-mach.md`, `storyboard-chung.md`, `ghi-chu.md` và `nhan-xet-truoc.md`.

## Kể lại như sinh viên

*Chỉ dựa vào mục "Mặt trang" và hình dự kiến của mạch 7.*

### 1. Ý đồ của phần này

- **Bài toán:** biết hàm động lực $p$, tìm phương trình xác định giá trị của một chính sách.
- **Vì sao cần:** cách tính của Bài 02 chỉ dùng được cho từng trường hợp; chính sách chọn đều chưa tính được (`L03-7-04`, hàng 1).
- **Đi từ đâu tới đâu:**
  - Nhờ tính Markov và tính dừng, giá trị thỏa phương trình Bellman kỳ vọng.
  - Với MDP hữu hạn và $\gamma<1$, các phương trình gom thành một hệ tuyến tính có đúng một nghiệm. Giải hệ cần $p$ và tốn khoảng $\tfrac23n^3$ phép tính.
  - Chính sách tốt nhất thỏa một phương trình tối ưu phi tuyến. Một ứng viên thỏa phương trình đó thì được chứng nhận là tối ưu (`L03-7-02` … `L03-7-04`).

**Chỗ không kể lại được:**
- Mỗi khối dùng kết quả gì của khối trước: không rút ra được từ trang chiếu (`L03-7-01`). Hình chỉ có tên bốn khối, câu nối chỉ nói "dùng kết quả của khối trước". Lỗi này còn nguyên từ bản trước.
- Vì sao câu hỏi về giá trị của **một** chính sách dẫn sang chính sách **tốt nhất**: không rút ra được từ trang chiếu (`L03-7-01`, `L03-7-02` dòng 4).

### 2. Các phương pháp

**Cách tính của Bài 02** (`L03-7-04`)
- **Ý tưởng:** tính riêng từng chính sách bằng một chuỗi hoặc bằng cách liệt kê.
- **Từng bước:** "chuỗi" là chuỗi gì, "liệt kê" là liệt kê cái gì: không rút ra được từ trang chiếu (`L03-7-04`).
- **Giới hạn:** chọn đều chưa tính được. Đã rõ hơn bản trước.

**Giải hệ** (`L03-7-03`, `L03-7-04`)
- **Ý tưởng:** viết phương trình Bellman tại mọi trạng thái thành một hệ tuyến tính rồi giải một lần.
- **Từng bước:**
  - từ $p$ và $\pi$ lập ma trận xác suất chuyển $P_\pi$ và vector thưởng kỳ vọng một bước $r_\pi$; dòng "Ký hiệu:" cho đúng nghĩa này;
  - lập ma trận $I-\gamma P_\pi$ rồi giải hệ.
  - Thuật toán có kiểm phần dư và tính $q$ không: không rút ra được từ trang chiếu. Mạch 7 không nhắc bốn hàm con.
- **Vì sao đúng:** tính Markov làm phương trình đúng; hữu hạn và $\gamma<1$ cho đúng một nghiệm, nên nghiệm là $v_\pi$.
- **Khác cách của Bài 02:** dùng được cho mọi chính sách, nhưng tốn $n^3$ và tính từng chính sách một. $n$ là gì: không rút ra được từ trang chiếu (`L03-7-02`, `L03-7-04`).

**Chứng nhận** (`L03-7-03` hàng 4, `L03-7-04`)
- **Ý tưởng:** có sẵn một $v$; nếu $v$ thỏa đúng phương trình tối ưu thì $v=v_*$.
- **Từng bước:** ở mỗi trạng thái, lấy cực đại theo hành động của "thưởng cộng giá trị kế chiết khấu", rồi so với $v$. Công thức đã có ở hàng 4, nhưng bỏ đối số nên phải đoán $v$ ở vế phải là giá trị ở trạng thái kế.
- **Từ $v$ ra chính sách:** "chọn theo $q_*$" (`L03-7-04`). Mạch 7 không nhắc $q_*$ là gì, không nhắc chính sách tham lam, không nói việc chọn này không cần $p$: không rút ra được từ trang chiếu.
- **Vì sao kết luận được "tối ưu trên mọi chính sách":** không rút ra được từ trang chiếu (`L03-7-03`, `L03-7-04`). Lý do "trung bình không vượt cực đại" không có trên trang nào.
- **Ứng viên luôn tồn tại không:** không rút ra được từ trang chiếu. Mặt trang không có câu "nghiệm tồn tại (dẫn nguồn)".
- **Khác giải hệ:** phủ mọi chính sách một lần, nhưng cần sẵn ứng viên và phương trình phi tuyến. Đọc được từ ô Giới hạn.

### 3. Các công thức chính

- **$v_\pi=r_\pi+\gamma P_\pi v_\pi$** (`L03-7-03`, hàng 1): đọc được.
  - $r_\pi$ là thưởng kỳ vọng một bước;
  - $P_\pi$ là xác suất chuyển;
  - $\gamma$ chiết khấu phần sau;
  - $P_\pi v_\pi$ là trung bình giá trị kế. Ý này phải suy từ phép nhân ma trận, chấp nhận được.
- **$v_\pi=(I-\gamma P_\pi)^{-1}r_\pi$** (hàng 2):
  - Đọc được: nghịch đảo tồn tại khi hữu hạn và $\gamma<1$.
  - $I$ chưa được nhắc nghĩa.
  - Nghịch đảo "làm gì" với $r_\pi$, tức cộng thưởng kỳ vọng của từng bước đã chiết khấu: không rút ra được từ trang chiếu.
- **$v_*(s)=\sup_\pi v_\pi(s)$** (hàng 3): đọc được.
  - Cực đại lấy riêng ở từng $s$.
  - $\Pi$ gồm cả chính sách ngẫu nhiên.
  - Nhưng xem điểm sai nghĩa ở cột Giả thiết trong phần góp ý `L03-7-03`.
- **$v=\max_a\sum p\,[r+\gamma v]\Rightarrow v=v_*$** (hàng 4):
  - Đọc được: cực đại theo hành động thay cho trung bình theo $\pi$.
  - Không thấy được $v(s)$ so với $v(s')$, vì công thức bỏ đối số.
  - Kết luận dừng ở $v=v_*$, không nói chính sách nào tối ưu.
- **$\tfrac23n^3$** (`L03-7-02`): $n$ là gì, không rút ra được từ trang chiếu.
- **$q_*(s,\cdot)$** (`L03-7-04`, `L03-7-05`): không có nghĩa trên trang nào của mạch 7.

---

## Đề xuất lần trước: đã làm gì, làm tốt đến đâu

| Đề xuất lần trước | Trạng thái | Nhận xét |
|---|---|---|
| Dời bài tổng hợp ra cuối mạch 6 | **Đã làm, tốt** | `L03-6-12`, `L03-6-13`; mạch 7 còn 8 trang, thuần định tính. |
| `L03-7-02`: thêm "MDP hữu hạn" | **Đã làm** | Thêm cả "tính dừng" ở dòng 1. |
| `L03-7-02` dòng 4: nói phương trình tối ưu cho gì, giới hạn ở đâu | **Làm một phần** | Có "phi tuyến"; chưa có "chỉ kiểm được ứng viên". |
| Nhắc nghĩa $n$ | **Chưa làm** | Dòng "Ký hiệu:" ở `L03-7-03` có thêm nhưng bỏ sót $n$; $n$ lại xuất hiện trước đó, ở `L03-7-02`. |
| `L03-7-03`: dòng "Ký hiệu:" thay câu nối | **Đã làm, tốt** | Gắn nhãn chữ cho $P_\pi$, $r_\pi$, $\pi$. |
| Hàng 1: đủ đối số, thêm $\gamma<1$ | **Đã làm, cách khác** | Dạng ma trận kèm dòng ký hiệu giải quyết được chỗ "$v_\pi$ ở vế phải là gì". |
| Hàng 3: giả thiết "mọi chính sách, kể cả ngẫu nhiên" | **Đã làm, nhưng gây sai nghĩa** | Xem góp ý `L03-7-03`. Lỗi một phần do đề xuất của bản nhận xét trước. |
| Hàng 4: thêm $\gamma<1$, "thỏa đúng", công thức | **Đã làm** | Công thức còn bỏ đối số; kết luận thiếu "tham lam theo $v$ tối ưu". |
| `L03-7-04`: câu nối "Giới hạn mỗi hàng mở hàng sau" | **Đã làm** | Nhưng mục "Số đếm" lại ghi "Câu nối bỏ (N1)", tự mâu thuẫn. |
| `L03-7-04`: giới hạn mở hàng kế; "chọn đều chưa tính" | **Đã làm phần lớn** | "Từng chính sách một" mở được hàng Chứng nhận, nhưng chưa nói vì sao đó là giới hạn (vô số chính sách). |
| `L03-7-04`: $q_*$ "chọn không cần $p$" | **Làm một phần** | Có "chọn theo $q_*$", thiếu "không cần $p$". |
| Lý do "cực đại ≥ trung bình" | **Chưa làm** | |
| Sự tồn tại nghiệm chỉ dẫn nguồn, trên mặt trang | **Chưa làm** | |
| `L03-7-01`: nhãn vai trò, nhãn công cụ trên mũi tên | **Chưa làm** | Trang còn khoảng 50 âm tiết trống. |
| Câu hỏi tự kiểm tra: thay câu 1 bằng câu $q_*=(4;4;1)$ | **Đã làm, tốt** | Câu kiểm phân biệt "tham lam theo $q_*$", trên một tình huống mới. |
| Mũi tên giữa các hàng `L03-7-04`; huy hiệu ①–④ ở `L03-7-02` | **Chưa làm** (tùy chọn) | |

---

## Góp ý theo trang (xếp theo mức ưu tiên)

### Ưu tiên 1: các chỗ sinh viên chưa kể lại được

**`L03-7-01`: biến sơ đồ neo thành bản đồ "dùng gì, vì sao".** Một hình sửa được ba điểm trừ cùng lúc: Ý đồ, chỗ chuyển sang chính sách tối ưu, và nghĩa của $n$. Giữ hình nền của `L03-1-04` và phủ nhãn bằng fragment.

- **Bốn khối giữ nguyên.** Trên mỗi khối thêm một thẻ vai trò màu xám: "bài toán", "tính chất", "thuật toán chính", "cải tiến". Mỗi thẻ ≤ 5 âm tiết nên không tính vào số đếm. Sơ đồ khi đó khớp luật "chuỗi bài toán → thuật toán chính → cải tiến".
- **Nhãn trên ba mũi tên**, hiện dần:
  - 1→2: "tách bước đầu, tính Markov";
  - 2→3: "gom $n$ phương trình của $n$ trạng thái";
  - 3→4: "so mọi chính sách; trung bình ≤ cực đại".
- **Sau khối 4:** một mũi tên nét đứt tới ô trống, ghi "chưa có cách tìm ứng viên". Đây là giới hạn cụ thể, không nêu tên bài sau.
- **Số đếm:** khoảng 10 + 30 = 40/60, một ký hiệu nội dòng.

**`L03-7-03` hàng 3: cột Giả thiết đang làm sinh viên hiểu sai.**
- "$\Pi$ gồm chính sách ngẫu nhiên" ghi ở cột "Giả thiết không được bỏ" ngụ ý rằng bỏ chính sách ngẫu nhiên thì $v_*$ đổi.
- Thực tế, với MDP hữu hạn và $\gamma<1$, có một chính sách tất định tối ưu (ghi chú dòng 921, Szepesvári 2010). Cực đại trên các chính sách tất định cho cùng $v_*$.
- Điều thật sự "không bỏ được" là: cận trên hữu hạn (thưởng bị chặn, $\gamma<1$) và chứng nhận phải phủ cả chính sách ngẫu nhiên.
- **Sửa:**
  - Giả thiết hàng 3 ghi "hữu hạn, $\gamma<1$";
  - ý "kể cả chính sách ngẫu nhiên" chuyển sang ô Bảo đảm của hàng Chứng nhận ở `L03-7-04`, nơi nó đúng nghĩa (tối ưu trên mọi $\pi$, kể cả ngẫu nhiên).

**`L03-7-03` hàng 4: viết đủ đối số và đủ kết luận.**
- **Công thức:** $\tD v(s)=\max_a\sum_{s',r}p(s',r\mid s,a)[\tA r+\tB\gamma\tD v(s')]\Rightarrow\tD v=\tD{v_*}$, tham lam theo $\tD v$ tối ưu.
- **Trực quan:** tô khung riêng cho $\max_a$, để mắt so được với tầng "trung bình theo $\pi$" của hàng 1.
- **Giả thiết:** thêm "nghiệm tồn tại: Szepesvári 2010". Đây là chỗ duy nhất trong mạch nêu được yêu cầu "chỉ dẫn nguồn, không chứng minh".
- **Bù số đếm** (khoảng +7): rút dòng ký hiệu thành "$P_\pi$, $r_\pi$: chuyển, thưởng một bước dưới $\pi$" (khoảng −4). Đo lại bằng `deck_lint`.

**`L03-7-03` hàng 2: thêm lý do bằng công thức.** Viết $(I-\tB\gamma P_\pi)^{-1}\tA{r_\pi}=\sum_k\tB\gamma^kP_\pi^k\tA{r_\pi}$.
- Vế phải cho sinh viên biết nghịch đảo "làm gì": cộng thưởng kỳ vọng của từng bước, đã chiết khấu.
- Đó cũng là lý do của nghiệm duy nhất và của bước "nghịch đảo không âm" trong chứng nhận.
- Công thức trong ô bảng không tính vào số âm tiết.

**`L03-7-04`: làm rõ ô Bảo đảm và Giới hạn.**

| Phương pháp | Quy tắc | Dữ liệu dùng | Bảo đảm | Giới hạn |
|---|---|---|---|---|
| Cách tính của Bài 02 | chuỗi hình học; đếm số bước | $p$, $\pi$, $\gamma$ | đúng khi có cấu trúc riêng | chọn đều chưa tính |
| Giải hệ | $(I-\gamma P_\pi)v=r_\pi$ | $p$, $\pi$, $\gamma$ | đúng $v_\pi$, mọi $\pi$ | $n^3$ mỗi lần; vô số chính sách |
| Chứng nhận | kiểm phương trình tối ưu | $p$, $\gamma$, $v$ đề xuất | tham lam theo $v$ tối ưu trên mọi $\pi$, kể cả ngẫu nhiên; theo $q_*$ không cần $p$ | cần sẵn ứng viên; phi tuyến |

- **"Vô số chính sách"** là mắt xích còn thiếu giữa "từng chính sách một" và hàng Chứng nhận. Đây chính là liên kết 5 → 6 của `storyboard-chung.md`.
- **Cột Dữ liệu:** ghi $\gamma$ thống nhất ở cả ba hàng. Bản hiện tại chỉ ghi ở hàng 2.
- **Bù số đếm** (khoảng +8):
  - bỏ câu nối "Giới hạn mỗi hàng mở hàng sau" (−7);
  - thay bằng mũi tên cong từ ô Giới hạn của mỗi hàng xuống ô Phương pháp của hàng sau. Hình nói đúng ý câu nối mà không tốn âm tiết.
  - Cách này cũng xử lý mâu thuẫn "Câu nối bỏ (N1)" ở mục "Số đếm".

### Ưu tiên 2: câu trả lời trung tâm (`L03-7-02`)

- **Dòng 4** đổi thành: "Tối ưu: phương trình phi tuyến; kiểm được, chưa giải được." (khoảng 11 âm tiết, thay cho 10). Dòng này nói cả kết quả lẫn giới hạn, khớp ô cuối của `L03-7-04`.
- **Nghĩa của $n$:** nếu nhãn mũi tên ở `L03-7-01` đã nêu "$n$ trạng thái" thì dòng 3 không cần thêm gì.
  - Có thể đổi "khoảng $\tfrac23n^3$" thành "bậc $n^3$", định tính hơn, đúng TB32.
  - Hằng số $\tfrac23$ để ở `L03-4-08`.
- **Huy hiệu ①–④** cùng màu với bốn khối của `L03-7-01`, đặt trước bốn dòng. Không tốn âm tiết và nối câu trả lời với sơ đồ.
- **Số đếm** đang 59/60. Rút dòng 2 thành "MDP hữu hạn, $\gamma<1$: hệ tuyến tính, đúng một nghiệm" (−2) để bù.

### Ưu tiên 3: câu hỏi tự kiểm tra (`L03-7-05`)

- **Câu 1** ($q_*=(4;4;1)$) và **câu 3** (hàm học được chỉ thỏa gần đúng) tốt. Mỗi câu kiểm một phân biệt hay một giả thiết, trên tình huống mới.
- **Câu 2 gần như nhắc lại `L03-6-07`… thực ra là `L03-3-07`**, vì trang đó đã trả lời trên mặt trang chuyện hệ suy biến khi $\gamma=1$. Đổi thành câu vận dụng:
  - Đề: "Với $\gamma=1$, vì sao hệ của luôn chậm suy biến, của luôn nhanh thì không?"
  - Đáp án: dưới luôn nhanh, xe chắc chắn quá nhiệt; ma trận $I-P$ có định thức $\tfrac12\ne0$.
  - Câu này kiểm giả thiết $\gamma<1$ và điều kiện thay thế (lượt kết thúc chắc chắn), dùng tên chính sách, không dùng số của ví dụ.
- **Bù số đếm:** rút dòng hộp thành "**Câu hỏi:** nêu kết quả đã dùng."
- **Tùy chọn:** mạch 5 (thứ tự bộ phận) chưa có câu nào. Nếu muốn thêm thì phải thay một câu, vì trang gần trần. Câu ôn 1 của ghi chú là ứng viên tốt: "vì sao giải hệ cho mọi chính sách tất định rồi so chưa chứng minh được tối ưu".

### Tinh chỉnh

- **`L03-7-07`:**
  - thêm "§5.1.2" vào dòng Bertsekas, vì đó là nguồn của sự tồn tại nghiệm trong ghi chú;
  - CS188 ghi "bài giảng trực tuyến" như ghi chú, vì ghi chú không có năm.
- **Mục "Câu chuyện"** ghi "Mạch không dùng số mới", trong khi câu 1 của `L03-7-05` có $(4;4;1)$. Nên ghi đúng luật: "không dùng số của ví dụ".
- **`L03-7-04`, mục "Quyết định: thêm."**: trang này là trang sửa, không phải trang mới.
- **Ngoài phạm vi mạch 7:** `storyboard-chung.md` ghi liên kết "Trùng trang chiếu" của 03.14 là `#/6/13`, `#/6/14`. Nếu `L03-6-00` ở `#/6`, thì `L03-6-12`, `L03-6-13` ứng với `#/6/12`, `#/6/13`. Cần kiểm lại khi làm G6.

---

## Kiểm trình tự NT-RL-14 cho Bài 03

| Bước | Nơi trên deck | Nhận xét |
|---|---|---|
| Mở đầu: giới hạn của Bài 02 | `L03-1-05` (chọn đều "?") | Đạt. |
| Ví dụ chung xe đua | `L03-1-06` | Đạt. `L03-1-07` (vấn đề trung tâm) nằm giữa ví dụ và ứng dụng; đây là trang khung, không trừ. |
| Ứng dụng có nguồn | `L03-1-08` (Szepesvári; Bertsekas) | Đạt. |
| Mạch khái niệm: vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | mạch 2, 3, 5, 6 (bảng TB27) | Đạt. Mạch 5 có dòng vận dụng $\gamma=0$ ở `L03-5-04`. |
| Ý tưởng kèm một bước tính tay | `L03-4-01` | Đạt. |
| Listing, rồi chạy tay hiện dần | `L03-4-02`, `-03`; `L03-4-04` … `-06` | Đạt. |
| Cài đặt (không mã) | `L03-4-07` | Đạt. |
| Hội tụ | `L03-4-08` | Đạt. |
| "Câu hỏi:" mỗi mạch | `L03-1-09`, `-2-10`, `-3-08`, `-4-09`, `-5-06`, `-6-10`, `-7-05` | Đạt. |
| Bài tập tổng hợp có lời giải, cuối mạch nội dung cuối | `L03-6-12`, `L03-6-13` | **Đạt** (đã sửa). |
| Ranh giới Bài 02 | — | Đạt. Không định nghĩa lại MDP, $v_\pi$, $q_\pi$. |
| Giả thiết $\gamma<1$, MDP hữu hạn | `L03-7-02`, `L03-7-03` | Đạt (đã sửa). |
| Tồn tại nghiệm của phương trình tối ưu chỉ dẫn nguồn | `L03-7-07` (gián tiếp) | **Chưa thấy trên mặt trang có nội dung của mạch 7.** Sửa ở `L03-7-03` hàng 4 như trên. |

Trình tự không còn chỗ lệch, nên "Mạch dẫn dắt" không bị trừ vì trình tự.

---

## Điểm trừ

1. **Ý đồ của mạch**
   - `L03-7-01` không cho biết khối sau dùng gì của khối trước.
   - `L03-7-01` và `L03-7-02` không cho biết vì sao bài đi từ một chính sách sang chính sách tốt nhất.
2. **Trả lời câu hỏi trung tâm**
   - `L03-7-02` dòng 4 thiếu giới hạn ("kiểm được, chưa giải được").
   - $n$ chưa có nghĩa.
3. **Mạch dẫn dắt**
   - Chỗ chuyển 3 → 4 thiếu lý do (`L03-7-01`).
   - "Từng chính sách một" chưa nói vì sao không đủ (`L03-7-04`).
   - Mục "Số đếm" của `L03-7-04` mâu thuẫn với mục "Mặt trang" về câu nối.
4. **Bảng phương pháp và giới hạn** (`L03-7-04`)
   - Ô Bảo đảm còn mơ hồ: "đúng", "nghiệm đúng", "tối ưu" mà không nói trên lớp chính sách nào.
   - Thiếu "không cần $p$".
   - Thiếu "vô số chính sách".
5. **Liên kết ví dụ–toán** (`L03-7-03`, `L03-7-04`)
   - $n$, $I$, $q_*$ chưa có nghĩa trên trang.
   - Hàng 4 bỏ đối số $(s)$, $(s')$.
6. **Cân bằng trực giác–chứng minh** (`L03-7-03`)
   - Hàng 2 và hàng 4 không có lý do (chuỗi Neumann; trung bình ≤ cực đại).
   - Cột Giả thiết của hàng 3 đặt "chính sách ngẫu nhiên" thành giả thiết không bỏ được, ngụ ý sai rằng chính sách ngẫu nhiên có thể tốt hơn.
7. **Câu hỏi tự kiểm tra** (`L03-7-05`)
   - Câu 2 gần như nhắc lại `L03-3-07`.
   - Mạch 5 chưa có câu nào. Đây là điểm tinh chỉnh.

## Câu hỏi cho tác giả

1. **Ký hiệu nội dòng trong ô bảng.** Cột "Công thức" là bắt buộc, nên `L03-7-03` và `L03-7-04` vượt "≤ 4 ký hiệu nội dòng" nếu ô bảng bị tính. Ô bảng có được miễn không? Báo cáo không trừ điểm chỗ này.
2. **Dòng "Bài 04: giải MDP bằng quy hoạch động." ở `L03-7-07`.** NT-RL-9 cho phép một dòng tới bài sau ở trang tài liệu; quyết định đã chốt cấm nêu tên hay số hiệu bài sau trên mặt trang. Trang "Tài liệu tham khảo" có được miễn không? Báo cáo không trừ điểm chỗ này.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy vì sao cần (chọn đều chưa tính ở `L03-7-04`), nhưng nội dung các mũi tên ở `L03-7-01` và chỗ chuyển sang chính sách tối ưu vẫn phải dựa vào kiến thức ngoài trang. |
| Trả lời câu hỏi trung tâm | 8,5 | Giữa mốc 8 và 9: định tính, đủ điều kiện Markov, dừng, hữu hạn, $\gamma<1$, khớp câu hỏi mở đầu; còn dòng 4 thiếu giới hạn và $n$ chưa có nghĩa (`L03-7-02`). |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: trình tự NT-RL-14 đã đúng và các trang nối nhau; còn chỗ chuyển 3 → 4 ở `L03-7-01` thiếu lý do. |
| Bảng phương pháp và giới hạn | 8,5 | Giữa mốc 8 và 9: đủ cột, giới hạn mỗi hàng đã mở hàng sau; còn ô Bảo đảm mơ hồ và thiếu "vô số chính sách", "không cần $p$" (`L03-7-04`). |
| Liên kết ví dụ–toán | 8 | Mốc 8: phần lớn ký hiệu có nghĩa nhờ dòng "Ký hiệu:"; còn $n$, $I$, $q_*$ và đối số ở hàng 4 của `L03-7-03` phải đoán. |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa mốc 7 và 8: chỉ phương trình kỳ vọng có lý do ("nhờ tính Markov"); nghiệm duy nhất và chứng nhận không có lý do, và hàng 3 của `L03-7-03` ghi một giả thiết gây hiểu sai. |
| Câu hỏi tự kiểm tra | 9 | Mốc 9: có câu khái niệm và câu vận dụng sang tình huống mới, mỗi câu kiểm một giả thiết hay một phân biệt; chỉ còn tinh chỉnh câu 2 của `L03-7-05`. |
