# Nhận xét của Claude CLI (thay Codex): storyboard mạch 7 "Tổng kết", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-03/storyboard.md` tại `81b77c9` cộng thay đổi chưa commit; 14 trang (L03-7-05, L03-7-00, L03-7-01, L03-7-07, L03-6-12, L03-6-13, L03-1-04, L03-7-02, L03-4-08, L03-7-03, L03-7-04, L03-6-04, L03-3-07, L03-7-06).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach7-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Trả lời câu hỏi trung tâm 8,5; Mạch dẫn dắt 9,0; Bảng phương pháp và giới hạn 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,29).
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-7-01). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
Tôi đã đọc xong storyboard, nhận xét vòng trước và các mục liên quan của ghi chú (§6, Tóm tắt chương, Câu hỏi ôn cuối chương). Báo cáo như sau.

# Nhận xét storyboard Bài 03, mạch 7 "Tổng kết" (vòng 3, `L03-7-00` … `L03-7-07`)

## Kể lại như sinh viên

*Chỉ dựa vào mục "Mặt trang" và hình dự kiến của mạch 7.*

### 1. Ý đồ của phần này

- **Bài toán:** khi biết hàm động lực, cần tìm phương trình xác định giá trị của một chính sách. Hộp "Câu hỏi:" ở `L03-7-02` và thẻ "bài toán" ở `L03-7-01` nêu điều này.
- **Vì sao cần:** cách tính của Bài 02 chỉ chạy được khi chính sách có cấu trúc riêng, nên chính sách chọn đều chưa tính được (`L03-7-04`, hàng 1).
- **Đi từ đâu tới đâu:** sơ đồ `L03-7-01` cho thấy bốn bước nối nhau.
  - Tách bước đầu và dùng tính Markov thì được phương trình Bellman kỳ vọng.
  - Gom $n$ phương trình của $n$ trạng thái thành một hệ tuyến tính, giải hệ này.
  - So mọi chính sách để có phương trình tối ưu.
  - Còn lại một ô nét đứt: "chưa có cách tìm ứng viên".

**Chỗ không kể lại được:**
- **Khối 4 dùng gì của khối 3:** không rút ra được từ trang chiếu (`L03-7-01`, nhãn 3→4). Nhãn "so mọi chính sách; trung bình ≤ cực đại" nói vì sao phải sang khối 4 và nêu một bất đẳng thức một bước. Nhãn không nói bất đẳng thức một bước ấy thành bất đẳng thức giữa các giá trị nhờ kết quả nào của khối 3. Kết quả cần là nghiệm duy nhất và nghịch đảo không âm.
- **Huy hiệu ①–④ ở `L03-7-02` gán sai khối.** Dòng 1 (phương trình kỳ vọng) mang ①, trùng màu khối "Giá trị khi biết p". Dòng 2 và dòng 3 cùng thuộc khối "Giải hệ tuyến tính" mà mang hai màu khác nhau. Sinh viên đối chiếu màu sẽ nối sai.

### 2. Các phương pháp

**Cách tính của Bài 02** (`L03-7-04`, hàng 1)
- **Ý tưởng:** tính riêng từng chính sách theo cấu trúc của nó.
- **Từng bước:** "chuỗi" là chuỗi gì, "đếm số bước" là đếm cái gì: không rút ra được từ trang chiếu (`L03-7-04`). Sinh viên phải nhớ lại `L03-1-05`.
- **Giới hạn:** chọn đều chưa tính được. Đọc được.

**Giải hệ** (`L03-7-03` hàng 1–2, `L03-7-04` hàng 2)
- **Ý tưởng:** viết phương trình Bellman tại mọi trạng thái thành một hệ tuyến tính rồi giải một lần.
- **Từng bước:** từ $p$ và $\pi$ lập ma trận chuyển và vector thưởng một bước (dòng "Ký hiệu:"), lập $I-\gamma P_\pi$, rồi giải hệ.
- **Vì sao đúng:**
  - tính Markov và tính dừng làm phương trình đúng (`L03-7-02`);
  - hữu hạn và $\gamma<1$ cho đúng một nghiệm;
  - chuỗi Neumann cho biết nghiệm là tổng thưởng kỳ vọng của từng bước, đã chiết khấu (`L03-7-03`, hàng 2).
