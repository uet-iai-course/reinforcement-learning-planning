# Nhận xét của Claude CLI (thay Codex): storyboard mạch 3 "Sai phân thời gian TD", Bài 05 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-05/storyboard.md` tại `db89d39` cộng thay đổi chưa commit; 18 trang (L05-3-00, L05-3-01, L05-3-02, L05-3-03, L05-3-04, L05-3-05, L05-3-06, L05-3-07, L05-3-08, L05-3-09, L05-3-10, L05-3-11, L05-3-14, L05-3-15, L05-3-16, L05-3-12, L05-3-13, L05-1-02).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach3-2026-12-30-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng -0,07).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 3 "Sai phân thời gian TD", Bài 05: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L05-3-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard mạch 3 "Sai phân thời gian TD(0)", Bài 05 (vòng sau chỉnh sửa)

Tôi tính lại bằng phân số các số mới hoặc có đổi trong vòng này. Tất cả đều đúng:
- bảy hàng chạy tay ở L05-3-08 và L05-3-09;
- $v_{\pi_1}=(\tfrac72;\tfrac52)$;
- bốn đóng góp $-\tfrac32,\tfrac{13}4,-\tfrac38,-\tfrac58$ với bảng cố định $(1;-5)$;
- độ chệch $\tfrac3{34}$;
- các phần 1,35 + 2,53 = 3,88 và 26,85 + 2,05 = 28,90;
- $\mathbb E[Y]=-1$ và $\operatorname{Var}=16{,}5$ ở L05-3-15.

Bản này đã nhận ba đề xuất P1 (một phần), P3 (một phần) và P5 của lần trước. P2, P4, P6, P7 và phần lớn P8 chưa được xử lý, và nhật ký quyết định không ghi lý do.

---

## 1. Kể lại như sinh viên

*Chỉ dựa vào mục "Mặt trang" và mô tả hình dự kiến.*

### 1.1. Ý đồ của mạch

Monte Carlo phải chờ lượt kết thúc mới có lợi tức để sửa bảng. Trên lượt 1, bảng chỉ đổi sau bước thứ tư. Dưới chính sách $\pi_1$ (nhanh ở Mát, chậm ở Nóng), xe không bao giờ vào Quá nhiệt, nên Monte Carlo không cập nhật lần nào, dù giá trị thật $(\tfrac72;\tfrac52)$ vẫn tồn tại (L05-3-01).

Mạch đưa ra TD(0). Sau mỗi chuyển, TD(0) lấy phần thưởng vừa nhận cộng giá trị ước lượng đã chiết khấu của trạng thái kế làm mục tiêu, rồi sửa bảng ngay. Mạch chạy tay cách này trên hai lượt và nêu ba lưu ý cài đặt. Sau đó mạch đánh giá cái giá phải trả: mục tiêu có thể chệch khi bảng sai, mục tiêu lý tưởng có phương sai không lớn hơn lợi tức, và với điều kiện Robbins–Monro thì bảng hội tụ về $v_\pi$. Mạch kết thúc bằng bảng so sánh với Monte Carlo.

Hai chỗ hở:
- **Vì sao sau độ chệch phải xét phương sai:** không rút ra được từ trang chiếu (L05-3-11 → L05-3-12). Ở vòng này câu nối của L05-3-12 đã được thay bằng dòng ý tưởng chứng minh, nên chỗ chuyển còn trống hơn trước.
- **TD(0) có thật sự học được dưới $\pi_1$ không:** không rút ra được từ trang chiếu (L05-3-01, L05-3-10). L05-3-10 nói "lượt bị cắt vẫn dùng được", nhưng không trang nào cho kết quả dưới $\pi_1$. Vấn đề mở bằng một con số ở L05-3-01 không được đóng lại bằng một con số.

### 1.2. Các phương pháp

**Đánh giá của Bài 04 (khung trái hình L05-3-02).** Phương pháp này lấy kỳ vọng theo $p$ trên mọi nhánh từ Mát. Em chỉ cần nhận ra nó để so sánh.

**Monte Carlo lần ghé đầu (nhắc lại ở L05-3-01, L05-3-04, L05-3-14).** Mục tiêu là lợi tức. Nó không đọc bảng, không chệch, nhưng phải giữ cả lượt và chỉ cập nhật khi lượt kết thúc.

