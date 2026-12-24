# Nhận xét của Claude CLI (thay Codex): storyboard mạch 1 "Mở đầu", Bài 03 (2026-12-24)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-03/storyboard.md` tại `81b77c9` cộng thay đổi chưa commit; 15 trang (L03-1-01, L03-1-02, L03-1-03, L03-1-04, L03-1-05, L03-1-06, L03-1-07, L03-1-08, L03-1-09, L03-2-04, L03-3-03, L03-2-08, L03-4-01, L03-7-07, L03-2-07).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach1-2026-12-24-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,25).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 1 "Mở đầu", Bài 03: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L03-1-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Hiểu trực quan thuật toán; Mạch dẫn dắt; Trực quan hóa; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán. "Ý đồ của mạch" và "Hiểu trực quan thuật toán" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mục "Mặt trang" và hình dự kiến. "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.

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
# Nhận xét storyboard mạch 1 "Mở đầu", Bài 03 (vòng 3, sau chỉnh sửa)

## Kể lại như sinh viên

*Chỉ dựa vào mục "Mặt trang" và hình dự kiến của `L03-1-01` … `L03-1-09`.*

### 1. Ý đồ của phần này

"Ở Bài 02, trên xe đua, giá trị của $\pi_1$ được tính bằng chuỗi hình học và giá trị của luôn nhanh được tính bằng liệt kê. Ô của chính sách chọn đều vẫn là '?', ghi 'chưa tính được'. Bài này đặt bài toán *đánh giá chính sách*: biết $p$, $\pi$, $\gamma$, tính $v_\pi$ ở mọi trạng thái, và hỏi phương trình nào xác định giá trị đó. Phép tính cuối mạch cho thấy lý do cần một cách mới. Dưới $\pi_1$, phân phối trạng thái giữ $(\tfrac12,\tfrac12)$ và thưởng kỳ vọng giữ $1{,}5$ từ bước thứ hai. Dưới chọn đều, phân phối trôi và thưởng kỳ vọng đi $1{,}5;\ 0;\ -\tfrac3{16}$."

Những chỗ tôi chưa kể được:
- **$\gamma$ của bảng giá trị:** không rút ra được từ trang chiếu (`L03-1-05`, `L03-1-06`). Dòng đầu nay đã có $\gamma$ là đầu vào, nhưng giá trị $\gamma=\tfrac12$ của các số $3{,}5$, $-\tfrac23$, $-10$ vẫn chỉ nằm ở ghi chú diễn giả.
- **Vì sao liệt kê không dùng được cho chọn đều:** không rút ra được từ trang chiếu (`L03-1-05`, `L03-1-06`).
  - Cạnh "quay lại Mát" được tô ở `L03-1-06`, nhưng không trang nào nói liệt kê đếm cái gì: số bước ở lại Mát.
  - Cũng không trang nào nói vì sao cạnh quay lại làm hỏng cách đếm đó.
  - Tiêu đề `L03-1-09` hứa trả lời "vì sao cách tính của Bài 02 không đủ", nhưng dòng "Kết luận:" chỉ trả lời cho chuỗi hình học.
- **Nối "Kết luận" với tên phương pháp:** tôi phải tự ghép "$\pi_1$ giữ thưởng kỳ vọng" ở `L03-1-09` với chữ "chuỗi hình học" ở cột "Ở Bài 02" của `L03-1-05`. Không có chỗ nào nói chuỗi hình học *cần* thưởng kỳ vọng không đổi.
- **Vì sao câu trả lời là một phương trình:** nay kể được nhờ luận điểm ở bìa và nhãn mũi tên "mỗi trạng thái một phương trình" ở `L03-1-04`. Vòng trước chỗ này còn thiếu.

### 2. Phương pháp xuất hiện trong mạch