- **Khác Bài 02:** dùng được cho mọi chính sách, nhưng mỗi lần tốn bậc $n^3$, và có vô số chính sách. Đọc được nhờ nghĩa của $n$ ở `L03-7-01`.

**Chứng nhận** (`L03-7-03` hàng 4, `L03-7-04` hàng 3)
- **Ý tưởng:** có sẵn một $v$; nếu $v$ thỏa đúng phương trình tối ưu thì $v=v_*$, và chọn tham lam theo $v$ là tối ưu.
- **Từng bước:** ở mỗi trạng thái, lấy cực đại theo hành động của kỳ vọng "thưởng cộng giá trị kế đã chiết khấu", rồi so với $v(s)$. Công thức đã đủ đối số nên đọc được.
- **Vì sao phủ được mọi chính sách:** nửa đầu đọc được: một bước, trung bình không vượt cực đại (`L03-7-01`). Nửa sau, tức vì sao bất đẳng thức một bước kéo theo $v_{\pi'}\le v$, không rút ra được từ trang chiếu (`L03-7-01`, `L03-7-03`).
- **"Tối ưu, kể cả ngẫu nhiên"** (`L03-7-04`, ô Bảo đảm) đọc được hai cách:
  - chính sách được chứng nhận có thể là ngẫu nhiên;
  - chính sách được chứng nhận hơn mọi chính sách, kể cả chính sách ngẫu nhiên.

  Chỉ nghĩa thứ hai đúng ý.
- **Khác giải hệ:** phủ mọi chính sách bằng một phép kiểm, nhưng cần sẵn ứng viên, và phương trình phi tuyến.

### 3. Các công thức chính

- **$v_\pi=r_\pi+\gamma P_\pi v_\pi$** (`L03-7-03`, hàng 1): đọc được.
  - $r_\pi$ là thưởng một bước dưới $\pi$, $P_\pi$ là ma trận chuyển, $\gamma$ chiết khấu phần sau.
  - $P_\pi v_\pi$ là giá trị kế lấy trung bình; ý này phải suy từ phép nhân ma trận, chấp nhận được.
- **$(I-\gamma P_\pi)^{-1}r_\pi=\sum_k\gamma^kP_\pi^kr_\pi$** (hàng 2): đọc được, có một bước suy.
  - Số hạng thứ $k$ là thưởng kỳ vọng ở bước $k$, nhân $\gamma^k$.
  - Ý "$P_\pi^k$ là chuyển sau $k$ bước" phải tự suy. Chấp nhận được ở mạch tổng kết.
- **$v_*(s)=\sup_{\pi\in\Pi}v_\pi(s)$** (hàng 3): đọc được.
  - Cận trên lấy riêng ở từng $s$.
  - $\Pi$ không được nhắc là "mọi chính sách, kể cả ngẫu nhiên"; ý này chỉ xuất hiện gián tiếp ở `L03-7-04`.
- **$v(s)=\max_a\sum p(s',r\mid s,a)[r+\gamma v(s')]\Rightarrow v=v_*$** (hàng 4): đọc được.
  - Cực đại theo hành động thay cho trung bình theo $\pi$.
  - Tầng phản hồi vẫn là trung bình theo $p$.
  - Kết luận gồm cả chính sách tham lam.
- **Bậc $n^3$** (`L03-7-02`): $n$ là số trạng thái, nhờ nhãn mũi tên 2→3 ở `L03-7-01`. Đọc được.

Tóm lại: ý 3 gần như làm được đủ. Ý 1 và ý 2 còn hai chỗ không rút ra được: nhãn 3→4 và nghĩa huy hiệu ở `L03-7-02`.

---

## Đề xuất lần trước: đã làm gì, làm tốt đến đâu

