# Nhận xét của Claude CLI (thay Codex): storyboard mạch 4 "Cập nhật theo lô", Bài 05 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-05/storyboard.md` tại `db89d39` cộng thay đổi chưa commit; 18 trang (L05-4-00, L05-4-01, L05-4-02, L05-4-03, L05-4-04, L05-4-05, L05-4-06, L05-4-07, L05-4-11, L05-4-12, L05-4-13, L05-4-15, L05-1-08, L05-4-08, L05-4-09, L05-4-10, L05-1-07, L05-4-14).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach4-2026-12-30-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,00).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 4 "Cập nhật theo lô", Bài 05: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L05-4-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
Tôi đã đọc xong storyboard mạch 4, nhận xét trước, phần chung và §4 của ghi chú, và đã tính lại các số. Báo cáo ở dưới.

# Nhận xét storyboard mạch 4 "Cập nhật theo lô", Bài 05 (bản sau chỉnh sửa vòng 3)

## 1. Kể lại như sinh viên

*Tôi chỉ đọc mục "Mặt trang" và mô tả hình của 16 trang. Các mục "Số đếm", "Quyết định", ghi chú diễn giả và ghi chú bài giảng không được dùng để lấp chỗ trống.*

### 1.1. Ý đồ của mạch

Em có hai lượt xe đua. TD(0) học từ hai lượt này bằng cách sửa bảng sau mỗi chuyển, nên khi đảo thứ tự hai lượt, giá trị Nóng lệch 1,36 (L05-4-01). Mạch này giữ bảng cố định trong cả một lượt quét qua mọi mẫu: các sai lệch được cộng dồn rồi ghi một lần, nên thứ tự không còn ảnh hưởng tới kết quả. Lặp nhiều lượt quét thì mục tiêu Monte Carlo dừng ở trung bình mẫu, còn mục tiêu TD dừng ở nghiệm của mô hình đếm. Mạch so hai điểm dừng này với $v_\pi$: trên xe đua, Monte Carlo gần $v_\pi$ hơn; trên A–B, TD hợp lý hơn nếu quá trình là Markov. Cuối cùng mạch nêu điều kiện đủ cho bước học.

Những chỗ em không kể lại được:
- **Vì sao phải quét lại cùng hai lượt nhiều lần.** Câu "Chỉ có hai lượt để học" chỉ nói dữ liệu ít, không nói muốn dùng lại dữ liệu. Em chỉ thấy chữ "lặp" ở listing. **Không rút ra được từ trang chiếu** L05-4-01, L05-4-02.
- **Vì sao không dựng mô hình đếm rồi giải hệ luôn.** L05-4-08 nói nghiệm TD theo lô chính là nghiệm của mô hình đếm, nhưng lợi ích của việc quét (không lưu mô hình, mỗi lượt quét tỉ lệ với số mẫu) không có trên trang. **Không rút ra được từ trang chiếu** L05-4-04, L05-4-08.
- **Nghiệm TD theo lô trùng với mốc "đếm tần suất rồi giải hệ" ở đầu bài.** L05-4-08 có hình mô hình đếm nhưng không có giá trị nghiệm và không có câu nối với mốc đó. **Không rút ra được từ trang chiếu** L05-4-08.

### 1.2. Các phương pháp

**Cập nhật theo lô (L05-4-02 đến L05-4-04).**
- *Ý tưởng:* trong một lượt quét, mọi mẫu trừ dự báo của cùng một bảng đầu lượt quét. Các phần lệch được cộng vào bảng gia số rồi ghi một lần.
- *Các bước:*
  1. Khởi tạo bảng bằng 0.
  2. Đầu lượt quét, đặt gia số về 0.
  3. Với mỗi mẫu, lấy mục tiêu (mục tiêu TD, hoặc lợi tức lần ghé đầu nếu chọn Monte Carlo), trừ dự báo đầu lượt quét và cộng phần lệch vào ô của trạng thái mẫu rời đi.
  4. Hết mẫu thì sửa mọi ô cùng lúc bằng bước học nhân gia số.
  5. Dừng khi thay đổi lớn nhất nhỏ hơn ngưỡng, hoặc khi hết số lượt quét cho phép.
- *Vì sao bỏ được phụ thuộc thứ tự:* bốn đóng góp 2, 2, 1, 2 đều đọc bảng 0, và tổng không đổi khi đổi thứ tự cộng (H20).
- *Khác TD(0) ở đâu:* TD(0) trực tuyến đọc ô Nóng vừa bị sửa (phi ví dụ ở L05-4-02).

Chỗ còn vướng:
- **L05-4-02, bước học:** hai hàng nền dùng $\alpha=\tfrac12$, hàng theo lô dùng $\tfrac18$. Em không biết vì sao phải đổi, và có nên nghĩ độ lệch biến mất là nhờ bước nhỏ hơn không. **Không rút ra được từ trang chiếu** L05-4-02.
- **L05-4-02, ô Nóng:** độ lệch 1,36 nằm ở Nóng, nhưng lớp theo lô chỉ tính Mát. Em phải tin rằng Nóng cũng hết lệch. **Không rút ra được từ trang chiếu** L05-4-02.
- **Mục tiêu Monte Carlo:** trang ý tưởng và trang công thức chỉ có mục tiêu TD, nên lần đầu em gặp mục tiêu Monte Carlo là ở dòng "hoặc Y ← g" của listing. Chú thích "chọn trước khi quét" đủ để em hiểu một lần chạy chỉ dùng một mục tiêu. Chỗ này đã đỡ so với bản trước.
- **Dòng tô trong listing:** trang không nói dòng tô khác so với thuật toán nào (L05-4-04).