**TD(0).**
- *Ý tưởng.* Lợi tức bằng phần thưởng đầu cộng phần đuôi đã chiết khấu. Phần đuôi chưa biết thì thay bằng giá trị ước lượng của nơi vừa tới, nên bảng sửa được ngay sau một chuyển.
- *Từng bước.*
  1. Đặt mọi giá trị và bộ đếm bằng 0.
  2. Mỗi lượt quan sát trạng thái đầu. Chọn hành động theo chính sách, rồi nhận phần thưởng và trạng thái kế.
  3. Đọc ô của trạng thái kế, hoặc dùng 0 nếu đó là trạng thái kết thúc. Cộng phần thưởng với giá trị đó đã chiết khấu để được mục tiêu.
  4. Trừ dự báo cũ ở nơi vừa rời để được sai số. Tăng bộ đếm, rồi dời dự báo một phần $\alpha$ của sai số.
  5. Dừng lượt khi gặp trạng thái kết thúc hoặc đủ $L$ bước. Bảng giữ nguyên khi sang lượt sau.
- *Mới ở vòng này, rút ra được.* Listing chỉ tô dòng mục tiêu của `CẬP-NHẬT-TD`, kèm chú thích "dòng 2–5 như CẬP-NHẬT-TRUNG-BÌNH". Em thấy quy tắc cập nhật của mạch 2 giữ nguyên, chỉ mục tiêu đổi.
- *Vì sao giải được vấn đề.* Mỗi cập nhật chỉ cần một chuyển, và ở điểm cắt mục tiêu đọc $V(S_L)$ (L05-3-10). Thông tin lan ngược qua bảng: ở $t=2$ của lượt 1, mục tiêu đọc giá trị Nóng vừa ghi. Phần thưởng $-10$ tới Mát ở lượt 2 qua ô Nóng.
- *Vì sao bảng vẫn về đúng dù mục tiêu chệch (L05-3-13).* Trung bình, mục tiêu bằng $T_\pi V$. $T_\pi$ co về $v_\pi$. Điều kiện (1) cho bảng đi đủ xa, điều kiện (2) làm nhiễu tắt dần.
- *Khác Monte Carlo.* Mục tiêu đọc bảng, cập nhật sau mỗi chuyển, không giữ lượt, và dùng mọi lần ghé.
- *Chỗ em chưa tự giải thích được:*
  - Vì sao TD(0) dùng mọi lần ghé, còn Monte Carlo của mạch 2 chỉ dùng lần ghé đầu: **không rút ra được từ trang chiếu** (L05-3-07). Câu dẫn chỉ nói "kể cả ở trạng thái đã ghé".
  - $n$ trong $\alpha_n(s)$ chính là $N(s)$ ở dòng 4 của listing: **không rút ra được từ trang chiếu** (L05-3-13).
  - Vì sao được phép thay $G_{t+1}$ bằng $V(S_{t+1})$: em chỉ đoán được từ chữ "ước lượng" trong tiêu đề L05-3-02. Trang không nói $V(S_{t+1})$ là dự báo của chính $G_{t+1}$.

**Mục tiêu bootstrap (L05-3-04, L05-3-05).** Đây là mục tiêu đọc một ô đang học của bảng. Chuyển Nóng sang Mát đọc $V(\mathrm M)=1$, nên là mục tiêu bootstrap. Chuyển vào Quá nhiệt đọc ô cố định bằng 0, nên không bootstrap, và mục tiêu bằng $G_3$. Khi $\gamma=0$, hai mục tiêu trùng nhau. Em kể được trọn khái niệm này.

### 1.3. Các công thức chính