| Đề xuất vòng trước | Trạng thái | Nhận xét |
|---|---|---|
| `L03-7-01`: thẻ vai trò, nhãn trên ba mũi tên, ô nét đứt | **Đã làm, tốt** | Sơ đồ nay khớp chuỗi bài toán → thuật toán chính → cải tiến, và cho $n$ nghĩa. Còn ba điểm: nhãn 3→4 chưa nói khối 4 dùng gì của khối 3; câu nối cũ nay thừa; mục "Số đếm" chưa đo lại (xem dưới). |
| `L03-7-03` hàng 3: bỏ "chính sách ngẫu nhiên" khỏi cột Giả thiết | **Đã làm, đúng** | Khớp ghi chú dòng 921: có chính sách tất định tối ưu. |
| `L03-7-03` hàng 4: đủ đối số, kết luận "tham lam theo $v$ tối ưu", nguồn tồn tại | **Đã làm** | Nguồn đặt ở cột "Giả thiết không được bỏ" thì sai nghĩa; giả thiết thật "$v$ thỏa đúng" lại vắng. Xem ưu tiên 1. |
| `L03-7-03` hàng 2: chuỗi Neumann | **Đã làm, tốt** | Mang được lý do của nghiệm duy nhất. |
| Rút dòng "Ký hiệu:" | **Đã làm** | "chuyển, thưởng một bước" hơi cụt nhưng đủ nghĩa. |
| `L03-7-04`: "vô số chính sách", $\gamma$ ở cả ba hàng, Bảo đảm "mọi $\pi$" | **Đã làm, tốt** | Mắt xích hàng 2 → hàng 3 đã rõ. |
| `L03-7-04`: "kể cả ngẫu nhiên" sang ô Bảo đảm | **Đã làm, nhưng mơ hồ** | Xem phần 2 ở trên. |
| `L03-7-04`: "chuỗi hình học", "đúng khi có cấu trúc riêng" | **Chưa làm** | Hàng 1 vẫn phải đoán. |
| `L03-7-04`: "không cần $p$" | **Chủ ý không làm** | Hợp lý: ý này đã có ở `L03-6-04`, trang đang ở 58/60. |
| `L03-7-04`: mũi tên cong thay câu nối | **Đã làm** | Còn rủi ro khi vẽ (xem ưu tiên 2). Mâu thuẫn "Câu nối bỏ" đã hết. |
| `L03-7-02`: dòng 4 "kiểm được, chưa giải được"; "bậc $n^3$"; rút dòng 2 | **Đã làm** | Câu trả lời nay định tính và có giới hạn. |
| `L03-7-02`: huy hiệu ①–④ | **Đã làm, nhưng gán sai** | Bốn dòng không ứng một-một với bốn khối. Xem ưu tiên 1. |
| `L03-7-05`: thay câu 2 | **Đã làm, theo phương án tùy chọn** (câu ôn 1 của ghi chú) | Thêm được một câu cho mạch 5. Cách viết "vì sao chưa đủ?" làm mất độ chính xác của câu gốc trong ghi chú (xem ưu tiên 2). Không còn câu nào kiểm $\gamma<1$ hay tính Markov. |
| `L03-7-07`: Bertsekas §5.1.2; CS188 "bài giảng trực tuyến" | **Đã làm** | |
| "Câu chuyện": "không dùng số của ví dụ" | **Đã làm ở mạch 7** | `storyboard-chung.md` dòng 77 vẫn ghi "Mạch 7 không dùng số mới". |
| `L03-7-04` "Quyết định: sửa" | **Đã làm** | |
| `#/6/13`, `#/6/14` của 03.14 (ngoài mạch) | **Chưa làm** | `storyboard-chung.md` dòng 13 vẫn ghi như cũ. Kiểm ở G6. |

---

## Góp ý theo trang (xếp theo mức ưu tiên)

### Ưu tiên 1: các chỗ sinh viên chưa kể lại được

**`L03-7-02`: sửa cách gán huy hiệu.** Bốn dòng của câu trả lời không ứng với bốn khối của sơ đồ.
- Đặt ① cạnh hộp "Câu hỏi:", vì câu hỏi chính là khối "bài toán".
- Dòng 1 mang ② (phương trình kỳ vọng).
- Dòng 2 và dòng 3 cùng mang ③ (giải hệ tuyến tính). Một huy hiệu cao hai dòng, hoặc lặp ③.
- Dòng 4 mang ④.
- Huy hiệu không tốn âm tiết. Màu nói đúng: khối nào trả lời phần nào của câu hỏi.