**(a) Đặc tả bài toán đánh giá chính sách (`L03-1-05`).**
- Ý tưởng: một bài toán chung cho mọi chính sách, thay cho mỗi chính sách một cách tính riêng.
- Kể được: đầu vào là $p$, $\pi$, $\gamma$; đầu ra là $v_\pi$ ở mọi trạng thái, khớp với hai cột $v(\mathrm M)$, $v(\mathrm N)$ của bảng.
- Khác cách cũ ở chỗ: cột "Ở Bài 02" cho thấy mỗi hàng dùng một cách riêng.
- Còn phải đoán: các số trong bảng ứng với $\gamma$ nào.

**(b) Chuỗi hình học và liệt kê (Bài 02).**
- Chuỗi hình học: hàng $\pi_1$ của hình ở `L03-1-09` cho thấy phân phối và thưởng kỳ vọng đứng yên từ bước 1. Nhờ đó tôi đoán được cấu trúc mà chuỗi hình học dựa vào, nhưng chỉ là đoán.
- Liệt kê: chỉ có tên. Liệt kê theo đại lượng nào, và vì sao chọn đều phá được nó: không rút ra được từ trang chiếu (`L03-1-05`, `L03-1-06`).

**(c) Tính thưởng kỳ vọng từng bước qua phân phối trạng thái (`L03-1-09`).**
- Ý tưởng: thưởng kỳ vọng của một bước là trung bình thưởng kỳ vọng ở từng trạng thái, trọng số là xác suất xe đang ở đó.
- Bước sang $S_1$: hai mũi tên trên hình ("chậm ½ → M", "nhanh ½ → M ½, N ½") cho ra Mát $\tfrac34$, Nóng $\tfrac14$. Kể được tại chỗ; vòng trước thì không.
- Thưởng mỗi trạng thái: chú thích góc ghi "Mát: 1,5", "Nóng: −4,5", nhưng đường tính ($\tfrac12\cdot1+\tfrac12\cdot2$; $\tfrac12\cdot1+\tfrac12\cdot(-10)$) phải lật lại hình ở `L03-1-06`.
- Cộng có trọng số được $0$.
- Bước sang $S_2$ (M ⅝, N ¼, Q ⅛): không có mũi tên nào, nên ⅝ và ⅛ là số không có đường tính (`L03-1-09`). Hình ghi $-0{,}19$, hiển thị ghi $-\tfrac3{16}$, hai dạng số khác nhau.
- Chỉ số "bước": hình đánh cột 0, 1, 2 (trạng thái $S_t$), còn dòng "Kết luận:" nói "từ bước hai" (phần thưởng $R_2$). Tôi phải tự quy đổi.

**(d) Nhìn trước một bước (`L03-1-08`).**
- Kể được: với một quy tắc cố định, giá trị hôm nay bằng lãi hôm nay cộng giá trị ngày mai. Backgammon có cùng khuôn: thắng thua cộng giá trị thế kế. Khuôn này khớp luận điểm ở bìa.
- Còn phải tự nối: xe đua có cùng khuôn đó, vì trang không có cột hay hình nào cho xe đua.

**(e) Giải hệ Bellman (thuật toán chính).** Ở mạch 1 chỉ có tên (mục tiêu 3, khối "Giải hệ tuyến tính"). Nhãn mũi tên "mỗi trạng thái một phương trình" nay cho biết vì sao lại là một *hệ*. Với mạch mở đầu như vậy là đủ.

### 3. Công thức xuất hiện trong mạch