- **$G_t=R_{t+1}+\gamma G_{t+1}$ (L05-3-02).** Kể được trọn. Hình đi từ $2+\gamma\cdot0=2$ tới giá trị mới 1, với hai nhãn $\gamma$ và $\alpha$ tách riêng.
- **Cập nhật TD và $\delta_t$ (L05-3-03).** (1) là thưởng vừa nhận, (2) là giá trị kế đã chiết khấu, (3) là dự báo cũ. *Mới ở vòng này:* nhãn $V(\mathrm M)$, $V(\mathrm N)$ dưới các số cho em biết đây là chuyển Nóng sang Mát, và ô Mát bằng 1 là kết quả của trang trước. Kể được trọn.
- **Mệnh đề 05.17 (L05-3-06).** Vế trái là sai số Monte Carlo, vế phải là tổng các sai số TD đã chiết khấu. Hình cho tổng $\tfrac34=\tfrac74-1$. Cặp $-\tfrac52/+\tfrac52$ nằm ở đâu trong $-\tfrac32$ và $\tfrac{13}4$ thì **không rút ra được từ trang chiếu** (L05-3-06), vì hình không khai triển mỗi $\delta_k$.
- **Mệnh đề về độ chệch (L05-3-11).**
  - Dòng một: trung bình sai số TD bằng $T_\pi V$ trừ dự báo. Dòng hai: độ chệch bằng $\gamma$ nhân tổng có trọng số các sai số của bảng ở trạng thái kế.
  - Ba chỗ **không rút ra được từ trang chiếu** (L05-3-11). Hình ghi xác suất ½, ½ theo phần thưởng, còn dòng thay số dùng ¾, ¼ theo trạng thái kế. Số $\tfrac{84}{17}$ là $-v_\pi(\mathrm N)$, nhưng trang không nói. Điểm "đích trung bình $\tfrac32$" trên hình không được gọi là $(T_\pi V)(\mathrm M)$.
- **Định lý phương sai (L05-3-12).** Mục tiêu lý tưởng bỏ phần phương sai của tương lai. Trên thanh Mát, 3,88 tách thành 1,35 và 2,53. *Mới ở vòng này:* dấu "≤" và dòng ý tưởng chứng minh đã có. Vẫn **không rút ra được từ trang chiếu** (L05-3-12):
  - lý do của $\gamma^2$;
  - nguồn của các trọng số ¾, ¼;
  - đường tính của số 1,35.
- **Robbins–Monro (L05-3-13, L05-3-14).** Kể được trọn, chỉ còn chỗ hở về $n$ nêu ở mục 1.2.
- **Câu hỏi L05-3-15.** Cây ba nhánh đủ dữ kiện, nên em tự tính được.

---

## 2. Đề xuất lần trước đã được thực hiện đến đâu

| Đề xuất lần trước | Trang | Trạng thái | Đánh giá |
|---|---|---|---|
| P1: chỉ tô dòng đổi, chú thích "dòng 2–5 như CẬP-NHẬT-TRUNG-BÌNH" | L05-3-07 | Đã làm | Tốt. Đây là thay đổi có ích nhất của vòng. Chú thích hơi lệch, vì thủ tục của mạch 2 chỉ có hai dòng (Đ4). |
| P1: câu lý do dùng mọi lần ghé (tính Markov); bỏ "bước hằng tùy chọn" ở Đầu vào | L05-3-07 | Chưa làm | "Đầu vào: thêm … bước hằng tùy chọn" còn gây hiểu nhầm, vì Monte Carlo của mạch 2 cũng đã có bước hằng tùy chọn. |
| P2: trọng số ¾, ¼ có nghĩa; nhắc $T_\pi$; tính Markov | L05-3-11 | Chưa làm | Nhật ký không có vòng 3 cho trang này. Đây là chỗ hở lớn nhất còn lại. |
| P3: thêm "≤" | L05-3-12 | Đã làm | Tốt. |
| P3: lý do $\gamma^2$, nhãn trọng số, câu "đổi lại", giá trị $Y^*$ trên hình | L05-3-12 | Làm khác đề xuất | Dòng ý tưởng chứng minh (lấy từ ghi chú) là bổ sung tốt. Nhưng câu "Luật phương sai toàn phần tách hai phần." thiếu bổ ngữ. Câu "đổi lại" bị bỏ, nên chuyển từ L05-3-11 sang thiếu lý do. |
| P4: khai triển $\delta_k$ trên hình H14, dòng chứng minh | L05-3-06 | Chưa làm | Cơ chế triệt tiêu vẫn phải đoán. |
| P5: ngữ cảnh dòng thay số bằng nhãn dưới số | L05-3-03 | Đã làm đủ | Tốt. Dòng thay số nay nối với kết quả của L05-3-02. |
| P6: "dự báo của nó"; tiêu đề hai khung hình | L05-3-02 | Chưa làm | Câu "Trở lại chính sách chọn đều" được thêm theo nhận xét khác, và đạt. |
| P7: "hàng 2"; ô "Giá trị mới" cùng dạng | L05-3-08, L05-3-09 | Chưa làm | Vẫn đọc nhầm "hàng 2" thành hàng $t=2$ được. |
| P8: lời giải có 3,88 | L05-3-15 | Đã làm | Tốt. |
| P8: khóa 5 nói "về $v_\pi$" | L05-3-00 | Đã làm | Tốt. |
| P8: câu phi ví dụ ở L05-3-05; nhãn $n=N(s)$ ở L05-3-13; nhãn "không đặt bằng 0" ở L05-3-10 | ba trang | Chưa làm | Đều không tốn âm tiết hoặc tốn rất ít. |
| P8: đánh số kết quả đồng bộ | L05-3-06, L05-3-11–13 | Giữ, có lý do | Chấp nhận được: chỉ Mệnh đề 05.17 mang số, vì đề bài L05-3-16 nhắc tới nó. |