**Theo lô với mục tiêu TD (L05-4-05, L05-4-08).** Em chạy lại được bảng: bảy chuyển gom theo nơi rời, và ở lượt quét 2 các mục tiêu được tính lại từ bảng $(\tfrac78;-\tfrac{19}8)$. Hai sai lệch của Mát có đường tính. Còn vướng:
- Hai sai lệch của Nóng, $\tfrac{61}{16}$ và $-\tfrac{61}8$, em phải tự suy.
- Bước gom "ba mẫu sang Nóng, một mẫu ở lại" thành $4[\tfrac74+\tfrac12(\tfrac14V(\mathrm M)+\tfrac34V(\mathrm N))-V(\mathrm M)]$ em phải tự làm.
- Ở L05-4-07, $n(s)$ là "số lợi tức", nên $n(\mathrm M)=2$. Sang L05-4-08, hệ số là 4. Em phải suy từ nhãn "bốn chuyển" trên hình rằng với mục tiêu TD, $n(s)$ đếm số chuyển.

**Theo lô với mục tiêu Monte Carlo (L05-4-06, L05-4-07).** Em kể được: bốn lợi tức cố định, và mỗi lượt quét nhân khoảng cách tới trung bình mẫu với ¾ (hình đoạn thẳng H22). Em đọc được $n(\mathrm M)=2$ từ hình L05-4-06.

**Sự đảo chiều.** L05-4-06 kết bằng "Mát là 0,92 với TD và 0,27 với Monte Carlo". Ba trang sau, nghiệm TD ở Mát lại là −0,769, thấp hơn Monte Carlo. Vì sao TD đi lên rồi quay xuống thì **không rút ra được từ trang chiếu** L05-4-06, L05-4-09.

**Điều kiện bước học (L05-4-11).** Lần này em kể được. Với mục tiêu TD, ô mới là trung bình có trọng số của ô cũ và $\hat TV_k$, nên trọng số phải nằm trong $[0,1]$, tức $\alpha n\le1$. Với Monte Carlo, đủ là khoảng cách co lại (L05-4-07), nên $\alpha n<2$. Em cũng biết $c$ là hệ số nhân của khoảng cách tới nghiệm.

**Câu hỏi L05-4-12.** Câu hỏi giờ đã nói mục tiêu TD, nên chỉ còn một đáp án. Còn hai chỗ:
- Lời giải chỉ có "D." và một hình. Em không tự nối được với L05-4-11: ở đây $\alpha n(\mathrm M)=2$, nằm ngoài điều kiện đủ.
- Phương án "hội tụ nhanh hơn" không nói nhanh hơn so với gì.

**A–B (L05-4-10).** Em kể được mắt xích: Markov dẫn tới $v(\mathrm A)=v(\mathrm B)$, nên TD dùng được cả tám lượt. Riêng câu "sai số nhỏ hơn" không nói nhỏ hơn cái gì.

**Bài tập (L05-4-13 đến L05-4-15).**
- Hai lợi tức mới $2$ và $-4$ của lượt 3 không có đường tính. Bài tập mạch 2 về lượt 3 không có lời giải trên trang. **Không rút ra được từ trang chiếu** L05-4-14.
- Để thấy "cả hai trạng thái bị đánh giá thấp", em cần $v_\pi$ và dấu của sai số, mà cả hai đều không có trên L05-4-15.

### 1.3. Các công thức chính

- **L05-4-03, $V_{k+1}=V_k+\alpha\Delta_k$ với $\Delta_k=\sum[Y_i-V_k(s)]$:**
  - (1) là tổng sai lệch, quyết định ô dịch bao nhiêu;
  - (2) là mục tiêu của mẫu;
  - (3) là dự báo đầu lượt quét, phần bị trừ và giữ cố định;
  - $\alpha$ là phần của tổng được dùng để sửa ô.

  Dòng thay số $3\cdot2+1=7$, rồi $\tfrac78$, khớp với hình. Chưa có chú giải cho $k$ (số lượt quét đã làm) và cho chỉ số "$i:s_i=s$" (các mẫu rời $s$). Mức nhẹ.
- **L05-4-07:** dòng $\Delta_k=n[\bar g-V_k]$ cho thấy gia số kéo dự báo về trung bình mẫu. Truy hồi cho thấy khoảng cách mới bằng khoảng cách cũ nhân $1-\alpha n$. Dòng thay số ra $\tfrac34$. Em kể lại được trọn.
- **L05-4-08, $\Delta(s)=n(s)[(\hat TV)(s)-V(s)]$:**
  - $\tfrac74$ là thưởng trung bình;
  - $\tfrac14$, $\tfrac34$ là tần suất trên hình;
  - $\hat T$ là $T_\pi$ chạy trên mô hình đếm (đã có chú giải).

  Thiếu bước từ bốn mẫu riêng lẻ sang dạng gom, và thiếu giá trị nghiệm (xem 1.2).