**`L03-7-01`: nhãn 3→4 nói khối 4 dùng gì của khối 3.** Đây là chỗ duy nhất còn lại của ý đồ mà sinh viên không kể được, và cũng là ý tưởng chứng minh còn thiếu của Định lý 03.17.
- Nhãn hai dòng, hiện dần:
  - dòng trên: "so mọi chính sách" (4 âm tiết, dưới ngưỡng tính);
  - dòng dưới: "trung bình không vượt cực đại, nghịch đảo không âm" (khoảng 12 âm tiết).
- Viết "không vượt" thay cho "≤": luật cấm thay chữ bằng ký hiệu để vừa trần, và ghi chú dòng 903 dùng đúng chữ này.
- Vế "nghịch đảo không âm" nối thẳng tới chuỗi Neumann ở hàng 2 của `L03-7-03`: mọi số hạng $\gamma^kP_\pi^k$ không âm.
- **Bỏ câu nối** "Bốn khối, mỗi khối dùng kết quả của khối trước."
  - Câu dài 10 chữ, vượt quy ước câu nối ≤ 8 chữ của `storyboard-chung.md`.
  - Nay nó lặp đúng việc ba nhãn mũi tên đã làm.
  - Bỏ được khoảng 11 âm tiết, đủ bù cho nhãn mới.
- **Mục "Số đếm" cần đo lại.** Mục đang ghi "10 (đo; 0 ký hiệu nội dòng)", nhưng nhãn 2→3 có hai lần $n$, và chính mục này cộng thêm "khoảng +30".
  - Ước lượng sau khi sửa: nhãn khoảng 6 + 8 + 12 + 6 = 32, cộng 2 ký hiệu nội dòng. Khoảng 34/60.

**`L03-7-03` hàng 4: đặt nguồn tồn tại đúng cột, thêm giả thiết thật.**
- Cột "Giả thiết không được bỏ" ghi: "hữu hạn, $\gamma<1$, $v$ thỏa đúng".
  - Đây đúng là giả thiết của Định lý 03.17 (ghi chú dòng 881).
  - Câu 3 của `L03-7-05` kiểm chính giả thiết này. Đặt nó vào bảng thì sinh viên trả lời câu 3 bằng cách chỉ vào ô.
- Cột "Kết quả" ghi: "Chứng nhận tối ưu (nghiệm tồn tại: Szepesvári 2010)".
  - Sự tồn tại nghiệm là một kết quả được dẫn nguồn, không phải giả thiết. Để ở cột Giả thiết thì ngụ ý người dùng phải tự giả định nó.
- Số đếm: chuyển chữ giữa hai ô không đổi số đếm. "$v$ thỏa đúng" thêm khoảng 3, tức 54 → 57/60.
- **Bố cục:** ô công thức của hàng 4 rất dài trong bảng ba cột. Có thể chuyển vế "tham lam theo $v$ tối ưu" sang ô Kết quả, ô Công thức chỉ giữ "$\dots\Rightarrow v=v_*$". Dựng thử ở 1280×720 trước khi chốt.

**`L03-7-04` hàng 3: ô Bảo đảm nói rõ chính sách nào tối ưu, so với lớp nào.**
- Đổi "tối ưu, kể cả ngẫu nhiên" (6 âm tiết) thành "tham lam theo $v$: ≥ mọi $\pi$, kể cả ngẫu nhiên"?
  - Câu đó dùng "≥" nên phạm luật. Thay bằng: "tham lam theo $v$ hơn mọi $\pi$" (khoảng 6 âm tiết, 2 ký hiệu).
  - Ý "kể cả ngẫu nhiên" khi đó do câu 2 của `L03-7-05` và hàng 2 ("vô số chính sách") gánh.