---

## 3. Kiểm trình tự NT-RL-14 (mười bước, một bài toán) và ranh giới

Mạch 1, 2, 4 chỉ kiểm được qua bảng 1.5 và bản đồ mạch của `storyboard-chung.md`.

| Bước | Vị trí | Kết quả |
|---|---|---|
| 1. Bài toán (giới hạn Bài 04: cần $p$) | L05-1-05 | Đúng vị trí. |
| 2. Ví dụ (xe đua, chọn đều, $\gamma=\tfrac12$) | L05-1-06–08 | Đúng. |
| 3. Ứng dụng có nguồn | L05-1-09 | Đúng vị trí. Nguồn chỉ ở ghi chú diễn giả theo mục 1.10. Nên có tác giả và năm trên mặt trang. |
| 4. Tính chất | L05-2-01–05 | Đúng. |
| 5. Ý tưởng kèm cập nhật tính tay | L05-2-06; L05-3-02 | Đúng. Hình của L05-3-02 có trọn đường tính. |
| 6. Listing rồi chạy tay hiện dần | L05-3-07 → L05-3-08, 09 | Đúng, không có trang chen giữa. |
| 7. Cài đặt, không mã | L05-3-10 | Đúng. |
| 8. Đánh giá | L05-3-11–14 | Đủ độ chệch, phương sai, hội tụ, chi phí. |
| 9. Cải tiến mở bằng giới hạn có số | L05-3-01 (0 cập nhật dưới $\pi_1$) | Mở đúng, nhưng chưa đóng (điểm trừ dưới). |
| 10. Câu hỏi, bài tập; bài tổng hợp có lời giải ở mạch nội dung cuối | L05-3-15, 16; L05-4-13–15 | Đúng. |

**Ranh giới với Bài 02–04.**
- Mạch không định nghĩa lại $T_\pi$ hay tính co, và không khẳng định TD tốt hơn Monte Carlo: bảng nhỏ ở L05-3-09 cho kết quả trái chiều ở hai trạng thái.
- Ở L05-3-11, $T_\pi$ và $P_\pi$ được dùng mà không có dòng "Nhắc lại:".
- **Tính Markov vẫn không xuất hiện trên mặt trang nào của mạch 3.** Ghi chú lại đặt nó trong chứng minh Định lý 05.21, Nhận xét 05.24 và hàng "Tính Markov" của bảng so sánh §3.4.

### Điểm trừ của "Mạch dẫn dắt"

1. **L05-3-11 → L05-3-12: chuyển thiếu lý do.** Không chỗ nào nói phương sai là thứ TD được bù lại khi chấp nhận độ chệch. Sửa ở Đ2, không tốn âm tiết.
2. **Bước "kết quả" của vòng rút gọn không trả lời giới hạn đã nêu (mới).** L05-3-01 đặt vấn đề "dưới $\pi_1$, 0 cập nhật". Kết quả duy nhất của mạch là bảng sai số trên hai lượt có kết thúc (L05-3-09), và nó không nói gì về $\pi_1$. Ghi chú có đúng con số cần thiết (Nhận xét 05.19: 50 lượt cắt ở bước 200, $\alpha=0{,}05$, bảng cách $(\tfrac72;\tfrac52)$ không quá 0,3). Sửa ở Đ5.
3. **L05-3-05: liên hệ thực tế (TD-Gammon) đứng trước tính chất (L05-3-06).** Thứ tự này ngược khung khái niệm của tác giả. Lỗi nhỏ, nhưng không có lý do ghi trong nhật ký.

---

## 4. Điểm trừ và đề xuất, xếp theo ưu tiên

Mọi đề xuất giữ nguyên số trang. Chữ trong `\underbrace` của công thức hiển thị, chú thích `▷` trong `<pre>`, tiêu đề trang và nhãn hình ≤ 5 âm tiết không tính âm tiết.