- **L05-4-09, phép thế $-\tfrac9{64}\ne\tfrac58$:** từng số hạng khớp với dòng Mát ở L05-4-08. Em kể lại được.
- **L05-4-11:** em kể lại được dạng trộn và $c=\max_s[1-\alpha n(s)(1-\gamma)]$, có dòng thay số.

**Tóm tắt chỗ cần sửa trước:**
- L05-4-08: nghiệm, mốc đầu bài, bước gom.
- L05-4-01, L05-4-04: lý do quét lại; chi phí so với giải hệ.
- L05-4-02: bước học $\tfrac18$; ô Nóng.
- L05-4-06 → L05-4-09: sự đảo chiều.
- L05-4-14: lợi tức của lượt 3.

---

## 2. Đề xuất lần trước đã thực hiện đến đâu

| Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|
| 4.1 L05-4-12: câu hỏi nói rõ mục tiêu TD | Đã làm | Lỗi hai đáp án đã hết. Cách viết phương án chưa sửa: "hội tụ nhanh hơn" thiếu vế so sánh, "dao động đều" mơ hồ. `storyboard-chung.md` mục 1.9 lại ghi bản đầy đủ của các phương án ("hội tụ nhanh hơn với $\alpha=\tfrac18$", "dao động quanh nghiệm với biên độ không đổi"), nên người dựng trang có hai bản để chọn. |
| 4.2 L05-4-11: câu "trung bình có trọng số", $c$ tổng quát, $c$ đo gì | Đã làm tốt | Ba ý đều có. Câu nối mở bằng "Với điều kiện đủ của TD", trong khi điều kiện chỉ xuất hiện ở bảng bên dưới, nên câu nhắc tới một thứ chưa nêu. |
| 4.3 L05-4-08: $\hat T$ là $T_\pi$ trên mô hình đếm, bỏ chú giải $n(s)$, nghiệm và mốc đầu bài, dòng gom | Làm một nửa | Phần quan hệ tổng quát–riêng của $\hat T$ tốt. Ba phần chưa có trên trang: giá trị nghiệm, câu nối với mốc đầu bài, dòng gom. Mục 1.7 của `storyboard-chung.md` vẫn ghi dòng thay số "nghiệm thỏa $\hat V=\hat T\hat V$" cho trang này. |
| 4.4 L05-4-07: số ký hiệu nội dòng, dòng thay số thành công thức hiển thị, nhãn "$\alpha n=1$" | Làm phần lớn | Hai phần đầu đạt, trang còn 4 ký hiệu nội dòng. Chưa có nhãn $\alpha n=1$ nối với trường hợp riêng $\alpha_n=1/n$. |
| 4.5 L05-4-01/02/04: lý do quét lại, định nghĩa có "tập mẫu cố định", chi phí, tham số mục tiêu | Phần lớn chưa làm | Chỉ có phi ví dụ đổi "trong lượt" thành "trong lượt quét", và chú thích "chọn trước khi quét". Mục "Quyết định" của L05-4-01 ghi "câu nối nói nhu cầu dùng lại", nhưng mặt trang không nói. Câu "không lưu mô hình chuyển" bị chuyển vào ghi chú diễn giả, tức là đi ngược với đề xuất. |
| 4.6 L05-4-10: nhãn hình $\gamma=1$ và "≤ 2 bước", mắt xích $v(\mathrm A)=v(\mathrm B)$, vế so sánh, Lunar Lander | Làm phần lớn | Nhãn hình và mắt xích đạt. Câu kết vẫn thiếu "so với Monte Carlo, trên dữ liệu mới". Lunar Lander chưa có. |
| 4.7 L05-4-09: câu kết có chủ thể, viết $\tfrac34\cdot(-\tfrac{21}4)$ | Làm một nửa | Phép thế đã sửa. Câu kết vẫn là cụm rời ("…là $\tfrac34$, thật là $\tfrac14$") và không nói nghiệm TD dùng tần suất đó. |
| 4.8 L05-4-13 đến 15: câu dẫn đủ nghĩa, lợi tức lượt 3, hàng $v_\pi$, tần suất có số | Chưa làm | Cả bốn ý vẫn còn. |
| 4.9 L05-4-05: hai sai lệch của Nóng | Chưa làm | Mức nhẹ. |
| §5: các chỗ tự mâu thuẫn trong storyboard | Làm một phần | Đã sửa câu "Câu chuyện" quá mạnh (nay là "có thể") và mục "Số đếm" của L05-4-13. Vẫn còn: "Số đếm" của L05-4-02 ghi có câu "tương tự … nhưng …"; mục 1.8 ghi tên lên trang lần đầu ở L05-4-03 (thực tế ở L05-4-02); "Quyết định" của L05-4-08 ghi "nghiệm đọc trên hình". Xem mục 5. |

