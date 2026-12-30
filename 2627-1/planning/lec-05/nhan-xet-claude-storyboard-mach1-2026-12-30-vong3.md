# Nhận xét của Claude CLI (thay Codex): storyboard mạch 1 "Mở đầu", Bài 05 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-05/storyboard.md` tại `db89d39` cộng thay đổi chưa commit; 10 trang (L05-1-01, L05-1-02, L05-1-10, L05-1-05, L05-1-03, L05-1-04, L05-1-08, L05-1-06, L05-1-07, L05-1-09).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach1-2026-12-30-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,00).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 1 "Mở đầu", Bài 05: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

Hãy phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14) cho bài này theo mười bước, với một bài toán, theo các yêu cầu dưới đây.

Mạch mở đầu nêu:
- giới hạn mà Bài 04 để lại: quy hoạch động cần biết hàm động lực $p$ ở mọi trạng thái;
- bài toán: ước lượng $v_\pi$ của một chính sách cố định chỉ từ các lượt sinh theo chính sách đó (dự đoán phi mô hình);
- ví dụ chung là xe đua dưới chính sách chọn đều, $\gamma=\tfrac12$;
- ứng dụng thực tế có nguồn.

Phần lõi:
- **Thuật toán chính:** Monte Carlo lần ghé đầu tiên, đi vòng đủ các bước 4–8: tính chất → ý tưởng với một cập nhật tính tay → listing → chạy tay hiện dần → cài đặt → hội tụ, phương sai và chi phí.
- **Các cải tiến:** TD(0) và cập nhật theo lô, đi vòng rút gọn: giới hạn của thuật toán trước, nêu bằng một con số → ý tưởng → chỗ thay đổi → kết quả. TD(0) có thêm chạy tay trên cùng lượt và phần đánh giá riêng (độ chệch, phương sai, hội tụ).

Mỗi mạch nội dung có một "Câu hỏi:". Bài tập tổng hợp có "Lời giải:" và đặt ở cuối mạch nội dung cuối.

Yêu cầu chung của tác giả:
- bìa không có câu luận điểm;
- dòng khóa của trang tiêu đề mạch nêu kiến thức thu được sau mạch;
- mỗi khái niệm mới đi theo khung: định nghĩa → ví dụ → phi ví dụ (vi phạm đúng một thuộc tính của định nghĩa) → tính chất → liên hệ thực tế;
- nói rõ quan hệ tổng quát–riêng, ví dụ $\alpha_n=1/n$ là một trường hợp riêng của bước học;
- mọi câu trên mặt trang đủ nghĩa và có bối cảnh, không có cụm cụt;
- không có mã nội bộ hay huy hiệu số;
- mọi tên được giải thích ở lần dùng đầu.

Ranh giới với Bài 02–04:
- Chỉ nhắc lại $v_\pi$, phương trình Bellman, $T_\pi$, tính co và đánh giá chính sách lặp; không định nghĩa lại.
- Giả thiết phải đúng như ghi chú: lượt kết thúc, tính Markov, điều kiện bước học.
- Không khẳng định "TD tốt hơn MC" khi không kèm điều kiện. Trên hai lượt của xe đua, cập nhật theo lô với mục tiêu TD xa $v_\pi$ hơn MC; ví dụ A–B là trường hợp ngược lại.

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
- Số âm tiết mỗi trang (chữ ngoài KaTeX, mỗi công thức nội dòng tính 1, nhãn hình dài hơn 5 âm tiết tính đủ; tiêu đề, công thức hiển thị, ghi chú diễn giả không tính): trang nội dung nhắm 30, trần 40; trang có hình nhắm 20–30, trần 40 (NT-RL-20, tác giả nới trần 2026-12-27); trang "Tính đúng: …", "Hội tụ: …", "Ý tưởng chứng minh: …" trần 50; trang "Mục tiêu", "Nội dung", "So sánh …", "Bảng tổng kết", "Tổng kết …", "Tài liệu tham khảo" và trang "Bài tập: …" không có lời giải trên mặt trang trần 80 (NT-RL-20, theo `deck_lint.py`); trung vị deck ≤ 35; số trong ô bảng không tính. Chữ trong khối mã giả `<pre>` không tính, giới hạn theo dòng: mỗi thủ tục ≤ 20 dòng, một trang ≤ 2 cột, mỗi cột ≤ 14 dòng.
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
  - Trang có tiêu đề "So sánh …", "Tổng kết: …", "Bảng …" vẫn được trần 80 khi có hình (NT-RL-20); nhãn hình dài hơn 5 âm tiết vẫn tính vào số đếm.
  - Mặt trang được nêu một giới hạn cụ thể của công cụ vừa học (vd. "chính sách tổng quát: chưa tính tay được"). Không được nêu tên hay số hiệu bài sau.
  - Ví dụ phản chứng dựng trên chính ví dụ chung (vd. cửa sổ quan sát trên đèn báo) là một lần dùng lại ví dụ chung (TB25).