### Đ1. Một cây ba nhánh chạy qua L05-3-11, L05-3-12 và L05-3-15
*Tiêu chí: Liên kết ví dụ–toán, Trực quan hóa, Cân bằng trực giác–chứng minh.*

Hình H18 của câu hỏi đã có cây ba nhánh từ Mát:
- chậm, ở lại Mát, xác suất ½;
- nhanh, ở lại Mát, xác suất ¼;
- nhanh, sang Nóng, xác suất ¼.

Dùng cùng cây này ở hai trang đánh giá, mỗi trang với một bảng khác.

- **L05-3-11, hình H16.** Đặt cây bên trái trục số, bảng $V=(0;0)$.
  - Đầu ba nhánh ghi mục tiêu 1, 2, 2.
  - Ngoặc gom hai nhánh "ở lại Mát" ghi "¾", nhánh "sang Nóng" ghi "¼".
  - Trên trục, điểm 1 và điểm 2 mỗi điểm mang ½. Điểm $\tfrac32$ ghi "$(T_\pi V)(\mathrm M)$" thay cho chỉ "đích trung bình".
  - Sinh viên khi đó thấy trên cùng một cây cả cách gom ½/½ theo phần thưởng lẫn cách gom ¾/¼ theo trạng thái kế.
- **L05-3-11, dòng thay số, không tốn âm tiết:**
  $\tfrac12\Bigl[\underbrace{\tfrac34}_{P_\pi(\mathrm M\mid\mathrm M)}\underbrace{\bigl(0-\tfrac{24}{17}\bigr)}_{V(\mathrm M)-v_\pi(\mathrm M)}+\underbrace{\tfrac14}_{P_\pi(\mathrm N\mid\mathrm M)}\underbrace{\bigl(0+\tfrac{84}{17}\bigr)}_{V(\mathrm N)-v_\pi(\mathrm N)}\Bigr]=\tfrac3{34}$.
- **L05-3-11, dòng nhắc lại** (khoảng +11, trang lên khoảng 35): "**Nhắc lại:** $T_\pi V$ là kỳ vọng một bước của $R_{t+1}+\gamma V(S_{t+1})$." Trang khi đó có 3 ký hiệu nội dòng.
- **L05-3-12, hình H17.** Thêm cây với bảng $v_\pi$: đầu nhánh ghi $Y^*$ bằng $\tfrac{29}{17}$, $\tfrac{46}{17}$, $-\tfrac8{17}$. Số 1,35 khi đó có đường tính. Trong dòng thay số, đặt nhãn $P_\pi(\mathrm M\mid\mathrm M)$, $P_\pi(\mathrm N\mid\mathrm M)$ dưới ¾ và ¼.

Câu hỏi ở L05-3-15 khi đó thành một câu vận dụng thật: cùng cây, bảng $V=(0;-20)$, kết quả trái ngược.

### Đ2. L05-3-12: lý do của chuyển trang, của $\gamma^2$, và tính Markov
*Tiêu chí: Mạch dẫn dắt, Cân bằng trực giác–chứng minh, Ý đồ của mạch.*

- **Tiêu đề (không tính âm tiết).** Đổi thành "Đổi lại độ chệch: phương sai của mục tiêu một bước lý tưởng". L05-3-11 có thể đặt tiêu đề "Độ chệch của mục tiêu TD khi bảng còn sai". Hai tiêu đề này nói rõ cái giá và cái được bù.
- **Dòng thứ hai của ý tưởng chứng minh**, thay "Luật phương sai toàn phần tách hai phần." (khoảng +6, trang lên khoảng 38): "Biết bước đầu, phần còn lại của $G_t$ là $\gamma G_{t+1}$; theo tính Markov, phương sai của nó là $\gamma^2\operatorname{Var}(G_{t+1}\mid S_{t+1})$."
  - Câu này cho lý do của $\gamma^2$.
  - Nó đưa tính Markov lên mạch, đúng chỗ ghi chú dùng.
  - Nó sửa luôn câu thiếu bổ ngữ.

### Đ3. L05-3-06: khai triển mỗi $\delta_k$ trên hình H14
*Tiêu chí: Trực quan hóa, Cân bằng trực giác–chứng minh.*