**Nhận định chung.** Vòng này tác giả sửa đúng ba lỗi nặng ở cuối mạch: câu hỏi có hai đáp án, lý do của điều kiện bước học, và quan hệ $\hat T$–$T_\pi$. Phần đầu mạch gần như không đổi: lý do quét lại, chi phí, và hai ô của lớp theo lô. Phần nối mạch 4 với mốc mạch 1 cũng chưa có. Một xu hướng cần dừng: các ý mà trang thiếu (chi phí, lý do chọn $\alpha=\tfrac18$, Lunar Lander) đang bị đẩy vào ghi chú diễn giả. Luật học phần lại cấm ghi chú diễn giả chứa ý mà mặt trang thiếu.

---

## 3. Kiểm trình tự NT-RL-14 (một bài toán, mười bước)

| Bước | Trang | Kết quả |
|---|---|---|
| 1 Bài toán, giới hạn Bài 04 ($p$ ở mọi trạng thái) | L05-1-05; bản đồ mạch 1 | Đạt theo bản đồ. Tệp được giao không có mặt trang của mạch 1, nên tôi không kiểm được câu chữ. |
| 2 Ví dụ chung: xe đua, $\pi_{\mathrm{deu}}$, $\gamma=\tfrac12$ | L05-1-06 đến 08, mốc mô hình đếm | Đạt |
| 3 Ứng dụng có nguồn | L05-1-09 | Đạt về vị trí. Theo mục 1.10, "Nguồn" chỉ nằm ở ghi chú diễn giả, nên cần kiểm lại rằng mặt trang có tên nguồn ngắn. |
| 4 Tính chất | L05-2-01 đến 05 | Đạt |
| 5 Ý tưởng, một cập nhật tính tay, $\alpha_n=1/n$ là trường hợp riêng | L05-2-06 đến 09; L05-3-02; L05-4-02, 03 | Đạt ở mạch 2 và 3. Ở mạch 4 chưa nói rõ hai quan hệ tổng quát–riêng. Thứ nhất, TD(0) trực tuyến là cập nhật ghi sau từng mẫu, còn cập nhật theo lô ghi sau cả lượt quét. Thứ hai, Monte Carlo theo lô với $\alpha n=1$ cho đúng trung bình mẫu, tức trường hợp $1/n$ của mạch 2. |
| 6 Listing, rồi ngay sau là chạy tay | L05-2-10 đến 12; L05-3-07 đến 09; L05-4-04 đến 06 | Đạt |
| 7 Cài đặt | L05-2-13, L05-3-10; mạch 4 không đòi | Đạt |
| 8 Đánh giá: điểm bất động, điều kiện hội tụ, chệch–phương sai, chi phí | L05-2-14 đến 18; L05-3-11 đến 14; L05-4-07 đến 11 | Mạch 4 **thiếu chi phí trên mặt trang**. Các trang đánh giá cũng xếp xen: điểm bất động (07, 08), so với $v_\pi$ (09, 10), rồi mới tới điều kiện hội tụ của TD (11). |
| 9 Cải tiến, giới hạn nêu bằng số | L05-3-01; L05-4-01 (1,36) | Đạt |
| 10 Câu hỏi, bài tập | L05-2-19/20, L05-3-15/16, L05-4-12, L05-4-13 đến 15 | Đạt. Bài tập tổng hợp có lời giải và nằm cuối mạch nội dung cuối. |

**Ranh giới với Bài 02–04.** Được giữ:
- $\hat T$ được gọi là $T_\pi$ trên mô hình đếm, không định nghĩa lại.
- L05-4-11 dùng lại tính co.
- Các giả thiết có trên trang: lượt kết thúc (L05-4-04), mỗi trạng thái có mẫu (L05-4-08), $\gamma<1$ và hai miền bước học (L05-4-11), Markov (L05-4-10).
- Chiều so sánh đúng: trên xe đua TD theo lô xa $v_\pi$ hơn; A–B là trường hợp ngược lại, kèm điều kiện.

**Điểm trừ trình tự (Mạch dẫn dắt):**
1. **L05-4-04 đến L05-4-11, thiếu chi phí (bước 8).** "Mỗi lượt quét đọc mỗi mẫu một lần" chưa phải câu chi phí. "Không lưu mô hình" và so sánh với việc giải hệ chỉ ở ghi chú diễn giả.
2. **Khung khái niệm thiếu bước "liên hệ thực tế"** cho cả cập nhật theo lô và ước lượng tương đương chắc chắn. Lunar Lander chỉ có ở ghi chú diễn giả.
3. **L05-4-06 → L05-4-09:** sự đảo chiều 0,92 → −0,769 không được báo trước.
4. **L05-4-10 → L05-4-11:** bài đi từ A–B ($\gamma=1$) về xe đua ($\gamma<1$) mà không có câu chuyển. Thứ tự này cũng lệch với thứ tự đánh giá của NT-RL-14 (điểm bất động và điều kiện hội tụ đi trước độ chệch).

---

## 4. Điểm trừ và đề xuất theo trang (theo thứ tự ưu tiên)

Số âm tiết dưới đây là ước lượng theo cách đếm của `deck_lint.py`, cần đo lại sau khi sửa.

### 4.1. L05-4-08: nghiệm, mốc đầu bài, bước gom (Ý đồ của mạch; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh)