Mỗi điểm trừ phải dẫn mã trang (hoặc mục) và tên tiêu chí bị trừ. Điểm trừ chỉ sửa được bằng cách trái một luật cố định ở trên thì không tính vào điểm; ghi riêng các điểm đó trong mục **Câu hỏi cho tác giả** ở cuối báo cáo, trước bảng điểm.

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L05-1-10). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard mạch 1 "Mở đầu", Bài 05 (sau chỉnh sửa)

Phạm vi đọc: `storyboard-mach.md` (L05-1-01 đến L05-1-10), `storyboard-chung.md`, `ghi-chu.md` §0–1.3, Tình huống 05.1 và nhận xét trước. Mục 1 chỉ dùng mục "Mặt trang" và mô tả hình dự kiến.

---

## 1. Kể lại như sinh viên

### 1.1. Ý đồ của phần này

Ở Bài 04, muốn tính giá trị của một chính sách thì mỗi lượt quét phải đọc $p$ ở mọi trạng thái (L05-1-05). Bây giờ em không có $p$, chỉ có vài lượt chạy theo một chính sách cố định. Em cần một bảng $V$ gần $v_\pi$ tính từ các lượt đó. Mạch đi theo trình tự sau:
- nhắc lại rằng giá trị là kỳ vọng của lợi tức;
- nêu bài toán;
- đưa ví dụ xe đua với hai lượt;
- thử cách đếm tần suất rồi giải hệ, và cách này lệch 2,18 ở Mát;
- giới thiệu ba ứng dụng;
- kết thúc ở câu hỏi trung tâm.

Có một chỗ em **không rút ra được từ trang chiếu** (L05-1-05, L05-1-08, L05-1-10). Cách đếm tần suất cũng chỉ dùng các lượt, vậy nó có phải lời giải của "bài toán phi mô hình" không? Nếu có, vì sao bài còn cần phương pháp khác? Em cũng không biết nó sai vì chỉ có hai lượt hay sai vì bản chất phương pháp. Trang chỉ nói "tần suất $\tfrac34$ quá cao".

### 1.2. Các phương pháp xuất hiện

**Đánh giá chính sách của Bài 04 (nhắc lại), L05-1-02 và L05-1-05.**
- Ý tưởng: giá trị một trạng thái bằng kỳ vọng của thưởng vừa nhận cộng giá trị nơi đến đã chiết khấu.
- Vì sao hỏng ở đây: phép lấy kỳ vọng cần $p$, mà $p$ bị che.
- Cách quét lặp là kiến thức của Bài 04, em không đòi trang này kể lại.
- Chỗ $p$ nằm ở đâu trong dòng hai của công thức **không rút ra được từ trang chiếu** (L05-1-02). Trên trang chỉ có nhãn "Bellman cần $p$", còn công thức viết $\mathbb E_\pi$.