- **Hàng 1 bớt phải đoán, trong trần 60:**
  - "Quy tắc: chuỗi hình học; đếm bước" (+1);
  - "Bảo đảm: đúng khi có cấu trúc riêng" (+2).
  - Bù: bỏ "mỗi lần" ở ô Giới hạn hàng 2 ("$n^3$; vô số chính sách", −2). Ý "mỗi chính sách một lần giải" đã có ở cột Dữ liệu ($\pi$ là đầu vào).

### Ưu tiên 2: dẫn dắt và câu hỏi

**`L03-7-05` câu 2: trả lại độ chính xác của câu gốc.**
- Ghi chú (dòng 1059) hỏi vì sao cách đó "chưa chứng minh được $\pi_1$ tối ưu trên $\Pi$". Mặt trang hỏi "vì sao chưa đủ?". Câu hỏi khi đó có hai đáp án khác nhau:
  - "tốn $\lvert\mathcal A\rvert^n$ lần giải": chi phí;
  - "bảng không phủ chính sách ngẫu nhiên": phạm vi, là đáp án muốn kiểm.
- Còn một điểm tế nhị: ghi chú dòng 921 dẫn nguồn rằng có chính sách tất định tối ưu. Sinh viên đọc kỹ có thể đáp "thật ra là đủ". Câu hỏi cần nói rõ là đủ cho việc *chứng minh bằng công cụ của bài*.
- **Đề:** "Giải hệ mọi chính sách tất định rồi so: vì sao chưa chứng minh tối ưu trên mọi $\pi$?" (+5).
- **Bù:** câu 1 bỏ "chúng" (−1). Bỏ "Hàm" ở câu 3, viết "Giá trị học được thỏa gần đúng phương trình tối ưu; …" (−1). Tổng khoảng 60/60, cần đo lại.
  - Nếu vượt: rút hộp thành "**Câu hỏi:** nêu kết quả dùng." (−1).
- **Ghi chú diễn giả** nêu cả hai ý:
  - Định lý 03.17 phủ cả hình vuông chính sách;
  - nếu dùng kết quả tồn tại chính sách tất định tối ưu (chỉ dẫn nguồn) thì phép so là đủ nhưng tốn $\lvert\mathcal A\rvert^n$ lần giải.

**`L03-7-05`: các giả thiết ở dòng 1–2 của câu trả lời không còn câu nào kiểm.** Đây là tinh chỉnh, không bắt buộc.
- Cả ba câu đều thuộc mạch 5–6. Tính Markov và $\gamma<1$, hai điều kiện chính của câu trả lời trung tâm, không có câu tự kiểm tra ở mạch tổng kết.
- Trang đã ở trần nên chỉ có thể *thay*, không thêm.
- Nếu muốn, câu 3 đổi thành một câu kiểm hai giả thiết cùng lúc. Ví dụ: "Ô rời rạc hóa mất tính Markov; giá trị học được thỏa gần đúng: dòng nào ở trang câu trả lời còn đúng?" Câu này dài, phải đo.
- Giữ nguyên câu 3 cũng chấp nhận được: mạch 2 và mạch 3 đã có "Câu hỏi:" riêng.

**`L03-7-04`: đường đi của mũi tên cong.**
- Mũi tên từ ô Giới hạn (cột 5) về ô Phương pháp (cột 1) của hàng sau sẽ cắt ngang ba cột giữa.
- **Cách vẽ:** đường cong mảnh chạy trong khe giữa hai hàng (padding hàng khoảng 12 px), hiện cùng fragment của hàng sau, đầu mũi tên chạm cạnh trên ô Phương pháp.
- Dựng thử ở 1280×720. Nếu đường cắt chữ, thay bằng hai huy hiệu cùng số: một ở cuối ô Giới hạn, một ở đầu ô Phương pháp hàng sau. Luật NT25 cấm phân biệt chỉ bằng màu, nên huy hiệu phải có số.

**`L03-7-02` dòng 4: thống nhất cách gọi giới hạn.**
- Cùng một giới hạn đang có bốn cách gọi:
  - `L03-6-13`: "chưa có cách giải phương trình tối ưu";
  - `L03-7-01`: "chưa có cách tìm ứng viên";
  - `L03-7-02`: "kiểm được, chưa giải được";
  - `L03-7-04`: "cần sẵn ứng viên".