Trang đang có một công thức hiển thị (khối `aligned`), nên còn chỗ cho công thức thứ hai.
- **Dòng gom:** thêm dòng đầu vào khối `aligned`. Đây là ý tưởng chứng minh của Mệnh đề 05.27(a) viết trên ví dụ:
  $\Delta(\mathrm M)=3\bigl[\tA2+\tB{\tfrac12}\tD{V(\mathrm N)}-\tD{V(\mathrm M)}\bigr]+\bigl[\tA1+\tB{\tfrac12}\tD{V(\mathrm M)}-\tD{V(\mathrm M)}\bigr]$.
  Dòng hiện có ($=4[\dots]$) thành dòng hai. Mỗi mẫu của hình L05-4-05 khi đó có chỗ của nó trong công thức.
- **Công thức hiển thị thứ hai:** $\tD{\hat V}=\hat T\tD{\hat V}\ \Rightarrow\ \tD{\hat V}=\bigl(-\tfrac{10}{13};-\tfrac{84}{13}\bigr)$.
- **Hình mô hình đếm:** thêm nhãn "mốc đầu bài" (3 âm tiết, không tính) cạnh nghiệm. Sinh viên sẽ thấy lượt quét TD tới đúng con số của trang đếm tần suất rồi giải hệ.
- **Nhãn $n$:** thêm nhãn "$n=4$" cạnh "bốn chuyển" và "$n=3$" cạnh "ba chuyển". Nghĩa của $n(s)$ với mục tiêu TD khi đó đọc được trên hình.

### 4.2. L05-4-01, L05-4-03, L05-4-04: lý do quét lại và chi phí (Ý đồ của mạch; Mạch dẫn dắt; Từ lý thuyết đến thuật toán)

- **L05-4-01, câu nối:** "Chỉ có hai lượt, nên cần học lại chúng nhiều lần; TD(0) sửa bảng sau mỗi chuyển." Khoảng +5, trang lên chừng 39/40. Khi đó câu "Đảo thứ tự …" trở thành hệ quả trực tiếp của việc học lại.
- **L05-4-03, câu nối:** "Lặp lượt quét trên tập mẫu cố định $\mathcal D$:" (+1). Chú giải (2) đổi thành "mục tiêu TD hay lợi tức" (+1), để mục tiêu Monte Carlo xuất hiện trước listing.
- **L05-4-04:**
  - Dòng "Thuật toán.": "Mỗi lượt quét đọc mọi mẫu một lần, tốn $O(\lvert\mathcal D\rvert)$, không lưu mô hình chuyển."
  - Bù chỗ bằng cách rút "Đầu vào:": "mẫu chuyển (mục tiêu TD) hoặc lợi tức lần ghé đầu của lượt kết thúc (Monte Carlo)." Tổng chừng 38/40.
  - Chữ ký thêm tham số: CẬP-NHẬT-THEO-LÔ($\mathcal D,\gamma,\alpha,\eta,K$, mục tiêu), với chú thích "▷ mục tiêu: TD hay Monte Carlo". Chữ trong `<pre>` không tính.
  - Thêm một chú thích trong listing: "▷ dòng tô: khác TD(0)".
- **Lựa chọn khác cho chi phí:** nếu L05-4-11 còn chỗ sau khi sửa câu nối (xem 4.7), thêm dòng "Lượt quét: $O(\lvert\mathcal D\rvert)$; giải thẳng hệ đếm: $O(\lvert\mathcal S\rvert^3)$." (chừng 8 âm tiết). Dòng này trả lời câu "sao không giải hệ luôn" và lấp bước chi phí của NT-RL-14.

### 4.3. L05-4-02: hai ô, hai thứ tự, lý do bước học (Hiểu trực quan thuật toán; Trực quan hóa)

Sửa lớp theo lô của H20, chỉ bằng nhãn ngắn (≤ 5 âm tiết, không tính):
- **Ô Mát:** hai tổng xếp chồng, "lượt 1 rồi 2: $2+2+1+2$" và "lượt 2 rồi 1: $1+2+2+2$". Một ngoặc đứng nối hai tổng, ghi "cùng tổng 7".
- **Ô Nóng:** cùng cách trình bày, "$1-10-10$" và "$-10+1-10$", cùng bằng $-19$, cho $V(\mathrm{N})=-\tfrac{19}8$. Độ lệch 1,36 ở Nóng nhờ vậy được giải quyết ngay trên ô bị lệch.
- **Bước học:** nhãn "$\tfrac18\cdot4=\tfrac12$" cạnh "$\alpha=\tfrac18$". Gia số gom bốn mẫu, nên bước $\tfrac18$ dịch ô Mát cỡ như bước $\tfrac12$ của TD(0). Nhãn này cũng chuẩn bị cho $\alpha n(s)$ ở L05-4-11.
- **Quan hệ tổng quát–riêng:** nhãn hàng nền "ghi sau từng mẫu", nhãn hàng theo lô "ghi sau cả lượt quét". Hai nhãn này đưa ý "tương tự … nhưng …" lên hình mà không tốn âm tiết.

### 4.4. L05-4-06: báo trước sự đảo chiều (Mạch dẫn dắt; Trực quan hóa)