**Đếm tần suất rồi giải hệ, L05-1-07 và L05-1-08.**
- Ý tưởng: dựng xác suất và thưởng trung bình từ các chuyển đã thấy, rồi giải hệ.
- Các bước em kể được:
  1. Gom các chuyển theo trạng thái xuất phát. Từ Mát có bốn chuyển: ba sang Nóng, một ở lại Mát.
  2. Lấy tỉ lệ làm tần suất, ở đây là $\tfrac34$ và $\tfrac14$.
  3. Lấy trung bình thưởng, ở đây là $\tfrac74$.
  4. Làm tương tự cho Nóng (số liệu trên hình).
  5. Lập phương trình cho từng ô và giải.
  6. So nghiệm với giá trị đúng.
- So với Bài 04: em tự ước lượng thứ trước đây được cho sẵn.
- Những chỗ **không rút ra được từ trang chiếu**:
  - L05-1-08: con số "xác suất thật $\tfrac14$" trên hình lấy từ đâu, khi $p$ bị che? Đường tính $\tfrac12\cdot\tfrac12$ không có trên trang.
  - L05-1-08: phương trình dưới hình có phải phương trình Bellman của L05-1-02 không? Mặt trang không dùng chữ "Bellman", em chỉ đoán theo hình dạng.
  - L05-1-08: cách giải ra $-\tfrac{10}{13}$. Em tự giải được, nhưng trang không có bước nào.

**Monte Carlo lần ghé đầu tiên, TD(0), cập nhật theo lô, L05-1-03 và L05-1-04.**
- Ý tưởng mỗi phương pháp, đọc từ nhãn sơ đồ: "trung bình lợi tức", "cập nhật mỗi chuyển", "quét lại dữ liệu".
- Các bước của ba phương pháp này **không rút ra được** ở mạch 1. Đây là phần của mạch 2–4, nên em không coi là thiếu.
- Hai nhãn giới hạn thì cần sửa:
  - "tần suất có thể sai" ở L05-1-04 nói về tần suất của cái gì? Em chưa gặp tần suất nào, vì mô hình đếm đến L05-1-08 mới xuất hiện.
  - "quét lại dữ liệu" không cho em biết thao tác nào khác TD(0).

**Ứng dụng, L05-1-09.**
- AlphaGo dùng kết quả cuối ván cho một chính sách cố định.
- TD-Gammon đổi chính sách và dùng giá trị thế cờ kế tiếp.
- Những chỗ **không rút ra được** (L05-1-09):
  - "Lunar Lander" là gì: trang không nói đây là bài thực hành của học phần.
  - Vì sao ô gộp làm mất tính Markov.
  - Điều đó liên quan gì tới giả thiết "thấy đủ trạng thái" ở L05-1-02.
  - Hai hệ thống không thỏa "chính sách cố định" hay "Markov" thì vì sao vẫn là ứng dụng của bài này.

### 1.3. Các công thức chính

**$v_\pi(s)=\mathbb E_\pi[G_t\mid S_t=s]$, $G_t=R_{t+1}+\gamma G_{t+1}$, $G_T=0$ (L05-1-02).**
- $R_{t+1}$ là thưởng vừa nhận.
- $\gamma$ giảm trọng số của phần sau.
- $G_{t+1}$ là lợi tức từ bước sau.
- $G_T=0$: hết lượt thì không còn thưởng.
- $v_\pi$ là trung bình của $G_t$ khi đang ở $s$.
- Em kể được: tính ngược $G$ trên một lượt đã ghi không cần $p$.

**$v_\pi(s)=\mathbb E_\pi[R_{t+1}+\gamma v_\pi(S_{t+1})\mid S_t=s]=(T_\pi v_\pi)(s)$ (L05-1-02).**
- Phần tương lai được thay bằng giá trị nơi đến.
- Hai chỗ **không rút ra được từ trang chiếu** (L05-1-02): $T_\pi$ tên là gì, và $p$ vào ở đâu. Trang chỉ ghi $T_\pi$, không nêu tên.