- Đề xuất cho dòng 4: "Tối ưu: phi tuyến; kiểm được ứng viên, chưa tìm được." (11 âm tiết, bằng hiện tại).
  - "kiểm được" có tân ngữ.
  - "chưa tìm được" khớp ô nét đứt và ô Giới hạn.

### Tinh chỉnh

- **`L03-7-00`:** dòng từ khóa có thể thêm "nghiệm duy nhất" thành cụm thứ năm, vì mạch 3 hiện không có cụm riêng. Không bắt buộc.
- **`L03-7-03` hàng 3:** có thể ghi "$\Pi$: mọi chính sách" vào ô Kết quả, nếu còn chỗ sau khi sửa hàng 4. Ý này cũng có thể để ghi chú diễn giả; trang không vì thế mà sai.
- **`storyboard-chung.md`:** dòng 77 ("không dùng số mới") và dòng 13 (`#/6/13`, `#/6/14`) chưa theo kịp mạch 7. Sửa ở G6.

---

## Kiểm trình tự NT-RL-14 cho Bài 03

| Bước | Nơi trên deck | Nhận xét |
|---|---|---|
| Mở đầu: giới hạn của Bài 02 | `L03-1-05` (chọn đều "?") | Đạt; `L03-7-04` hàng 1 nhắc lại đúng giới hạn này. |
| Ví dụ chung xe đua | `L03-1-06` | Đạt. `L03-1-07` (vấn đề trung tâm) là trang khung, không trừ. |
| Ứng dụng có nguồn | `L03-1-08` (Szepesvári 2010; Bertsekas 2020) | Đạt. |
| Mạch khái niệm: vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | mạch 2, 3, 5, 6 (bảng TB27) | Đạt. |
| Ý tưởng kèm một bước tính tay | `L03-4-01` | Đạt. |
| Listing, rồi chạy tay hiện dần | `L03-4-02`, `-03`; `L03-4-04` … `-06` | Đạt. |
| Cài đặt (không mã) | `L03-4-07` | Đạt. |
| Hội tụ | `L03-4-08` | Đạt. |
| "Câu hỏi:" mỗi mạch | `L03-1-09`, `-2-10`, `-3-08`, `-4-09`, `-5-06`, `-6-10`, `-7-05` | Đạt. |
| Bài tập tổng hợp có lời giải, cuối mạch nội dung cuối | `L03-6-12`, `L03-6-13` | Đạt. |
| Ranh giới Bài 02 | mạch 7 | Đạt. MDP, $v_\pi$, $q_\pi$ chỉ được dùng; hàng 3 của `L03-7-03` là định nghĩa của Bài 03. |
| Giả thiết $\gamma<1$, MDP hữu hạn | `L03-7-02`, `L03-7-03` | Đạt. Hàng 1 khớp Định lý 03.5; hàng 2–4 khớp Định lý 03.10, Định nghĩa 03.14, Định lý 03.17. |
| Tồn tại nghiệm của phương trình tối ưu chỉ dẫn nguồn | `L03-7-03` hàng 4; `L03-7-07` | **Đạt về nội dung**, nhưng đặt sai cột (xem ưu tiên 1). |

Trình tự không lệch chỗ nào. "Mạch dẫn dắt" không bị trừ vì trình tự.

---

## Điểm trừ

1. **Ý đồ của mạch**
   - `L03-7-01`: nhãn 3→4 không nói khối 4 dùng gì của khối 3.
   - `L03-7-02`: huy hiệu ①–④ gán sai khối.
2. **Trả lời câu hỏi trung tâm** (`L03-7-02`)
   - Huy hiệu làm câu trả lời nối sai với sơ đồ.
   - Dòng 4 "kiểm được" thiếu tân ngữ và gọi giới hạn khác các trang kề.
3. **Mạch dẫn dắt**
   - `L03-7-01`: câu nối vượt 8 chữ và nay thừa.
   - `L03-7-04`: mũi tên cong có rủi ro cắt chữ. Là tinh chỉnh.