- **Ba hàng dưới bốn chuyển**, cùng màu với chú giải của L05-3-03:

  | Hàng | $k=0$ | $k=1$ | $k=2$ | $k=3$ |
  |---|---|---|---|---|
  | thưởng chiết khấu | $2$ | $\tfrac12$ | $\tfrac12$ | $-\tfrac54$ |
  | + giá trị kế | $-\tfrac52$ | $+\tfrac14$ | $-\tfrac58$ | $0$ |
  | − dự báo | $-1$ | $+\tfrac52$ | $-\tfrac14$ | $+\tfrac58$ |

- **Nét chéo** nối ba cặp triệt tiêu: $-\tfrac52/+\tfrac52$, $+\tfrac14/-\tfrac14$, $-\tfrac58/+\tfrac58$.
- **Cuối hình:** hàng thưởng cộng lại thành $\tfrac74=G_0$, còn sót $-1=-V(\mathrm M)$, nên tổng là $\tfrac34$.
- **Công thức hiển thị thứ hai** (không tốn âm tiết): $G_t-V(S_t)=\delta_t+\gamma\bigl[G_{t+1}-V(S_{t+1})\bigr]$. Đây là dòng chứng minh của ghi chú.
- **Bảng $(1;-5)$.** Ghi trên hình "bảng cố định, chọn tùy ý" (≤ 5 âm tiết, không tính), để sinh viên không đi tìm nguồn của bảng này.

### Đ4. L05-3-07: lý do dùng mọi lần ghé
*Tiêu chí: Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán.*

- **Câu dẫn:** "**Thuật toán.** TD(0) ghi bảng sau mỗi chuyển, kể cả ở trạng thái đã ghé: theo tính Markov, mỗi chuyển rời $s$ cho cùng một loại mẫu một bước."
- **Giữ trần 40 bằng cách dời bớt chữ:**
  - chuyển "dòng tô là dòng đổi" thành chú thích `▷` ở dòng đầu listing;
  - bỏ "bước hằng tùy chọn" khỏi Đầu vào, vì dòng 4 của listing đã nói;
  - chuyển "Đầu ra: bảng V, bảng đếm N" thành chú thích `▷` ở dòng 7.
- **Tùy chọn, rõ hơn chú thích hiện tại.** Viết `CẬP-NHẬT-TD` thành hai dòng: dòng 1 là `Y ← r + γ·V(s′)` (dòng tô), dòng 2 là `CẬP-NHẬT-TRUNG-BÌNH(s, Y)`. Cách này cho thấy đúng như mặt chữ rằng quy tắc của mạch 2 được dùng lại với một mục tiêu khác: mục tiêu là phần riêng, quy tắc là phần chung. Nếu giữ $\delta$ để khớp cột của bảng chạy tay, chú thích nên viết "▷ dòng 2–5 làm việc của CẬP-NHẬT-TRUNG-BÌNH(s, Y)". Lý do: thủ tục của mạch 2 chỉ có hai dòng, nên "dòng 2–5 như" sẽ khiến sinh viên đi tìm bốn dòng.

### Đ5. L05-3-10: đóng vấn đề $\pi_1$ bằng một con số
*Tiêu chí: Ý đồ của mạch, Mạch dẫn dắt.*

- **Hình.** Ở hàng thứ ba (lượt bị cắt), thêm nhãn kết quả: "dưới $\pi_1$: 50 lượt × 200 bước, $\alpha=0{,}05$: sai ≤ 0,3". Đây là kết quả của Nhận xét 05.19 trên cùng ví dụ chung, chỉ một dòng kết quả, nên hợp TB25.
- **Bù âm tiết.** Rút câu thứ ba thành "Ở điểm cắt, mục tiêu vẫn đọc $V(S_L)$, không đặt bằng 0." Đếm lại để giữ ≤ 40.

Với hai thay đổi này, giới hạn mở ở L05-3-01 có câu trả lời bằng số ngay trên trang cài đặt.

### Đ6. L05-3-08, L05-3-09: đọc bảng chạy tay không nhầm
*Tiêu chí: Liên kết ví dụ–toán.*

- **L05-3-09.** Viết "Phần thưởng $-10$ tới Mát qua giá trị Nóng ở $t=1$." Sửa mô tả viền nét đứt cho khớp.
- **Ô "Giá trị mới"** ở hàng $t=3$ của L05-3-08 và hai hàng cuối của L05-3-09 nên viết đủ dạng, ví dụ $\tfrac34+\tfrac12\cdot(-\tfrac{43}4)=-\tfrac{37}8$. Số trong ô bảng không tính âm tiết.
- **Cột $Y_t$.** Tô ½ bằng `\tB` (màu của $\gamma$), để cột này không lẫn với ½ là $\alpha$ ở cột "Giá trị mới". Đây là cùng cách tách nhãn mà L05-3-02 đã làm tốt.