**$V\approx v_\pi$ và $(v_\pi(\mathrm M);v_\pi(\mathrm N))=(\tfrac{24}{17};-\tfrac{84}{17})$ (L05-1-05, L05-1-06).**
- Bảng có hai ô.
- Có hai số $\tfrac12$: một là xác suất chọn hành động, một là $\gamma$. Câu dưới hình tách được hai nghĩa này.
- Giá trị đúng ở đâu ra thì **không rút ra được** ở L05-1-06: trang không nói nó do Bài 04 tính bằng $p$ thật.

**$\hat V=\hat r+\gamma\hat p\hat V$, hàng Mát $\hat V(\mathrm M)=\tfrac74+\tfrac12[\tfrac14\hat V(\mathrm M)+\tfrac34\hat V(\mathrm N)]$ (L05-1-08).**
- $\tfrac74$ là thưởng trung bình của bốn chuyển từ Mát.
- $\tfrac12$ là $\gamma$.
- $\tfrac14$ và $\tfrac34$ là tần suất tới Mát và tới Nóng.
- Ngoặc vuông là giá trị nơi đến, lấy trung bình theo tần suất.
- Em kể được đầy đủ.

**$\lvert\hat V(\mathrm M)-v_\pi(\mathrm M)\rvert=\lvert-\tfrac{10}{13}-\tfrac{24}{17}\rvert\approx2{,}18$ (L05-1-08).**
- Bây giờ em hiểu 2,18 là khoảng cách giữa hai giá trị.
- Nhưng câu ngay dưới viết "kéo nghiệm Mát **xuống** 2,18", tức là nghiệm bằng 2,18. Câu này mâu thuẫn với dòng công thức vừa đọc.

---

## 2. Đối chiếu với nhận xét trước

Theo các ghi chú "Vòng 3", bản này chỉ đổi hai chỗ: dòng ba của công thức ở L05-1-08 và câu hỏi L05-4-12. Phần lớn đề xuất còn lại chưa làm, và storyboard không ghi lý do không tiếp thu. Riêng đề xuất "trực tiếp" ở L05-1-10 thì đã có lý do.

| Đề xuất trước | Trang | Trạng thái | Đánh giá |
|---|---|---|---|
| Ưu tiên 1: nêu rõ 2,18 là sai số | L05-1-08 | Làm một phần | Dòng ba $\lvert\hat V(\mathrm M)-v_\pi(\mathrm M)\rvert\approx2{,}18$ đúng số ($\tfrac{482}{221}$), nối được về L05-1-06, tốt. Câu cuối "kéo nghiệm Mát xuống 2,18" giữ nguyên nên lỗi đọc nhầm vẫn còn, nay lại mâu thuẫn với dòng ba. Trục số chưa có. |
| Tiêu đề "Mốc so sánh **có mô hình**" | L05-1-08 | Chưa làm | Sửa được mà không tốn âm tiết (tiêu đề không tính). Đây là chỗ ý đồ hổng nhất. |
| Ưu tiên 2: sơ đồ đầu vào → đầu ra, dùng lại ở L05-1-08 và L05-2-01 | L05-1-05 | Chưa làm | Trang bài toán vẫn là ba dòng chữ. |
| Câu nối nêu tên "hàm động lực $p$" | L05-1-05 | Chưa làm | Trên mặt trang, ký hiệu $p$ chưa lần nào được gọi tên. |
| Ưu tiên 3: hiện dần quá trình đếm | L05-1-07, L05-1-08 | Chưa làm | |
| Ưu tiên 4: hai phi ví dụ (đổi chính sách cần đánh giá; bỏ tự chuyển) | L05-1-06 đến L05-1-08 | Chưa làm | Khung khái niệm của tác giả vẫn thiếu bước phi ví dụ. |
| Ưu tiên 5: "Nhắc lại:" chỉ đúng chỗ $p$; khung $G_{t+1}$ / $v_\pi(S_{t+1})$ | L05-1-02 | Chưa làm | |
| Ưu tiên 5: nhãn sơ đồ neo, hiện dần theo khối; §1.11 còn nhãn cũ | L05-1-04 | Chưa làm | §1.11 vẫn chép "mô hình đếm lệch". |
| Ưu tiên 5: hình "cùng ô, khác tương lai" | L05-1-09 | Chưa làm | |
| Hình hai tầng (chọn hành động rồi kết quả môi trường) | L05-1-06 | Chưa làm | |
| Ưu tiên 6: câu hỏi theo lô nêu rõ mục tiêu TD | L05-4-12 (`storyboard-chung` §1.9) | Đã làm | Nay chỉ còn một đáp án đúng (D). Tinh chỉnh: "làm gì" là khẩu ngữ, nên viết "thay đổi thế nào". |
| Mục tiêu dòng 1 ghi "$v_\pi(s)$" | L05-1-03 | Chưa làm | Nhỏ, có thể bỏ qua. |