4. **Bảng phương pháp và giới hạn** (`L03-7-04`)
   - Hàng 1 "chuỗi; đếm số bước", "đúng, cấu trúc riêng" phải đoán.
   - Hàng 3 "tối ưu, kể cả ngẫu nhiên" đọc được theo hai nghĩa.
5. **Liên kết ví dụ–toán** (`L03-7-03`)
   - $\Pi$ chưa được nhắc nghĩa.
   - Nghĩa "chuyển sau $k$ bước" của $P_\pi^k$ phải tự suy. Là tinh chỉnh.
6. **Cân bằng trực giác–chứng minh** (`L03-7-01`, `L03-7-03`)
   - Chứng nhận tối ưu chỉ có nửa lý do (trung bình không vượt cực đại); thiếu "nghịch đảo không âm".
   - Nguồn tồn tại nghiệm đặt ở cột Giả thiết.
7. **Câu hỏi tự kiểm tra** (`L03-7-05`)
   - Câu 2 "vì sao chưa đủ?" có hai đáp án khác nhau.
   - Không câu nào kiểm $\gamma<1$ hay tính Markov. Là tinh chỉnh.

## Câu hỏi cho tác giả

1. **Ký hiệu nội dòng trong ô bảng** (còn mở từ vòng trước). `L03-7-03` và `L03-7-04` có cột công thức bắt buộc, nên vượt "≤ 4 ký hiệu nội dòng" nếu ô bảng bị tính. Ô bảng có được miễn không? Báo cáo không trừ điểm chỗ này.
2. **Dòng "Bài 04: giải MDP bằng quy hoạch động." ở `L03-7-07`** (còn mở). NT-RL-9 cho phép một dòng tới bài sau ở trang tài liệu, còn quyết định đã chốt cấm nêu tên hay số hiệu bài sau trên mặt trang. Trang "Tài liệu tham khảo" có được miễn không? Báo cáo không trừ điểm chỗ này.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: sơ đồ `L03-7-01` có vai trò, nhãn mũi tên và ô giới hạn, nên mục đích và lý do kể được từ trang. Còn hai chỗ "không rút ra được": nhãn 3→4 và huy hiệu ở `L03-7-02`. |
| Trả lời câu hỏi trung tâm | 8,5 | Giữa mốc 8 và 9: câu trả lời ở `L03-7-02` định tính, đủ điều kiện, có giới hạn và khớp câu hỏi mở đầu. Huy hiệu gán sai khối, và dòng 4 gọi giới hạn khác các trang kề. |
| Mạch dẫn dắt | 9 | Mốc 9: trình tự NT-RL-14 đúng, mỗi trang đẩy câu trả lời thêm một bước. Câu nối thừa ở `L03-7-01` và đường đi mũi tên ở `L03-7-04` chỉ là tinh chỉnh. |
| Bảng phương pháp và giới hạn | 8,5 | Giữa mốc 8 và 9: đủ bốn cột, giới hạn mỗi hàng mở hàng sau và ô cuối mở bước kế tiếp. Còn hàng 1 phải đoán và ô Bảo đảm hàng 3 có hai nghĩa (`L03-7-04`). |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi ký hiệu chính đã có nghĩa ($n$ ở `L03-7-01`, $P_\pi$, $r_\pi$ ở dòng "Ký hiệu:"). Còn $\Pi$ và nghĩa của $P_\pi^k$ ở `L03-7-03` phải tự suy. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: phương trình kỳ vọng có "nhờ tính Markov", nghiệm duy nhất có chuỗi Neumann. Chứng nhận mới có nửa lý do: thiếu "nghịch đảo không âm" ở nhãn 3→4 của `L03-7-01`. |
| Câu hỏi tự kiểm tra | 8,5 | Giữa mốc 8 và 9: có câu khái niệm và câu vận dụng sang tình huống mới. Câu 2 của `L03-7-05` viết "vì sao chưa đủ?" nên có hai đáp án, không còn kiểm đúng một phân biệt. |