### Đ7. L05-3-13: nối với listing và với độ chệch
*Tiêu chí: Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh.*

- **Nhãn dưới $\alpha_n(s)$:** $\underbrace{\alpha_n(s)}_{n\,=\,N(s)}$. Không tốn âm tiết, và nối với dòng 4 của listing.
- **Tiêu đề:** "Hội tụ: TD(0) dạng bảng, dù mục tiêu chệch". Tiêu đề vẫn mở bằng "Hội tụ:", nên giữ trần 50.

### Đ8. Tinh chỉnh câu chữ

- **L05-3-02.** Viết "…thay $G_{t+1}$ chưa biết bằng dự báo của nó, $V(S_{t+1})$:" (+4, khoảng 33). Thêm hai tiêu đề khung hình ≤ 5 âm tiết: "mọi nhánh, cần $p$" và "một chuyển đã thấy".
- **L05-3-05.** Viết "Mục tiêu $Y_3=-10$ không bootstrap, vì Quá nhiệt là trạng thái kết thúc, giá trị cố định bằng 0." (+3, khoảng 38).
- **L05-3-14.** Ô "cả phần còn lại" thành "cả phần lượt còn lại" (5 chữ, trang lên 80/80).
- **L05-3-03.** Nếu sau này còn chỗ, viết dòng "Trực quan." cụ thể hơn: "sai số dương kéo dự báo lên, sai số âm kéo xuống".

---

## 5. Câu hỏi cho tác giả

1. **L05-3-12 và luật ≤ 1 phần tử mới mỗi trang.** Trang vừa đưa "mục tiêu một bước lý tưởng" $Y^*_t$, vừa phát biểu định lý về nó. Tách thành hai trang thì cần thêm một trang, trong khi deck đã ở trần 72. Xin tác giả xác nhận $Y^*_t$ được tính là một phần của định lý. Câu này đã hỏi ở vòng trước, chưa có trả lời. Điểm này không tính vào điểm.
2. **Số hiệu "Mệnh đề 05.17" trên mặt trang.** Storyboard chung cho phép số hiệu khối của ghi chú, nhưng yêu cầu chung của tác giả cấm "huy hiệu số". Xin xác nhận số hiệu khối không thuộc diện bị cấm. Câu này cũng chưa có trả lời từ vòng trước.

---

## 6. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8: lý do cần TD(0) đọc được trọn từ L05-3-01, nhưng vấn đề $\pi_1$ không được đóng bằng kết quả nào (L05-3-10), và chuyển L05-3-11 → L05-3-12 thiếu lý do. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8: listing nay cho thấy chỉ mục tiêu đổi, và các bước khớp chạy tay; còn thiếu lý do dùng mọi lần ghé (L05-3-07) và mối nối $n=N(s)$ (L05-3-13). |
| Mạch dẫn dắt | 8 | Mốc 8: đúng mười bước NT-RL-14, nhưng còn chỗ chuyển L05-3-11 → L05-3-12 thiếu lý do, bước kết quả không trả lời giới hạn $\pi_1$, và TD-Gammon đứng trước tính chất ở L05-3-05. |
| Trực quan hóa | 8,5 | Mốc 8: các hình L05-3-01, 02, 10, 15 mang ý chính, nhưng H14 (L05-3-06) chưa cho thấy cặp triệt tiêu và H16 (L05-3-11) gom xác suất khác với công thức. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8: L05-3-03 nay nối trọn với ví dụ, nhưng trọng số ¾, ¼, số $\tfrac{84}{17}$ (L05-3-11) và hệ số $\gamma^2$, số 1,35 (L05-3-12) chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: Định lý 05.21 và 05.23 có ý tưởng chứng minh, nhưng mệnh đề độ chệch ở L05-3-11 chỉ có phát biểu và hình, và Mệnh đề 05.17 chưa có dòng chứng minh. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8: mục tiêu, giá trị 0 ở trạng thái kết thúc, giới hạn $L$ và lựa chọn bước học đều gắn với tính chất đã nêu; còn việc dùng mọi lần ghé chưa gắn với tính Markov. |