---

## 3. Kiểm trình tự NT-RL-14 (mười bước, một bài toán)

| Bước | Trang | Kết quả |
|---|---|---|
| 1. Bài toán, giới hạn Bài 04 để lại | L05-1-05 (câu nối "cần $p$ ở mọi trạng thái") | Đạt |
| 2. Ví dụ chung: xe đua, $\pi_{\mathrm{deu}}$, $\gamma=\tfrac12$ | L05-1-06 đến L05-1-08 | Đạt |
| 3. Ứng dụng có nguồn | L05-1-09 | Đạt về thứ tự. Nguồn chỉ ở ghi chú diễn giả (xem mục 6) |
| Khung NT11: vấn đề trung tâm | L05-1-10 | Đạt; một hộp, đúng câu của ghi chú |
| 4. Tính chất | L05-2-01 đến L05-2-05 | Đạt |
| 5. Ý tưởng kèm cập nhật tính tay; $\alpha_n=1/n$ là trường hợp riêng | L05-2-06 ($\tfrac74\to\tfrac58$, đã kiểm lại); L05-2-07, L05-2-08 | Đạt |
| 6. Listing rồi chạy tay hiện dần | L05-2-10 → L05-2-11, L05-2-12 | Đạt |
| 7. Cài đặt (không mã) | L05-2-13 | Đạt |
| 8. Đánh giá: hội tụ, phương sai, chi phí | L05-2-14 đến L05-2-18 | Đạt |
| 9a. TD(0) | L05-3-01 (giới hạn có số: chờ bốn bước; dưới $\pi_1$ không cập nhật lần nào) → L05-3-02 ($V(\mathrm M)=1$, đã kiểm) → L05-3-07 → L05-3-08, L05-3-09 → đánh giá riêng L05-3-11 đến L05-3-14 | Đạt, có chạy tay trên cùng lượt và đánh giá riêng |
| 9b. Theo lô | L05-4-01 (1,36) → L05-4-02, L05-4-03 ($\Delta_0(\mathrm M)=7$, $\tfrac78$, đã kiểm) → L05-4-04 → L05-4-05, L05-4-06 → L05-4-07 đến L05-4-11 | Đạt |
| 10. Câu hỏi, bài tập; bài tổng hợp có lời giải ở cuối mạch nội dung cuối | L05-1-07; L05-2-19, L05-2-20; L05-3-15, L05-3-16; L05-4-12, L05-4-13 đến L05-4-15 | Đạt |

Không có bước nào đảo thứ tự. Ranh giới "không nói TD tốt hơn MC" được giữ: liên kết 4 → 5 viết "nghiệm nào gần $v_\pi$ hơn phụ thuộc dữ liệu".

**Điểm trừ Mạch dẫn dắt.**
- **L05-1-08.** Bài toán vừa tên là "phi mô hình" thì trang kế giải bằng cách dựng mô hình mà không gắn nhãn. Ghi chú §1.2 nói rõ cách này "là có mô hình theo Định nghĩa 01.15". Thiếu nhãn này, chỗ chuyển L05-1-08 → L05-1-10 không có lý do: câu hỏi trung tâm như đã có lời giải.
- **L05-1-04.** Nhãn giới hạn "tần suất có thể sai" nói tới một vật mà người đọc phải bốn trang sau mới gặp.