Thay câu cuối (chừng 14 âm tiết; trang đang ở 40/40) bằng một ô nhỏ bên phải hình, hiện dần ở lượt bấm 3. Ô này chỉ dùng số có trong Ví dụ 05.14:
- **Trục:** trục ngang là lượt quét 0, 1, 2, một đoạn gãy "…", rồi giới hạn. Trục đứng là giá trị Mát.
- **Hai đường:** đường TD qua $0$, $0{,}875$, $0{,}92$, rồi nét đứt xuống $-0{,}77$. Đường Monte Carlo qua $0$, $0{,}16$, $0{,}27$, rồi nét đứt lên $0{,}625$.
- **Đường phụ:** đường mờ của Nóng theo TD, qua $0$, $-2{,}38$, $-3{,}80$, rồi tới $-6{,}46$. Đường này có nhãn "mục tiêu Mát đọc Nóng" (5 âm tiết).

Sinh viên sẽ thấy TD ở Mát chưa dừng: ba trong bốn mục tiêu của Mát đọc ô Nóng, mà ô Nóng còn đang giảm. Bootstrap hiện lên trên hình, và số $-0{,}769$ ở L05-4-09 không còn bất ngờ. Bản đầy đủ có các lượt quét 3 đến 10 thì cần số ngoài ghi chú (xem mục 6).

### 4.5. L05-4-05, L05-4-06, L05-4-07: $n(s)$ và các trường hợp của $\alpha n$ (Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh)

- **Giới thiệu $n(s)$ ngay trên trang chạy tay:** L05-4-07 hiện có hai ký hiệu mới, $\bar g$ và $n$. Thêm nhãn "$n(\mathrm M)=4$, $n(\mathrm N)=3$" vào lớp `-td` (L05-4-05) và "$n(\mathrm M)=n(\mathrm N)=2$" vào lớp `-mc` (L05-4-06). Như vậy $n(s)$ ra đời trên hai trang chạy tay với đúng hai nghĩa của nó, và L05-4-07 chỉ còn $\bar g$ là ký hiệu mới.
- **H22:** thêm hai mũi tên mờ trên đoạn thẳng:
  - "$\alpha n=1$: tới ngay $\bar g$", kèm nhãn "như $1/n$ ở mạch 2". Đây là quan hệ tổng quát–riêng mà yêu cầu chung đòi.
  - "$\alpha n=1{,}5$: vượt, vẫn gần hơn". Mũi tên này cho trực giác vì sao Monte Carlo được tới $2$.

  Nhãn cũng làm phương án C của L05-4-12 trở thành nhầm lẫn có lý do.
- **Câu mệnh đề:** "giảm sau mỗi lượt quét" yếu hơn kết luận. Nên viết: "… khoảng cách tới trung bình mẫu nhân với $\lvert1-\alpha n(s)\rvert<1$ sau mỗi lượt quét." Số âm tiết gần như cũ.

### 4.6. L05-4-10: vế so sánh và liên hệ thực tế (Mạch dẫn dắt; Ý đồ của mạch)

- **Câu kết:** "Nghiệm TD theo lô ước lượng A từ cả tám lượt, nên được kỳ vọng sai số nhỏ hơn Monte Carlo trên dữ liệu mới." Khoảng +9, trang lên chừng 38/40.
- **Ô thứ ba của hình** (theo TB25, ví dụ khác chỉ một dòng kết quả):
  - tiêu đề ô "Lunar Lander", "ô không Markov";
  - hai cột "sai số kiểm tra": Monte Carlo $1\,627$, TD theo lô $1\,836$ (Tình huống 05.1).

  Mọi nhãn ≤ 5 âm tiết. Ô này lấp bước "liên hệ thực tế" cho cả hai khái niệm và cho thấy giả thiết Markov quyết định chiều so sánh.
- **Đổi tiêu đề trang (tùy chọn):** nếu dùng ô thứ ba, có thể đổi tiêu đề thành "Markov hay không: hai trạng thái A, B và Lunar Lander".

### 4.7. L05-4-11 và thứ tự các trang đánh giá (Mạch dẫn dắt; Hiểu trực quan thuật toán)

- **Câu nối:** "Khi $0<\alpha n(s)\le1$, ô mới là trung bình có trọng số của ô cũ và $(\hat T\tD{V_k})(s)$:" Câu này bỏ chỗ nhắc tới điều kiện chưa nêu và giảm chừng 6 âm tiết, đủ chỗ cho dòng chi phí ở 4.2.
- **Thứ tự (khuyến nghị):** chuyển L05-4-11 lên ngay sau L05-4-08. Thứ tự mới là 07 (điểm bất động và điều kiện, Monte Carlo) → 08 (điểm bất động, TD) → 11 (điều kiện, TD) → 09 (so với $v_\pi$) → 10 (A–B) → 12. Thứ tự này:
  - khớp thứ tự đánh giá của NT-RL-14;
  - giữ cấu trúc song song với L05-4-07;
  - bỏ bước nhảy từ $\gamma=1$ về $\gamma<1$;
  - đặt A–B (Markov) ngay trước bài tập, mà câu (c) của bài tập hỏi chính về độ lệch của mô hình đếm.

  Nếu giữ thứ tự cũ, câu nối L05-4-11 cần mở bằng "Trở lại xe đua, $\gamma=\tfrac12$:".

### 4.8. L05-4-12: câu đủ nghĩa, lời giải có lý do, đồng bộ với mục 1.9 (Hiểu trực quan thuật toán)