| Công thức (trang) | Kể lại | Chỗ thiếu |
|---|---|---|
| $G_t=R_{t+1}+\gamma G_{t+1}$ (`L03-1-02`) | Lợi tức bằng thưởng bước kế cộng chiết khấu nhân lợi tức từ bước sau. Dòng khóa màu cho biết từng số hạng là thưởng hay chiết khấu. | Đủ cho trang nhắc lại. |
| $v_\pi$, $q_\pi$ (`L03-1-02`) | Kỳ vọng lợi tức từ $s$ (và hành động đầu $a$) khi đi theo $\pi$. | $\mathbb E_\pi$ lấy theo những gì (chính sách chọn, $p$ phản hồi): không rút ra được từ trang chiếu (`L03-1-02`). Chấp nhận được ở trang nhắc lại. |
| Kỳ vọng toàn phần (`L03-1-02`) | Nay có tên. Kỳ vọng của $X$ bằng trung bình các kỳ vọng có điều kiện theo $Y$, trọng số $\Pr(Y=y)$. | $X$, $Y$ là gì trong bài: chỉ một nửa ở `L03-1-09` (nhãn $\Pr(S_1=\cdot)$). Thừa số $1{,}5$, $-4{,}5$ chưa có nhãn $\mathbb E[R_2\mid S_1=\cdot]$, nên phải đoán chỗ khớp với $\mathbb E[X\mid Y=y]$. |
| $r(s,a)$, $p(s'\mid s,a)$ (`L03-1-02`, dòng 2 của hiển thị 2) | Thưởng kỳ vọng một bước; xác suất sang $s'$ (cộng dồn theo $r$). | Đứng dưới nhãn "Kỳ vọng toàn phần:" nhưng không phải kỳ vọng toàn phần. Không được dùng ở chỗ nào trong mạch 1. |
| $\mathbb E[R_2]=\tfrac34\cdot1{,}5+\tfrac14\cdot(-4{,}5)=0$; $\mathbb E[R_3]=-\tfrac3{16}$ (`L03-1-09`) | Xác suất ở Mát, ở Nóng sau một bước nhân thưởng kỳ vọng ở đó, cộng lại. | $\tfrac58$ không có đường tính; nghĩa của $1{,}5$, $-4{,}5$ chỉ có ở chú thích góc. |
| Luận điểm bìa (`L03-1-01`) | Giá trị bằng kỳ vọng của thưởng một bước cộng giá trị chiết khấu của trạng thái kế. | Đủ. |

### Những chỗ cần sửa trước hết
1. Lý do cách liệt kê hỏng (`L03-1-05`, `L03-1-06`), và dòng "Kết luận:" ở `L03-1-09` phải nêu tên phương pháp mà nó bác bỏ.
2. Đưa $\gamma=\tfrac12$ lên mặt trang `L03-1-05`.
3. Hoàn tất phần ghép công thức với số ở `L03-1-09`: nhãn $\mathbb E[R_2\mid S_1=\cdot]$, quy ước chỉ số bước, mũi tên cho ⅝, ⅛.

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trang | Đã làm | Đánh giá |
|---|---|---|---|
| Dòng "Kết luận:" sau phép tính $\mathbb E[R_2]$ | `L03-1-09` | Có, viết khác | Câu "$\pi_1$ giữ thưởng kỳ vọng từ bước hai, chọn đều thì không" đúng, đi cùng hình. Nhưng câu không nêu "chuỗi hình học", nên mối nối với `L03-1-05` vẫn phải đoán. |
| Hình A (thanh phân phối theo bước) | `L03-1-09` | Có | Đây là cải thiện lớn nhất của vòng này. Hai hàng $\pi_1$ / chọn đều, mũi tên cho ¾ và ¼, chú thích góc: quá trình chính của mạch nay được vẽ. Còn thiếu nhãn chỉ số $R_{t+1}$, mũi tên cho cột 2, và $-0{,}19$ lệch dạng với $-\tfrac3{16}$. |
| Nhãn `\underbrace` cho hiển thị | `L03-1-09` | Một nửa | Có nhãn $\Pr(S_1=\cdot)$; chưa có nhãn $\mathbb E[R_2\mid S_1=\cdot]$. |
| Dòng khóa màu (NT25) | `L03-1-02` | Có | Đúng ý. Nhưng nhãn "Màu:" không nằm trong danh sách nhãn được phép (xem góp ý). |
| Tên "kỳ vọng toàn phần" | `L03-1-02` | Có | Tốt. Nhưng dòng $r(s,a)$, $p(s'\mid s,a)$ ghép vào cùng hiển thị làm nhãn sai nghĩa. |
| Bỏ dòng "Ký hiệu:"; $v=0$ lên hình; thứ tự $(\mathrm M;\mathrm N)$ về mạch 3 | `L03-1-02`, `L03-1-06` | Có | Tốt. $\mathrm Q$ nay có nghĩa tại chỗ. |
| Kiểm bề rộng hiển thị 1 | `L03-1-02` | Không | Vẫn ba đẳng thức trên một dòng; hiển thị 2 nay thêm một dòng. |
| "nghiệm duy nhất khi $\gamma<1$" | `L03-1-03` | Không | Nit; 58/60 nên chỉ còn chỗ cho 2 âm tiết. |
| Số mạch dưới khối, nhãn mũi tên 2 → 3 | `L03-1-04` | Có | Tốt. Còn mũi tên 1 → 2 và 3 → 4 chưa có nhãn; mục "Số đếm" vẫn ghi 39 dù đã ước khoảng 47. |
| $\gamma$ vào đặc tả | `L03-1-05` | Có | Tốt. |
| $\gamma=\tfrac12$ lên mặt trang | `L03-1-05` | Không | Lý do của tác giả ("giữ mức nhắm") không đứng vững: có cách thêm chỉ tốn 1 âm tiết (xem góp ý). |
| Hình C: "v = 0", tô cạnh "quay lại Mát" | `L03-1-06` | Có | Hình đúng, nhưng chưa có chữ nào nối cạnh này với "liệt kê". |
| "mỗi hành động ½" | `L03-1-06` | Có | Đúng chữ của ghi chú. |
| Ô "Nhìn trước" của backgammon theo khuôn hai phần; sửa mục "Lý do" | `L03-1-08` | Có | Tốt. |
| Hình B thay bảng chữ | `L03-1-08` | Không | Trang lên 40/40, toàn chữ, mức nhắm là 30. |
| Đặt `L03-1-07` sau `L03-1-09` | `L03-1-07` | Không | Tác giả vẫn viện dẫn TB19, TB20. Xem "Kiểm trình tự". |
| Thống nhất vị trí nguồn ứng dụng | storyboard-chung | Có | Dòng bước 3 nay ghi "nguồn ở đầu mỗi cột". |
| Đổi tiêu đề bảng TB27 cho khớp thứ tự yêu cầu | storyboard-chung | Không | Vẫn ghi "bài toán → trực quan → định nghĩa → kết quả → ví dụ". |

Tóm lại, vòng này đã làm phần lớn các đề xuất về hình (A, C, D) và về nhãn. Phần trực quan của mạch đổi hẳn. Còn ba chỗ chưa làm: $\gamma=\tfrac12$, lý do cách liệt kê hỏng, và trang ứng dụng toàn chữ.

---

## Góp ý theo trang

### `L03-1-01` Bìa
Đạt: luận điểm một câu, 22 âm tiết. Không có đề xuất.

### `L03-1-02` Tiên quyết và quy ước (Liên kết ví dụ–toán)
- **Nhãn "Màu:" không nằm trong danh sách nhãn được phép.** Viết dòng khóa màu thành dòng chú giải (`.formula-legend`, quy ước `chú giải:` của chính storyboard), không nhãn: "thưởng · chiết khấu · chính sách · giá trị", đặt ngay dưới hiển thị 1. Số đếm giảm 1.
- **Dòng 2 của hiển thị 2 nằm sai nhãn.** $r(s,a)$ và $p(s'\mid s,a)$ không phải kỳ vọng toàn phần, và mạch 1 không dùng chúng. Storyboard-chung đã đặt chúng ở dòng "Dạng khác:" của `L03-2-04`, nơi dùng tới (TB19, như cách đã làm với nghịch đảo $2\times2$). Bỏ dòng này khỏi `L03-1-02`. Hiển thị 2 còn đúng một đẳng thức, dưới đúng tên. Trang nhẹ đi và giảm rủi ro tràn chiều cao.
- Khi dựng, vẫn phải kiểm bề rộng của hiển thị 1. Nếu tràn, dùng `aligned` hai dòng ($G_t$ ở dòng 1; $v_\pi$, $q_\pi$ ở dòng 2). Số hiển thị vẫn là 2.
- Nit: "**Giả thiết:** giả thiết chung là …" lặp từ. Viết "**Giả thiết:** (giả thiết chung) MDP hữu hạn, …" hoặc giữ nguyên nếu cần cụm "giả thiết chung" làm tên gọi.

### `L03-1-03` Mục tiêu
Đạt. Nit còn từ vòng trước: thêm "khi $\gamma<1$" vào dòng 2 sẽ đưa trang lên đúng 60/60. Chỉ làm nếu số đo cho phép.

### `L03-1-04` Nội dung (Từ lý thuyết đến thuật toán)
- Đạt phần chính. Thêm nhãn ngắn (≤ 5 âm tiết, không tính) cho hai mũi tên còn lại, theo câu 79 của ghi chú:
  - 1 → 2: "tách một bước";
  - 3 → 4: "so mọi chính sách".
- Khi đó cả ba chỗ chuyển của sơ đồ neo đều có lý do, cùng khuôn với `L03-7-01` ("nhãn mũi tên ghi khối sau dùng gì của khối trước").
- Sửa mục "Số đếm" từ "39 (đo)" thành số đo mới (khoảng 47/60).

### `L03-1-05` Bài toán (Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh)
- **$\gamma=\tfrac12$ với 1 âm tiết.** Ô góc trái của bảng đang để trống ("cột đầu không tiêu đề"). Ghi vào đó "$\gamma=\tfrac12$".
  - Ký hiệu nội dòng 3/4; số đếm 28 → 29.
  - Không cần thêm dòng "Nhắc lại:".
- **Cấu trúc mà liệt kê dựa vào.** Đổi ô "liệt kê" thành "liệt kê số bước ở Mát" (5 chữ, ≤ 6 chữ một ô).
  - Đúng chữ của ghi chú: "liệt kê số bước xe ở lại Mát trước khi sang Nóng".
  - Số đếm khoảng 33/40.
  - Nhờ ô này, cạnh "quay lại Mát" ở `L03-1-06` có nghĩa: dưới luôn nhanh, xe đã sang Nóng là quá nhiệt ngay, nên mỗi quỹ đạo chỉ khác nhau ở một số nguyên. Dưới chọn đều, xe có thể quay lại Mát nhiều lần.
- Giữ ô "chuỗi hình học"; nửa lý do của nó do `L03-1-09` đảm nhận.

### `L03-1-06` Ví dụ (Trực quan hóa)
- Đạt phần chính: hình C đã có, $\mathrm Q$ có nghĩa, năm chính sách có tên và ký hiệu.
- Nhãn trên cạnh được tô (≤ 5 âm tiết, không tính): đổi "quay lại Mát" thành "chậm: quay lại Mát". Nhãn vẫn ≤ 5 âm tiết và cho biết chỉ chính sách lái chậm ở Nóng mới đi cạnh này. Đối chiếu với cột "Nóng" của bảng, sinh viên thấy luôn nhanh là hàng duy nhất không đi cạnh đó, nên cách đếm số bước ở Mát chỉ dùng được cho nó.
- Trang 29/30: không thêm chữ ngoài nhãn.

### `L03-1-07` Vấn đề trung tâm
Nội dung đạt NT11. Về vị trí, xem "Kiểm trình tự".

### `L03-1-08` Ứng dụng (Trực quan hóa, Liên kết ví dụ–toán)
- Trang ở trần (40/40), toàn chữ, và không có xe đua nên không nối với ví dụ chung.
- **Đề xuất chính:** thay bảng bằng Hình B (mô tả ở dưới).
  - Mặt trang chỉ còn ba tiêu đề cột có nguồn: "Xe đua (CS188)", "Tồn kho (Szepesvári, 2010)", "Backgammon (Bertsekas, 2020)". Các nhãn này dài hơn 5 âm tiết nên tính đủ, khoảng 18–20 âm tiết.
  - Bỏ dòng "Diễn giải:": khuôn chung đã nằm trên hình (nhãn "thưởng + giá trị kế" ở lề).
  - Ước khoảng 20/30, đúng mức nhắm của trang có hình.
- Hàng "Chính sách" (quy tắc cố định) chuyển thành nhãn cạnh "chính sách chọn" của mỗi cột, nên ý "đánh giá một chính sách cố định" vẫn giữ.

### `L03-1-09` Câu hỏi (Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh, Mạch dẫn dắt)
- **Dòng "Kết luận:" phải nêu tên phương pháp bị bác bỏ**, cho khớp tiêu đề. Đề xuất: "**Kết luận:** chuỗi hình học cần thưởng kỳ vọng không đổi." (11 âm tiết, 0 ký hiệu nội dòng).
  - Việc $\pi_1$ có tính chất này còn chọn đều thì không chuyển thành nhãn hàng trên hình: "$\pi_1$: không đổi", "chọn đều: trôi" (≤ 5 âm tiết, không tính).
  - Số đếm 29 → 26/30.
  - Nửa về liệt kê do `L03-1-05` và `L03-1-06` đảm nhận (xem trên).
- **Hiển thị:** thêm nhãn cho hai thừa số còn lại và bỏ vế $\mathbb E[R_3]$ (hình đã có số đó):
  $$\mathbb E[R_2]=\underbrace{\tfrac34}_{\Pr(S_1=\mathrm M)}\cdot\underbrace{1{,}5}_{\mathbb E[R_2\mid S_1=\mathrm M]}+\underbrace{\tfrac14}_{\Pr(S_1=\mathrm N)}\cdot\underbrace{(-4{,}5)}_{\mathbb E[R_2\mid S_1=\mathrm N]}=0$$
  - Phép tính khớp từng số hạng với kỳ vọng toàn phần ở `L03-1-02`.
  - Hiển thị ngắn lại, giảm rủi ro tràn chiều cao: hình rộng ≥ 900 px cùng hộp câu hỏi, hiển thị có nhãn và dòng kết luận đã sát chiều cao của một trang 16:9.
- **Hình (sửa Hình A):** xem "Hình đề xuất".

---

## Hình đề xuất

**Hình A′: `L03-1-09` (sửa `state-dist-steps.svg`).**
- Tiêu đề cột "$S_0$", "$S_1$", "$S_2$" thay cho "0, 1, 2".
- Dưới mỗi thanh ghi rõ tên đại lượng: "$\mathbb E[R_1]$", "$\mathbb E[R_2]$", "$\mathbb E[R_3]$" cạnh số. Như vậy "từ bước hai" khớp đúng $\mathbb E[R_2]$.
- Hàng $\pi_1$: thanh (M 1) → (M ½, N ½) → (M ½, N ½); thưởng $2;\ 1{,}5;\ 1{,}5$; nhãn hàng "$\pi_1$: không đổi".
- Hàng chọn đều: thanh (M 1) → (M ¾, N ¼) → (M ⅝, N ¼, Q ⅛); thưởng $1{,}5;\ 0;\ -\tfrac3{16}$ (dùng phân số, cùng dạng với lời giải); nhãn hàng "chọn đều: trôi".
- Mũi tên giữa cột 0 và 1 giữ như hiện có. Thêm một mũi tên giữa cột 1 và 2, từ phần Nóng: "nhanh ½ → Q", cho đường tính của Q ⅛ = ¼·½. Phần ⅝ là cùng phép ở cột trước áp lại; ghi chú diễn giả tính $\tfrac34\cdot\tfrac34+\tfrac14\cdot\tfrac14$.
- Chú thích góc kèm đường tính: "Mát: ½·1 + ½·2 = 1,5", "Nóng: ½·1 + ½·(−10) = −4,5". Nhãn chủ yếu là số; nếu đo vượt 5 âm tiết thì vẫn trong 30.
- Số đã kiểm theo bảng hàm động lực của ghi chú:
  - $\Pr(S_2=\mathrm M)=\tfrac9{16}+\tfrac1{16}=\tfrac58$; $\Pr(S_2=\mathrm Q)=\tfrac14\cdot\tfrac12=\tfrac18$;
  - $\tfrac58\cdot1{,}5+\tfrac14\cdot(-4{,}5)=-\tfrac3{16}$.

**Hình B: `L03-1-08`, "một bước trong ba hệ thống"** (cùng khuôn với cây một bước ở `L03-2-01`).
- Ba cột. Mỗi cột đi từ nút trạng thái, qua cạnh "chính sách chọn", tới nút ngẫu nhiên, rồi tới trạng thái kế.
- Nhãn thưởng đặt trên cạnh cuối, màu `\tA`. Ô "giá trị kế" tô màu `\tD`.
- Lề trái một nhãn chung "thưởng + giá trị kế".
- Xe đua: "Mát" → "$\pi_1$: nhanh" → "M ½ / N ½", thưởng "+2".
- Tồn kho: "kho tối nay" → "quy tắc cố định" → "nhu cầu" → "kho tối mai", thưởng "lãi trong ngày".
- Backgammon: "thế cờ" → "nước theo mạng" → "xúc xắc, đối thủ" → "thế cờ kế", thưởng "thắng, thua".
- Tác dụng: ứng dụng nối thẳng vào ví dụ chung và vào luận điểm ở bìa mà không cần tên "phương trình Bellman" (TB11).

**Hình C′: `L03-1-06`.** Nhãn cạnh được tô đổi thành "chậm: quay lại Mát".

**Hình D′: `L03-1-04`.** Thêm nhãn "tách một bước" (1 → 2) và "so mọi chính sách" (3 → 4).

---

## Kiểm trình tự NT-RL-14 của Bài 03

| Bước | Nơi trên deck | Kết luận |
|---|---|---|
| Khung mở đầu (bìa ≤ 22, tiên quyết, mục tiêu, nội dung, vấn đề trung tâm) | `L03-1-01` … `L03-1-04`, `L03-1-07` | Đạt |
| 1 Bài toán; giới hạn của Bài 02 | `L03-1-05` | Đạt (ô "?", "chưa tính được"). Thiếu $\gamma=\tfrac12$ trên mặt trang. |
| 2 Ví dụ chung xe đua | `L03-1-06` | Đạt, có nguồn CS188 |
| 3 Ứng dụng có nguồn | `L03-1-08` | Nguồn đạt. **Lệch:** `L03-1-07` chen giữa bước 2 và bước 3 (điểm trừ Mạch dẫn dắt). |
| 4 Tính chất; mạch khái niệm theo vấn đề → trực giác → ví dụ có số → phát biểu → vận dụng → kiểm tra | mạch 2, 3, 5, 6 | Mạch 2, 3, 5: ví dụ có số đứng trước phát biểu. Mạch 6: phương trình tối ưu phát biểu ở `L03-6-02`, dòng số ngay dưới trên cùng trang, bảng đủ ở `L03-6-03`; khi rà mạch 6 nên cho dòng số hiện trước công thức. Tiêu đề bảng TB27 ở storyboard-chung vẫn ghi "… định nghĩa → kết quả → ví dụ", nên đổi cho khớp. Không trừ điểm ở mạch 1. |
| 5 Ý tưởng kèm một bước tính tay | `L03-4-01` | Đạt |
| 6 Listing; chạy tay hiện dần ngay sau | `L03-4-02`, `-03`; `L03-4-04` … `-06` | Đạt |
| 7 Cài đặt, không mã | `L03-4-07` | Đạt |
| 8 Hội tụ | `L03-4-08` | Đạt |
| 9 Cải tiến | mạch 5, 6 | Đạt (bài khái niệm) |
| 10 Câu hỏi, bài tập | "Câu hỏi:" ở mọi mạch (`L03-1-09` … `L03-7-05`); `L03-4-10`, `L03-6-11`; bài tổng hợp có lời giải `L03-6-12`, `-13` cuối mạch 6 | Đạt |
| Ranh giới với Bài 02 | `L03-1-02`; mạch 2 không định nghĩa lại $v_\pi$, $q_\pi$ | Đạt |
| Giả thiết | `L03-1-02` ($\gamma\in[0,1)$, MDP hữu hạn); tồn tại nghiệm phương trình tối ưu chỉ dẫn Szepesvári 2010 | Đạt |

**Về `L03-1-07`.** Thứ tự hiện tại là bài toán → ví dụ → *câu hỏi trung tâm* → ứng dụng → bằng chứng rằng cách cũ hỏng. Có hai chỗ lệch:
- bước 1–3 không liền nhau;
- câu hỏi "phương trình nào…" đứng *trước* phép tính cho thấy vì sao cần nó.

Đề xuất (vẫn 9 trang, 13 phút): `-05` → `-06` → `-08` → `-09` → `-07`.
- Câu hỏi trung tâm vẫn đứng ngay sau một phép tính trên ví dụ chung, nên vẫn hợp tinh thần TB20.
- Hộp câu hỏi trở thành câu nối ra mạch 2.
- `L03-2-01` ("Hệ thức chung, dùng được cho chọn đều.") trả lời thẳng hộp đó.

---

## Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Có một chỗ cần tác giả xác nhận:
- **TB20 và tính liền mạch của NT-RL-14 bước 1–3 (`L03-1-07`).** Dời trang ra cuối mạch không trái luật cố định nào, nên điểm trừ ở Mạch dẫn dắt vẫn tính. Câu hỏi: tác giả có coi "ngay sau ví dụ mở bài" của TB20 là ràng buộc cứng không? Nếu có, nên ghi lý do vào mục "Quyết định" thay cho lời dẫn chung "TB19, TB20".

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: ô "?" cùng hình A cho thấy vì sao cần bài toán, nhưng $\gamma=\tfrac12$ và lý do cách liệt kê hỏng không có trên mặt trang (`L03-1-05`, `L03-1-06`). |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: đặc tả đủ $p,\pi,\gamma$, các mũi tên cho đường tính ¾, ¼, nhưng ⅝, ⅛ và chỉ số bước ở `L03-1-09` vẫn phải đoán. |
| Mạch dẫn dắt | 8 | Mốc 8: mỗi trang đẩy câu hỏi thêm một bước, nhưng `L03-1-07` chen giữa ví dụ và ứng dụng, đứng trước bằng chứng của nó, và tiêu đề `L03-1-09` hứa hai lý do mà chỉ trả một. |
| Trực quan hóa | 8 | Mốc 8: hình A, C, D nay mang ý chính của mạch, còn `L03-1-08` là bảng chữ ở trần 40/40, không nối với ví dụ chung. |
| Liên kết ví dụ–toán | 8 | Mốc 8: phép tính $\mathbb E[R_2]$ nối được với kỳ vọng toàn phần qua nhãn $\Pr(S_1=\cdot)$, còn thiếu nhãn $\mathbb E[R_2\mid S_1=\cdot]$, thiếu $\gamma=\tfrac12$ cho bảng giá trị, và dòng $r(s,a)$, $p(s'\mid s,a)$ đứng sai nhãn, không có chỗ dùng. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: kết luận "chuỗi hình học không đủ" có cả hình lẫn phép tính, còn kết luận "liệt kê không đủ" mới chỉ có cạnh được tô, không có câu lý do. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: luận điểm ở bìa và nhãn "mỗi trạng thái một phương trình" dẫn tới khối giải hệ, còn mũi tên 3 → 4 của sơ đồ neo chưa nói khối tối ưu dùng gì của khối giải hệ. |