---

## 4. Điểm trừ và đề xuất theo trang

### L05-1-08: ưu tiên cao nhất
*Ý đồ của mạch; Liên kết ví dụ–toán; Từ lý thuyết đến thuật toán*

1. **Sửa tiêu đề** thành "Mốc so sánh có mô hình: đếm tần suất rồi giải hệ".
2. **Sửa câu cuối.** Câu cũ "Tần suất $\tfrac34$ quá cao kéo nghiệm Mát xuống $2{,}18$" mâu thuẫn với dòng ba. Thay bằng: "Hai lượt cho tần suất $\tfrac34$ quá cao, kéo nghiệm Mát xuống thấp." Câu mới vừa nói nguyên nhân là ít dữ liệu, vừa thay ký hiệu 2,18 bằng ký hiệu $\tfrac34$, nên số ký hiệu không đổi. Nguyên nhân ít dữ liệu cần nằm trên trang. Nếu không, sinh viên sẽ nghĩ mô hình đếm sai về bản chất, rồi đến L05-4-08 gặp lại nó dưới tên nghiệm TD theo lô và đọc thành "TD theo lô kém".
3. **Nêu chữ "Bellman" trên trang.** Đổi câu mô hình đếm thành: "Mô hình đếm (count-based model): tần suất $\hat p$, thưởng trung bình $\tA{\hat r}$; phương trình Bellman của nó:". Độ dài giữ khoảng 20 âm tiết. Ý "theo trạng thái" chuyển sang hình, vì hình đã chia "từ Mát", "từ Nóng". Câu này cho sinh viên thấy dòng một là phương trình Bellman ở L05-1-02 với số đếm thay vào.
4. **Hình `count-model-deck.svg`:**
   - Lớp 1: dải hai lượt chép từ L05-1-07, nền vàng #FFE9A8 ở bốn chữ M đứng đầu chuyển. Ba mũi tên sang Nóng tô đậm, mũi tên Mát về Mát vẽ khác kiểu. Lớp này hiện cùng "Lời giải:".
   - Cột "thật" ghi "$\tfrac12\cdot\tfrac12=\tfrac14$", kèm nhãn "chỉ để so sánh". Như vậy con số $\tfrac14$ có đường tính.
   - Khối Nóng in sẵn hàng "$\hat V(\mathrm N)=-\tfrac{19}3+\tfrac12\cdot\tfrac13\hat V(\mathrm M)$" và nghiệm $(-\tfrac{10}{13};-\tfrac{84}{13})$.
   - Thay cột giá trị bằng một trục số: điểm $-0{,}77$ và điểm $1{,}41$, đoạn nối ghi "sai số 2,18". Khi đó có thể bỏ dòng ba của công thức nếu trang chật.
   - Phi ví dụ của mô hình đếm: một ô nhỏ gạch "$\tfrac33$", nhãn "bỏ tự chuyển". Ví dụ này chỉ vi phạm một điều: mẫu số phải đếm mọi chuyển bắt đầu ở Mát.

### L05-1-05
*Trực quan hóa; Ý đồ của mạch*
- Câu nối đổi thành "Lượt quét của Bài 04 cần hàm động lực $p$ ở mọi trạng thái." Câu khoảng 14 âm tiết, cả trang còn khoảng 38.
- Đổi trang thành trang có hình, ngang:
  - trái: xấp lượt, thẻ "$\pi$ cố định", bảng $p$ phủ dấu hỏi;
  - giữa: mũi tên "ước lượng";
  - phải: bảng hai ô M, N có dấu hỏi.
- Nhãn hình ≤ 5 âm tiết nên không tốn số đếm. Dùng lại hình này ở L05-1-08 (chèn khối "mô hình đếm" vào giữa) và ở L05-2-01 (mũi tên thẳng từ lượt tới lợi tức).