- **Câu hỏi:** "Theo lô với mục tiêu TD và $\alpha=\tfrac12$, giá trị Mát biến đổi thế nào qua các lượt quét?" Nhãn "từ bảng 0" chuyển lên điểm đầu của hình lời giải. Kết luận phân kỳ cũng không phụ thuộc bảng đầu.
- **Phương án:** "hội tụ, nhanh hơn khi $\alpha=\tfrac18$" / "dao động, biên độ không đổi" / "hội tụ về trung bình mẫu" / "đổi phía quanh nghiệm, biên độ tăng". Cùng câu hỏi mới, tổng chừng 47 âm tiết, vượt trần 40. Có thể bỏ "quanh nghiệm" ở D, vì đường nét đứt trên hình đã chỉ nghiệm; nếu vẫn vượt, rút gọn câu hỏi thêm.
- **Hình lời giải:** thêm nhãn "$\alpha n(\mathrm M)=2$" và "ngoài điều kiện đủ" (5 âm tiết). Lời giải khi đó nối được với L05-4-11.
- **Mục 1.9 của `storyboard-chung.md`:** sửa cho trùng chữ với mặt trang.

### 4.9. L05-4-09: câu kết có chủ thể (Liên kết ví dụ–toán)

"Ở đây Monte Carlo lần ghé đầu gần $\tD{v_\pi}$ nhất; nghiệm TD dùng tần suất Mát sang Nóng $\tfrac34$, còn xác suất thật là $\tfrac14$." Khoảng +5, trang lên chừng 78/80.

### 4.10. L05-4-13 đến L05-4-15: bài tập tự kiểm được (Liên kết ví dụ–toán)

- **L05-4-13:**
  - Câu dẫn: "**Câu hỏi:** Với ba lượt trên và $\tB\gamma=\tfrac12$, trả lời ba câu sau."
  - Câu (c): "So hai nghiệm với $\tD{v_\pi}$ và giải thích độ lệch của mô hình đếm."
  - Về trần: trang này không có lời giải trên mặt trang, nên theo NT-RL-20 trần có thể là 80 chứ không phải 40 (xem mục 6).
- **L05-4-14:** công thức hiển thị thứ nhất đổi thành `aligned`. Dòng đầu là hai lợi tức của lượt 3: $2+\tfrac12\cdot2+\tfrac14\cdot1+\tfrac18(-10)=2$ và $1+\tfrac12(-10)=-4$.
- **L05-4-15:**
  - Hệ viết theo khuôn của L05-4-08: $\hat V(\mathrm M)=\tfrac{11}6+\tfrac12\bigl(\tfrac26\hat V(\mathrm M)+\tfrac46\hat V(\mathrm N)\bigr)$. Hệ số $\tfrac16$, $\tfrac13$ khi đó có nguồn rõ từ bảng đếm.
  - Bảng sai số ghi có dấu: Monte Carlo $-0{,}33$; $+0{,}11$. TD $-1{,}71$; $-1{,}31$. Dấu âm của TD tự nói "đánh giá thấp".
  - Câu cuối: "Mát sang Nóng $\tfrac23$ thay vì $\tfrac14$, Nóng vào Quá nhiệt $\tfrac35$ thay vì $\tfrac12$: mô hình đếm đánh giá thấp cả hai." Chừng +6, cần đo lại.

### 4.11. L05-4-05: sai lệch của Nóng (Liên kết ví dụ–toán; mức nhẹ)

Nối khối `aligned` thêm hai dòng: $\tC{1+\tfrac12\cdot\tfrac78}-\tD{(-\tfrac{19}8)}=\tfrac{61}{16}$ và $\tC{-10}-\tD{(-\tfrac{19}8)}=-\tfrac{61}8$. Vẫn là một công thức hiển thị.

---

## 5. Kiểm số liệu và độ nhất quán của storyboard

**Số liệu tôi đã tính lại và thấy đúng:**
- 1,36 ở L05-4-01;
- $7$, $\tfrac78$ ở L05-4-02 và L05-4-03;
- cả bốn hàng bảng của L05-4-05 và L05-4-06, kể cả $-\tfrac1{16}$, $\tfrac9{16}$, $\tfrac{59}{64}$, $-\tfrac{487}{128}$, $\tfrac{35}{128}$, $-\tfrac{147}{64}$;
- $\tfrac34$ và $\tfrac5{32}$ của H22;
- các sai số và $-\tfrac9{64}$ ở L05-4-09;
- $\tfrac{13}{16}$ ở L05-4-11;
- các điểm $3{,}5$ và $-6{,}25$ ở L05-4-12;
- lợi tức $2$ và $-4$ của lượt 3; $\tfrac{13}{12}$, $-\tfrac{29}6$; bảng đếm $6/2/4$, $5/1/1/3$; $\hat r=(\tfrac{11}6;-\tfrac{28}5)$; nghiệm $(-\tfrac{13}{43};-\tfrac{269}{43})$; bốn sai số $0{,}33$, $0{,}11$, $1{,}71$, $1{,}31$.

Xác suất thật để đối chiếu ở 4.10: từ Mát sang Nóng $\tfrac14$, từ Nóng vào Quá nhiệt $\tfrac12$.