### L05-1-09: phi ví dụ của bài toán, không tốn âm tiết
*Từ lý thuyết đến thuật toán; Trực quan hóa; Cân bằng trực giác–chứng minh*
- Thêm vào `applications-pred-deck.svg` hai cột kiểm giả thiết, nhãn "chính sách cố định" và "trạng thái Markov", mỗi ô ✓ hoặc ✗:
  - AlphaGo: ✓ ✓;
  - TD-Gammon: ✗ ✓;
  - Lunar Lander: ✓ ✗.
- Như vậy có một ví dụ thỏa bài toán và hai phi ví dụ, mỗi cái vi phạm đúng một giả thiết của L05-1-02 và L05-1-05. Khung "định nghĩa → ví dụ → phi ví dụ → liên hệ thực tế" được lấp đủ ngay trên ứng dụng thật.
- Hàng Lunar Lander ghi "Lunar Lander (bài thực hành)" để giải thích tên. Thêm hình nhỏ hai tàu trong cùng một ô, một tàu hạ chậm, một tàu rơi nhanh, nhãn "cùng ô, khác tương lai".

### L05-1-02
*Hiểu trực quan thuật toán; Liên kết ví dụ–toán*
- Thay "lợi tức tính từ lượt; Bellman cần $p$:" bằng "**Nhắc lại:** lợi tức đọc từ lượt đã ghi; kỳ vọng ở dòng hai lấy theo $p$:". Câu mới chỉ đúng chỗ $p$ đi vào.
- Bỏ "$\tD V=0$ khi kết thúc" khỏi dòng Ký hiệu. $V$ chưa được giới thiệu ở trang này, và ý này dùng ở trang cài đặt L05-2-13 và L05-3-10. Bỏ đi bù được số âm tiết và giữ ≤ 4 ký hiệu nội dòng.
- Khung mảnh quanh $G_{t+1}$ và $\tD{v_\pi(S_{t+1})}$, hai dòng căn cùng cột.

### L05-1-06
*Liên kết ví dụ–toán; Trực quan hóa*
- Câu nối: "Xe đua của Bài 02–04, nay hàm động lực bị che." Câu này dùng đúng thuật ngữ đã định nghĩa, khớp với tiêu đề.
- Dòng giá trị: "Giá trị đúng do Bài 04 tính, chỉ để so sánh: …" (thêm khoảng 4 âm tiết, trang còn khoảng 38). Trang này đã có 4 ký hiệu nội dòng, nên không thêm $p$.
- Hình H26 hai tầng:
  - tầng 1: chọn chậm hay nhanh, mỗi nhánh $\tfrac12$;
  - tầng 2: kết quả môi trường có "?".
- Mỗi số $\tfrac12$ của chính sách chỉ xuất hiện một lần cho mỗi hành động. Như vậy sinh viên không đọc nhầm nó thành xác suất chuyển.

### L05-1-04
*Mạch dẫn dắt; Hiểu trực quan thuật toán*
- Nhãn giới hạn thứ nhất đổi thành "đếm ít lượt dễ sai" (5 âm tiết).
- Nhãn khối theo lô đổi thành "quét xong mới ghi bảng".
- Hiện dần từng khối cùng dòng tương ứng của danh sách.
- Sửa §1.11 của `storyboard-chung.md` theo nhãn cuối cùng.

### L05-1-07
*Trực quan hóa*
- Cột "$T$" của bảng nên ghi "$T$ (số bước)". Ở L05-1-02, $T$ chỉ hiện ngầm trong $S_T$.
- Không đánh dấu đáp án ở trang này. Phần đánh dấu nằm ở lớp 1 của hình L05-1-08.

### Cách ghi quyết định
Mỗi đề xuất không tiếp thu nên có một dòng "Quyết định:" ghi lý do, như đã làm ở L05-1-10. Thiếu dòng này, người chấm vòng sau không phân biệt được "bác" với "quên".

---

## 5. Số liệu và ranh giới