**Chỗ tự mâu thuẫn, cần sửa để người dựng trang không làm theo bản cũ:**
- **L05-4-02 "Số đếm":** còn ghi "Câu 'tương tự … nhưng …' lên mặt trang", nhưng mặt trang không có câu này. Mục 1.5 của `storyboard-chung.md` cũng còn ghi vòng rút gọn "mở bằng câu 'tương tự … nhưng …'".
- **Mục 1.8 của `storyboard-chung.md`:** ghi tên "cập nhật theo lô (batch updating)" lên trang lần đầu ở L05-4-03, nhưng thực tế ở dòng định nghĩa L05-4-02.
- **L05-4-07:** "Số đếm" ghi ba ký hiệu nội dòng, "Quyết định" ghi hai, đếm thực tế là bốn ($\bar g(s)$, $n(s)$, $s$, $\alpha n(s)\in(0,2)$). Vẫn trong trần.
- **L05-4-08:** "Quyết định" ghi "nghiệm đọc trên hình", mô tả hình không có nghiệm. Mục 1.7 ghi dòng thay số $\hat V=\hat T\hat V$, mặt trang cũng không có.
- **Mục 1.5, bước 7:** ghi "câu chi phí ở L05-4-04", nhưng mặt trang L05-4-04 không có câu chi phí.
- **Mục 1.9:** phương án của L05-4-12 khác chữ với mặt trang (xem 4.8).
- **Ý chỉ ở ghi chú diễn giả:** lý do chọn $\alpha=\tfrac18$ (L05-4-02), "không lưu mô hình chuyển" (L05-4-04), "nghiệm TD tin tần suất ¾" (L05-4-09), Lunar Lander và chi phí (L05-4-09, L05-4-11). Luật học phần cấm ghi chú diễn giả chứa ý mà mặt trang thiếu. Mỗi ý cần đưa lên trang (mục 4 đã chỉ chỗ) hoặc bỏ khỏi ghi chú diễn giả.

---

## 6. Câu hỏi cho tác giả

Không có điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Ba việc dưới đây cần tác giả quyết.

1. **Hình đường đi đầy đủ (L05-4-06).** Bản ở 4.4 chỉ dùng lượt quét 0, 1, 2 và giới hạn, đều có trong ghi chú. Muốn thấy rõ hai đường cắt nhau giữa lượt quét 3 và 4 thì cần thêm giá trị của các lượt quét 3, 4, 5, 10 (đã tính ở nhận xét trước: TD $0{,}680$; $0{,}377$; $0{,}100$; $-0{,}597$). Tác giả có bổ sung các số này vào Ví dụ 05.14 không (P1)?
2. **Trang "Bài tập: …" không lời giải ở cuối mạch 4.** Deck đang ở trần 72 trang. Bài tập tổng hợp L05-4-13 đến 15 có được tính là bài tập cuối mạch 4 không? Nếu không, trang nào sẽ được gộp?
3. **Trần của L05-4-13.** Trang mở bằng "Bài tập …" và không có lời giải trên mặt trang, nên theo NT-RL-20 trần là 80. Điều phối viên lại chốt 40. Nếu trần là 80, đề xuất ở 4.10 vừa trần mà không phải cắt chữ.

---

## 7. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: nhu cầu bỏ phụ thuộc thứ tự rõ từ L05-4-01, nhưng lý do quét lại nhiều lần, lợi ích so với giải hệ (L05-4-04) và việc nghiệm TD trùng mốc đầu bài (L05-4-08) vẫn cần kiến thức ngoài trang. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: các bước, listing và chạy tay khớp nhau, câu hỏi L05-4-12 đã hết hai đáp án, nhưng lý do đổi bước học và ô Nóng của lớp theo lô (L05-4-02) cùng sự đảo chiều của TD (L05-4-06 → 09) chưa rút ra được từ trang. |
| Mạch dẫn dắt | 8 | Mốc 8: mỗi trang đẩy mạch thêm một bước, nhưng còn hai lệch NT-RL-14 (thiếu chi phí ở bước 8, thiếu liên hệ thực tế của hai khái niệm) và hai chỗ chuyển thiếu lý do (06 → 09, 10 → 11). |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: H20 đến H24 mang ý chính, nhưng lớp theo lô chưa vẽ hai thứ tự và ô Nóng, còn quá trình tiến tới hai nghiệm qua các lượt quét chưa được vẽ. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: các công thức chính đều có dòng thay số và số hạng có nghĩa, còn bước gom ở L05-4-08, nghĩa TD của $n(s)$, lợi tức lượt 3 ở L05-4-14 và tần suất ở L05-4-15 chưa có đường tính. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: L05-4-11 nay có trực giác trung bình có trọng số và hệ số co tổng quát, A–B có mắt xích Markov, nhưng điểm bất động của TD (L05-4-08) chưa có dòng gom làm ý tưởng chứng minh trên ví dụ. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: dòng đặt lại gia số, dòng ghi đồng thời và dòng dừng gắn với tính chất bảng cố định, nhưng việc chọn mục tiêu chưa là tham số và chưa được nêu trước listing, còn chi phí không lưu mô hình chưa lên trang. |