- Đã kiểm lại:
  - $\hat p(\mathrm N\mid\mathrm M)=\tfrac34$, $\hat r(\mathrm M)=\tfrac74$, $\hat r(\mathrm N)=-\tfrac{19}3$;
  - $\hat V=(-\tfrac{10}{13};-\tfrac{84}{13})$, $\lvert-\tfrac{10}{13}-\tfrac{24}{17}\rvert=\tfrac{482}{221}\approx2{,}18$;
  - lợi tức hai lượt $(\tfrac74;-\tfrac12;-3;-10)$ và $(-\tfrac12;-3;-10)$, trung bình Mát $\tfrac58$;
  - $v_{\pi_1}=(\tfrac72;\tfrac52)$;
  - $T=4$ và $T=3$.

  Không có số nào lệch.
- Ranh giới với Bài 02–04 được giữ: L05-1-02 chỉ nhắc lại.
- Giả thiết ở L05-1-02 khớp Định nghĩa 05.1. "Lượt kết thúc" được ghi riêng cho Monte Carlo ở mạch 2, đúng như ghi chú.
- Mạch 1 không có câu nào so TD với MC.

---

## 6. Thứ tự sửa

1. L05-1-08: tiêu đề "có mô hình", câu cuối, chữ "Bellman", trục số và đường tính $\tfrac14$.
2. L05-1-09: hai cột ✓/✗, làm phi ví dụ của bài toán.
3. L05-1-05 → L05-1-08 → L05-2-01: một sơ đồ đầu vào–đầu ra dùng chung cho ba trang.
4. L05-1-02, L05-1-06: chỉ đúng chỗ $p$ trong công thức; nêu nguồn của giá trị đúng.
5. L05-1-04, L05-1-07: sửa nhãn và hiện dần.

---

## 7. Câu hỏi cho tác giả

1. **Nguồn của ứng dụng (L05-1-09).** NT-RL-14 đòi "ứng dụng thực tế có nguồn", nhưng `CLAUDE.md` của học phần cấm chú nguồn trên từng trang. Nguồn vì vậy chỉ ở ghi chú diễn giả và trang tài liệu, mà người chấm không đọc ghi chú diễn giả. Có cho phép một nhãn hình ≤ 5 âm tiết như "Sutton–Barto 2018" ở mỗi hàng không? Điểm này không tính vào điểm.
2. **Thứ tự khung khái niệm.** Với khái niệm "bài toán dự đoán phi mô hình", khung của tác giả là "… → tính chất → liên hệ thực tế", còn NT-RL-14 đặt ứng dụng trước tính chất. Báo cáo này theo NT-RL-14. Xin tác giả xác nhận NT-RL-14 được ưu tiên.

---

## 8. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8: lý do cần học từ lượt kể được từ L05-1-05 và L05-1-10, nhưng vì sao mô hình đếm chưa phải lời giải phi mô hình thì không rút ra được từ L05-1-08. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: kể được bài toán và cách đếm rồi giải hệ, nhưng chỗ $p$ vào phép Bellman (L05-1-02) và chữ "Bellman" ở L05-1-08 chỉ có dưới dạng công thức hay nhãn. |
| Mạch dẫn dắt | 8,5 | Mốc 8: đúng mười bước NT-RL-14, còn chỗ chuyển L05-1-08 → L05-1-10 thiếu nhãn "có mô hình" và nhãn L05-1-04 nói tới vật chưa gặp. |
| Trực quan hóa | 8 | Mốc 8: hình xe đua và hình đếm mang ý chính, nhưng cấu trúc bài toán ở L05-1-05 và quá trình đếm ở L05-1-07, L05-1-08 vẫn viết bằng chữ; không đề xuất hình nào của vòng trước được làm. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8: hàng Mát và dòng sai số 2,18 đã nối với số liệu, còn câu "xuống 2,18" mâu thuẫn với công thức và $\tfrac14$ không có đường tính. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8: có trực giác về chiều sai số, nhưng trang không nói sai số do ít lượt, và "mất Markov" ở L05-1-09 chưa có lý do. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8: dòng một của L05-1-02 sinh ra ý "trung bình lợi tức", còn mô hình đếm chưa được gắn với phương trình Bellman và với nhãn "có mô hình" trên mặt trang. |
