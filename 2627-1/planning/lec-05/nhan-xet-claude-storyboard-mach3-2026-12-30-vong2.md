# Nhận xét của Claude CLI (thay Codex): storyboard mạch 3 "Sai phân thời gian TD", Bài 05 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-05/storyboard.md` tại `db89d39` cộng thay đổi chưa commit; 18 trang (L05-3-00, L05-3-01, L05-3-02, L05-3-03, L05-3-04, L05-3-05, L05-3-06, L05-3-07, L05-3-08, L05-3-09, L05-3-10, L05-3-11, L05-3-14, L05-3-15, L05-3-16, L05-3-12, L05-3-13, L05-1-02).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach3-2026-12-30-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,43).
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
# Nhận xét storyboard mạch 3 "Sai phân thời gian TD(0)", Bài 05 (bản sau chỉnh sửa)

Tôi đã tính lại bằng phân số các số liệu của mạch. Không có số nào sai. Các số đã kiểm gồm: bảy hàng chạy tay ở L05-3-08 và L05-3-09; các sai số so với $v_\pi$ (0,69; 2,37; 0,79; 0,31); $v_{\pi_1}=(\tfrac72;\tfrac52)$; bốn đóng góp $-\tfrac32,\tfrac{13}4,-\tfrac38,-\tfrac58$ và tổng $\tfrac34$ ở L05-3-06; độ chệch $\tfrac3{34}$ ở L05-3-11; hiệu 2,534 ở L05-3-12; $\mathbb E[Y]=-1$ và $\operatorname{Var}=16{,}5$ ở L05-3-15; sai số Monte Carlo 13 và năm sai số TD $10,-5,5,3,0$ (tổng 13) của bài lái xe ở L05-3-16.

---

## 1. Kể lại như sinh viên

*Mục này chỉ dựa vào "Mặt trang" và mô tả hình dự kiến của `storyboard-mach.md`.*

### 1.1. Ý đồ của mạch

Monte Carlo phải chờ hết lượt mới có lợi tức để sửa bảng. Ở lượt 1, bảng chỉ đổi sau bước thứ tư. Với chính sách $\pi_1$ (nhanh ở Mát, chậm ở Nóng), xe không bao giờ vào Quá nhiệt, nên Monte Carlo không cập nhật lần nào, dù giá trị thật $(\tfrac72;\tfrac52)$ vẫn có (L05-3-01). Mạch này đưa ra TD(0): sau mỗi chuyển, lấy phần thưởng vừa nhận cộng giá trị ước lượng (đã chiết khấu) của trạng thái kế làm mục tiêu, rồi sửa ngay. Mạch chạy tay cách này trên hai lượt, nêu ba lưu ý khi cài đặt, rồi đánh giá cái giá phải trả: mục tiêu có thể chệch khi bảng sai, mục tiêu lý tưởng có phương sai không lớn hơn lợi tức, và với điều kiện Robbins–Monro thì bảng hội tụ về $v_\pi$. Cuối mạch là bảng so sánh với Monte Carlo.

Em kể được phần này từ L05-3-01, L05-3-02 và L05-3-14. Có một chỗ hở: **vì sao sau trang độ chệch lại phải xét phương sai** thì không rút ra được từ trang chiếu (L05-3-11 → L05-3-12). Không trang nào nói phương sai là thứ TD được bù lại khi chấp nhận độ chệch.

### 1.2. Các phương pháp

**Đánh giá tại chỗ của Bài 04 (khung trái hình L05-3-02).** Ý tưởng là lấy kỳ vọng theo $p$ trên mọi nhánh từ Mát. Phương pháp này cần biết xác suất của mọi nhánh. Em chỉ cần nhận ra nó để so sánh, không cần chạy lại.

**Monte Carlo lần ghé đầu (nhắc lại ở L05-3-01, L05-3-04, L05-3-14).** Mục tiêu là lợi tức $G_t$. Nó không đọc bảng, không chệch, nhưng phải giữ cả lượt và cập nhật khi lượt kết thúc. Cách tính lợi tức thuộc mạch 2, nên mạch 3 không cần kể lại.

**TD(0) (L05-3-02 đến L05-3-10).**
- *Ý tưởng.* Lợi tức bằng phần thưởng đầu cộng phần đuôi đã chiết khấu. Phần đuôi chưa biết thì thay bằng giá trị ước lượng của nơi vừa tới, nên sửa được ngay sau một chuyển.
- *Từng bước.* Đặt mọi giá trị và bộ đếm bằng 0. Mỗi lượt bắt đầu từ trạng thái đầu. Chọn hành động theo chính sách, nhận phần thưởng và trạng thái kế. Đọc ô của trạng thái kế; nếu đó là trạng thái kết thúc thì dùng 0. Cộng phần thưởng với một nửa giá trị đó để được mục tiêu. Trừ dự báo cũ ở nơi vừa rời để được sai số. Tăng bộ đếm, rồi dời dự báo một phần $\alpha$ của sai số. Dừng lượt khi gặp trạng thái kết thúc hoặc đủ $L$ bước. Bảng giữ nguyên khi sang lượt sau.
- *Vì sao giải được vấn đề.* Mỗi cập nhật chỉ cần một chuyển, nên lượt không kết thúc hay bị cắt vẫn học được. Ở điểm cắt, mục tiêu đọc $V(S_L)$ (L05-3-10). Thông tin lan ngược qua bảng: ở $t=2$ của lượt 1, mục tiêu đọc giá trị Nóng $\tfrac34$ vừa ghi. Phần thưởng $-10$ tới được Mát ở lượt 2 qua ô Nóng.
- *Vì sao bảng vẫn về đúng dù mục tiêu chệch.* Trung bình, mỗi cập nhật đi về phía $T_\pi V$, và $T_\pi$ kéo mọi bảng lại gần $v_\pi$. Điều kiện thứ nhất cho bảng đi đủ xa; điều kiện thứ hai làm nhiễu tắt dần (L05-3-13).
- *Khác Monte Carlo.* Mục tiêu đọc bảng (bootstrap), cập nhật sau mỗi chuyển, không giữ lượt, và cập nhật cả ở trạng thái đã ghé trong lượt.
- *Những chỗ em chưa tự giải thích được:*
  - Vì sao TD(0) được dùng mọi lần ghé, trong khi Monte Carlo chỉ dùng lần ghé đầu, **không rút ra được từ trang chiếu** (L05-3-07). Câu dẫn chỉ nói nó làm vậy.
  - Phần nào của `CẬP-NHẬT-TD` giống thủ tục cập nhật của Monte Carlo **không rút ra được từ trang chiếu** (L05-3-07). Cả thủ tục bị tô là "dòng đổi", nên em tưởng quy tắc cập nhật cũng đổi, trong khi chỉ mục tiêu đổi.
  - Ở L05-3-13, em phải nhớ mạch 2 mới biết $n$ trong $\alpha_n(s)$ là lần cập nhật thứ $n$ của $s$, tức $N(s)$ ở dòng 4 của listing. Trang chưa nối hai ký hiệu này.

**Mục tiêu bootstrap (L05-3-04, L05-3-05).** Đây là mục tiêu đọc một ô đang học của bảng. Chuyển Nóng sang Mát đọc $V(\mathrm M)=1$ nên bootstrap. Chuyển vào Quá nhiệt đọc ô cố định bằng 0 nên không bootstrap, và mục tiêu bằng đúng $G_3$. Khi $\gamma=0$, mục tiêu TD và mục tiêu Monte Carlo trùng nhau. Em kể được trọn khái niệm này.

### 1.3. Các công thức chính

- **$G_t=R_{t+1}+\gamma G_{t+1}$ (L05-3-02).** Phần thưởng vừa nhận là phần đã biết; phần đuôi chiết khấu là phần chưa biết. Hình kể đủ đường tính: $2+\tfrac12\cdot0=2$, rồi $\alpha=\tfrac12$ kéo dự báo từ 0 tới 1. Hai số $\tfrac12$ mang hai nhãn khác nhau, $\gamma$ và $\alpha$, nên em không lẫn.
- **Cập nhật TD và $\delta_t$ (L05-3-03).** (1) là thưởng vừa nhận, (2) là giá trị kế đã chiết khấu, (3) là dự báo cũ. $\delta_t$ dương thì dự báo tăng, âm thì giảm, và $\alpha$ là phần của sai số được dùng. Em đọc được dòng thay số $\delta_1=\tfrac32$, nhưng **không rút ra được từ trang chiếu** đây là chuyển nào và vì sao $V(S_{t+1})=1$, trừ khi chú thích "lượt 1, $t=1$, $V=(1;0)$" có lên mặt trang (L05-3-03).
- **Mệnh đề 05.17 (L05-3-06).** Vế trái là sai số Monte Carlo, vế phải cộng các sai số TD có chiết khấu. Hai chuyển liên tiếp đọc cùng bảng nên các dự báo ở giữa triệt tiêu. Hình cho tổng $\tfrac34$, còn $\delta_0=-\tfrac32$ trái dấu. Có một chỗ hở: hình ghi bốn đóng góp $-\tfrac32,\tfrac{13}4,\dots$, nhưng **không rút ra được từ trang chiếu** cặp $-\tfrac52$, $+\tfrac52$ nằm ở đâu trong hai số đó, vì mô tả hình không khai triển mỗi $\delta_k$ thành ba phần (L05-3-06).
- **Mệnh đề 05.20 (L05-3-11).** Dòng một cho biết trung bình sai số TD bằng $T_\pi V$ trừ dự báo, tức hướng của cập nhật trung bình. Dòng hai cho biết độ chệch bằng $\gamma$ nhân tổng có trọng số các sai số của bảng ở trạng thái kế. Trên hình, hai mục tiêu mẫu 1 và 2 có trung bình $\tfrac32$, cao hơn $\tfrac{24}{17}$ một lượng $\tfrac3{34}$. Nhưng các trọng số $\tfrac34$, $\tfrac14$ và số $\tfrac{84}{17}$ của dòng thay số **không rút ra được từ trang chiếu** (L05-3-11). Hình ghi xác suất $\tfrac12$, $\tfrac12$ cho hai *phần thưởng*, còn công thức dùng $\tfrac34$, $\tfrac14$ cho hai *trạng thái kế*. Trang cũng không nhắc lại $T_\pi$ và $P_\pi$.
- **Định lý 05.21 (L05-3-12).** Mục tiêu lý tưởng bỏ phần phương sai của tương lai. Trên thanh Mát, 3,88 tách thành 1,35 và 2,53. Lý do của **$\gamma^2$** và nguồn của trọng số $\tfrac34$, $\tfrac14$ trong dòng thay số **không rút ra được từ trang chiếu** (L05-3-12). Dấu "≤" cũng không có trong công thức; em phải tự suy ra từ việc số hạng bị trừ không âm.
- **Robbins–Monro (L05-3-13, L05-3-14).** (1) làm bảng đi đủ xa, (2) làm nhiễu tắt dần. Bước $\tfrac1n$ thỏa cả hai; bước hằng vi phạm điều kiện thứ hai. Em kể được trọn công thức này, chỉ còn chỗ hở về $n$ đã nêu ở mục 1.2.
- **Câu hỏi L05-3-15.** Cây ba nhánh có đủ dữ kiện: mục tiêu là 1, 2, −8 với xác suất ½, ¼, ¼. Em tự tính được.

---

## 2. Đề xuất lần trước đã được thực hiện đến đâu

| Đề xuất (mục của nhận xét trước) | Trang | Trạng thái | Đánh giá |
|---|---|---|---|
| 4.1: hình có đủ đường tính từ thưởng 2 tới giá trị 1, có trục số, tách $\gamma$ và $\alpha$ | L05-3-02 | Đã làm đủ | Tốt. Đây là chỗ được cải thiện nhiều nhất. Còn thiếu câu "dự báo của nó" (mục 4, P6). |
| 4.1: chú giải (2), dòng "Trực quan." nói hướng cập nhật | L05-3-03 | Đã làm | Đạt. "Dịch theo dấu" vẫn hơi gọn. |
| 4.2: khóa mạch ngắn hơn, khóa đầu là kết quả thực hành | L05-3-00 | Làm một phần, có lý do (yêu cầu của tác giả) | Chấp nhận được. Khóa 5 còn thiếu "về $v_\pi$". |
| 4.2: "không cập nhật lần nào"; hàng TD có vạch cắt $L$ | L05-3-01 | Đã làm | Tốt. |
| 4.2: dùng lại vạch cắt ở trang cài đặt | L05-3-10 | Đã làm | Tốt. |
| 4.3: hình triệt tiêu, tiêu đề "tổng chiết khấu", điều kiện $V(S_T)=0$ | L05-3-06 | Đã làm | Hình chưa khai triển $\delta_k$ nên cơ chế triệt tiêu chưa đọc được (P4). |
| 4.3: câu dẫn listing giải thích việc bỏ kiểm lần ghé đầu | L05-3-07 | Làm một nửa | Câu nói TD(0) làm gì, chưa nói vì sao (P1). |
| 4.4: ba khoảng cách, ô phóng đại, dòng thay số, chữ "có thể" | L05-3-11 | Đã làm | Trọng số $\tfrac34$, $\tfrac14$ vẫn chưa có nghĩa trên trang (P2). |
| 4.5: thanh phân đoạn, dòng thay số, câu nối nêu đối tượng, câu giới hạn | L05-3-12 | Đã làm | Tốt. Còn $\gamma^2$, "≤" và câu "đổi lại" (P3). |
| 4.6: câu nối "trung bình đi về $T_\pi V$"; $\tfrac1n$ và bước hằng dời sang L05-3-14 | L05-3-13, L05-3-14 | Đã làm | Tốt. Câu cặp ví dụ/phi ví dụ của điều kiện dưới bảng rất đạt. |
| 5.1: trường hợp $\gamma=0$; câu TD-Gammon; phi ví dụ của sai số TD | L05-3-04 đến L05-3-06 | Đã làm | Tốt. Câu phi ví dụ ở L05-3-05 còn cụt. |
| 5.2: bước hằng tùy chọn; viền ô đọc, nền ô ghi; nét cong ở tự chuyển; đường đi của −10 | L05-3-07 đến L05-3-09 | Đã làm | Tốt. "Hàng 2" ở L05-3-09 đọc nhầm được (P7). |
| 5.3: ba hàng hình ở trang cài đặt; hàng chi phí; sửa ô bảng | L05-3-10, L05-3-14 | Đã làm (ô mục tiêu TD giữ "bootstrap") | Đạt. |
| 5.4: cây ba nhánh, ba phương án tách biệt, lời giải hai dòng | L05-3-15 | Đã làm đủ | Tốt. Lời giải nên ghi 3,88 (P8). |
| 5.5: tên cột, câu nối, câu "giữ nguyên bảng" | L05-3-16 | Đã làm đủ | Tốt. |
| 6: giảm ký hiệu nội dòng | L05-3-04, L05-3-09, L05-3-11, L05-3-15 | Đã làm | Mọi trang tôi đếm đều ≤ 4. |

Tóm lại, gần như mọi đề xuất đã được làm, phần lớn làm tốt. Ba chỗ mới làm một nửa là lý do của việc dùng mọi lần ghé (L05-3-07), cơ chế triệt tiêu trên hình (L05-3-06) và nguồn của trọng số trong dòng thay số (L05-3-11, L05-3-12).

---

## 3. Kiểm trình tự NT-RL-14 (mười bước, một bài toán)

Các mạch khác chỉ kiểm được theo bảng 1.5 và bản đồ mạch của `storyboard-chung.md`, vì tệp chung không có mục từng trang của mạch 1, 2, 4.

| Bước | Vị trí | Kết quả |
|---|---|---|
| 1. Bài toán (giới hạn của Bài 04: đọc $p$) | L05-1-05 | Đúng vị trí. Không kiểm được câu về $p$ có lên mặt trang hay không. |
| 2. Ví dụ (xe đua, $\pi_{\mathrm{deu}}$, $\gamma=\tfrac12$) | L05-1-06 đến L05-1-08 | Đúng. |
| 3. Ứng dụng có nguồn | L05-1-09 | Đúng vị trí. Theo mục 1.10, năm và nguồn chỉ ở ghi chú diễn giả. Nên có tên tác giả và năm trên mặt trang, vì sinh viên và người chấm không đọc ghi chú diễn giả. |
| 4. Tính chất | L05-2-01 đến L05-2-05 | Đúng. |
| 5. Ý tưởng + cập nhật tính tay | L05-2-06 (Monte Carlo), L05-3-02 (TD) | Đúng. TD có cập nhật tính tay trọn vẹn ngay trên hình. |
| 6. Listing → chạy tay hiện dần | L05-2-10 → L05-2-11; L05-3-07 → L05-3-08, L05-3-09 | Đúng. Không có trang chen giữa. |
| 7. Cài đặt, không mã | L05-2-13; L05-3-10 | Đúng. |
| 8. Đánh giá | L05-2-14 đến L05-2-18; L05-3-11 đến L05-3-14 | Đúng. Mạch 3 có đủ độ chệch, phương sai, hội tụ, chi phí. |
| 9. Cải tiến mở bằng giới hạn có số | L05-3-01 (0 cập nhật; bảng đổi sau bước 4), L05-4-01 (lệch 1,36) | Đúng. |
| 10. Câu hỏi, bài tập; bài tổng hợp có lời giải ở cuối mạch nội dung cuối | L05-3-15, L05-3-16; L05-4-13 đến L05-4-15 | Đúng. |

Ranh giới với Bài 02–04: mạch không định nghĩa lại $T_\pi$ hay tính co, cũng không khẳng định TD tốt hơn Monte Carlo. Bảng nhỏ ở L05-3-09 cho kết quả trái chiều ở hai trạng thái. Giả thiết "lượt kết thúc" và điều kiện bước học được nêu đúng. Riêng **tính Markov không xuất hiện trên mặt trang nào của mạch 3**. Ghi chú đặt nó trong Nhận xét 05.24 và trong hàng "Tính Markov" của bảng so sánh §3.4 (xem P2).

### Điểm trừ của "Mạch dẫn dắt"

- **L05-3-11 → L05-3-12.** Thiếu lý do chuyển từ độ chệch sang phương sai: không câu nào nói phương sai là phần TD được bù lại khi chấp nhận độ chệch. Cách sửa ở P3.
- **L05-3-05 so với khung khái niệm.** Liên hệ thực tế (TD-Gammon) đứng trước tính chất (L05-3-06), ngược thứ tự "tính chất → liên hệ thực tế" mà tác giả yêu cầu. Cách sửa: dời câu TD-Gammon sang L05-3-06 nếu còn chỗ, hoặc giữ chỗ hiện tại và ghi rõ đây là liên hệ của định nghĩa. Lỗi nhỏ.
- Không có lỗi đảo thứ tự lớn. Chuyển L05-3-06 → L05-3-07 đã có câu dẫn. Chuyển L05-3-12 → L05-3-13 đã có câu báo trở lại bảng đang học.

---

## 4. Điểm trừ và đề xuất, xếp theo ưu tiên

Mỗi đề xuất giữ số trang, giữ trần âm tiết, hoặc nêu phần đổi lại. Chữ và công thức trong `\underbrace` của công thức hiển thị, cũng như chú thích trong `<pre>`, không tính âm tiết.

### P1. L05-3-07: chỉ tô đúng dòng đổi, và nói vì sao dùng mọi lần ghé
*Tiêu chí: Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán.*

- **Vấn đề 1.** Dòng 2–5 của `CẬP-NHẬT-TD` làm đúng việc của `CẬP-NHẬT-TRUNG-BÌNH` ở mạch 2: tăng $N(s)$, rồi $V\leftarrow V+\alpha[Y-V]$ với $\alpha=1/N(s)$ nếu không cho bước hằng. Tô cả thủ tục là "dòng đổi" che mất quan hệ tổng quát–riêng mà tác giả muốn nêu rõ. Cùng một quy tắc cập nhật chỉ đổi mục tiêu $Y$.
- **Sửa 1.** Chỉ tô dòng 3–6 của `TD(0)` và dòng 1 của `CẬP-NHẬT-TD`. Thêm chú thích trong listing: "▷ dòng 2–5 như CẬP-NHẬT-TRUNG-BÌNH". Chuyển nhãn "dòng tô là dòng đổi" vào một dòng chú thích `▷` trong `<pre>`; việc này bớt khoảng 5 âm tiết.
- **Vấn đề 2.** "Kể cả ở trạng thái đã ghé" nêu việc làm, chưa nêu lý do.
- **Sửa 2.** Bỏ "bước hằng tùy chọn" khỏi dòng "Đầu vào:" (dòng 4 của listing đã có). Thêm vào câu dẫn: "…kể cả ở trạng thái đã ghé: theo tính Markov, mọi chuyển từ cùng một trạng thái là mẫu của cùng một bước." Đếm lại; nếu vượt 40 thì rút còn "mọi chuyển từ $s$ cùng phân phối (tính Markov)". Câu này còn đưa giả thiết Markov lên mạch.

### P2. L05-3-11: cho trọng số của dòng thay số có nghĩa, nhắc lại $T_\pi$, nêu tính Markov
*Tiêu chí: Liên kết ví dụ–toán, Trực quan hóa, Cân bằng trực giác–chứng minh.*

- **Hình.** Đặt bên trái trục số cây ba nhánh từ Mát, cùng khuôn với hình H18 của L05-3-15: "chậm, ở lại Mát, ½", "nhanh, ở lại Mát, ¼", "nhanh, sang Nóng, ¼". Ở đầu nhánh ghi mục tiêu với $V=(0;0)$: 1, 2, 2. Hai nhánh cuối nhóm lại thành điểm 2 với xác suất ½ trên trục. Hai nhánh "ở lại Mát" mang ngoặc "$\tfrac34$", nhánh "sang Nóng" mang "$\tfrac14$". Sinh viên thấy cùng một cây cho cả ½/½ (theo phần thưởng) và ¾/¼ (theo trạng thái kế).
- **Dòng thay số, không tốn âm tiết.** $\tfrac12\Bigl[\underbrace{\tfrac34}_{P_\pi(\mathrm M\mid\mathrm M)}\underbrace{\bigl(0-\tfrac{24}{17}\bigr)}_{V(\mathrm M)-v_\pi(\mathrm M)}+\underbrace{\tfrac14}_{P_\pi(\mathrm N\mid\mathrm M)}\underbrace{\bigl(0+\tfrac{84}{17}\bigr)}_{V(\mathrm N)-v_\pi(\mathrm N)}\Bigr]=\tfrac3{34}$.
- **Ý tưởng chứng minh, thay câu nối (cùng khoảng 17 âm tiết).** "**Nhắc lại:** $v_\pi=T_\pi v_\pi$; trừ hai vế, phần thưởng triệt tiêu, còn sai số của bảng ở trạng thái kế."
- **Tính Markov.** Sửa dòng mệnh đề thành "**Mệnh đề.** Với trạng thái Markov và bảng $V$ cố định:" (+5, trang lên khoảng 29–34).

### P3. L05-3-12: lý do của $\gamma^2$, dấu "≤", câu "đổi lại"
*Tiêu chí: Mạch dẫn dắt, Cân bằng trực giác–chứng minh, Liên kết ví dụ–toán.*

- **Công thức.** Thêm "$\le\operatorname{Var}_\pi(G_t\mid s)$" vào cuối công thức hiển thị (đúng Định lý 05.21). Thêm underbrace dưới số hạng bị trừ: $\underbrace{\gamma^2\,\mathbb E_\pi[\operatorname{Var}_\pi(G_{t+1}\mid S_{t+1})\mid s]}_{\operatorname{Var}(\gamma G_{t+1})\ \text{trung bình}}$. Phần chú trong underbrace phải viết bằng ký hiệu, không dùng chữ Việt trong `\text{}` (NT26).
- **Dòng thay số.** Thêm underbrace $P_\pi(\mathrm M\mid\mathrm M)$, $P_\pi(\mathrm N\mid\mathrm M)$ dưới $\tfrac34$, $\tfrac14$.
- **Câu nối.** "Đổi lại độ chệch, mục tiêu một bước thay phần tương lai bằng kỳ vọng khi biết giá trị thật." Khoảng 20 âm tiết thay 15, trang lên khoảng 40.
- **Hình (tùy chọn).** Ghi cạnh thanh Mát ba giá trị $Y^*$ của cây ba nhánh: $\tfrac{29}{17}$, $\tfrac{46}{17}$, $-\tfrac8{17}$ (Ví dụ 05.12). Số 1,35 khi đó có đường tính.

Sau P2 và P3, cây ba nhánh xuất hiện ở L05-3-11 ($V=0$), L05-3-12 ($v_\pi$) và L05-3-15 ($V=(0;-20)$). Sinh viên nhận ra câu hỏi là cùng cây với bảng khác, tức một câu vận dụng thật.

### P4. L05-3-06: khai triển mỗi $\delta_k$ trên hình, thêm dòng chứng minh
*Tiêu chí: Trực quan hóa, Cân bằng trực giác–chứng minh.*

- **Hình H14.** Dưới bốn chuyển, vẽ ba hàng cùng màu với chú giải của L05-3-03:
  - hàng "thưởng chiết khấu": $2$, $\tfrac12$, $\tfrac12$, $-\tfrac54$;
  - hàng "+ giá trị kế": $-\tfrac52$, $+\tfrac14$, $-\tfrac58$, $0$;
  - hàng "− dự báo": $-1$, $+\tfrac52$, $-\tfrac14$, $+\tfrac58$.

  Nét chéo nối ba cặp triệt tiêu ($-\tfrac52/+\tfrac52$, $+\tfrac14/-\tfrac14$, $-\tfrac58/+\tfrac58$). Cuối hình: hàng thưởng cộng lại thành $\tfrac74=G_0$, còn sót $-1=-V(S_0)$, nên tổng là $\tfrac34$. Khi đó phép chứng minh hiện ngay trên ví dụ.
- **Công thức hiển thị thứ hai (không tốn âm tiết).** $G_t-V(S_t)=\delta_t+\gamma\bigl[G_{t+1}-V(S_{t+1})\bigr]$.
- **Câu phi ví dụ.** "Sai số TD $\delta_0=-\tfrac32$ trái dấu với tổng $\tfrac34$." Câu này cụ thể hơn "chỉ nhìn một bước"; +1 âm tiết, trang ở 40.

### P5. L05-3-03: ngữ cảnh của dòng thay số
*Tiêu chí: Liên kết ví dụ–toán.*

Nếu "(lượt 1, $t=1$, $V=(1;0)$)" chỉ là chú thích cho người dựng, ghi ngữ cảnh bằng underbrace trong công thức: $\delta_1=\underbrace{1}_{R_2}+\tfrac12\cdot\underbrace{1}_{V(\mathrm M)}-\underbrace{0}_{V(\mathrm N)}$. Trang đang ở trần 40 nên không thêm chữ.

### P6. L05-3-02: nói vì sao được thay, đặt tiêu đề hai khung
*Tiêu chí: Ý đồ của mạch, Hiểu trực quan thuật toán.*

- **Câu nối.** "…thay $G_{t+1}$ chưa biết bằng dự báo của nó, $V(S_{t+1})$:" (+4, trang khoảng 27).
- **Hình.** Hai tiêu đề khung ≤ 5 âm tiết: "mọi nhánh, cần $p$" và "một chuyển đã thấy". Hai tiêu đề này thay câu "tương tự … nhưng …" của vòng rút gọn mà không tốn âm tiết.

### P7. L05-3-09: "hàng 2" đọc nhầm được
*Tiêu chí: Liên kết ví dụ–toán.*

- Sinh viên dễ đọc "hàng 2" là hàng $t=2$ (Nóng sang Quá nhiệt). Viết "ở $t=1$" và sửa câu viền nét đứt cho khớp.
- Ở cột "Giá trị mới", hàng $t=3$ của L05-3-08 và hai hàng cuối của L05-3-09 đã gộp $\alpha\delta$ (ví dụ $\tfrac34-\tfrac{43}8$). Nên giữ cùng dạng "$\tfrac34+\tfrac12\cdot(-\tfrac{43}4)$" như các hàng khác, để mọi hàng đều có đường tính.
- *Tùy chọn.* Thêm hàng "Monte Carlo, $\alpha=\tfrac12$": 1,22 ở Mát, 0,18 ở Nóng, từ $(\tfrac3{16};-\tfrac{41}8)$ của Ví dụ 05.5. Hai phương pháp khi đó được so cùng bước học, và bảng vẫn cho kết quả trái chiều. Bỏ "hàng đầu là tự chuyển" khỏi câu nối (viền và nét cong đã đánh dấu hàng này) để giữ trần.

### P8. Các tinh chỉnh câu chữ

- **L05-3-15.** "**Lời giải:** C. Bảng sai có thể cho phương sai 16,5, lớn hơn 3,88 của lợi tức." Số 3,88 ở trang trước, nên câu này không hỏi lại số đã in.
- **L05-3-05.** "Mục tiêu $Y_3=-10$ không bootstrap, vì Quá nhiệt là trạng thái kết thúc, giá trị cố định bằng 0." Sửa câu cụt; +3, trang khoảng 38.
- **L05-3-13.** Thêm underbrace $\alpha_n(s)$ với nhãn $n=N(s)$ trong công thức hiển thị, để nối với dòng 4 của listing (không tốn âm tiết).
- **L05-3-10.** Ở hàng hình thứ ba, thêm nhãn ngắn "không đặt bằng 0" (≤ 5 âm tiết) để đối chiếu với hàng thứ nhất.
- **L05-3-00.** Khóa 5 viết "…để TD(0) dạng bảng hội tụ về $v_\pi$". "Robbins–Monro" và "mục tiêu lý tưởng" xuất hiện ở khóa trước khi được giải thích. Có thể viết "bước học giảm đủ chậm (Robbins–Monro)".
- **Đánh số.** L05-3-06 ghi "Mệnh đề 05.17", còn L05-3-11 đến L05-3-13 ghi "Mệnh đề.", "Định lý." không số. Nên thống nhất một cách.

---

## 5. Câu hỏi cho tác giả

1. **L05-3-12, ≤ 1 phần tử mới mỗi trang.** Trang vừa định nghĩa "mục tiêu một bước lý tưởng" vừa phát biểu Định lý 05.21. Tách thành hai trang cần thêm một trang trong khi deck đã ở trần 72, và tôi không thấy trang nào trong mạch gộp được mà vẫn dưới trần 40. Xin tác giả xác nhận $Y^*_t$ được tính là một phần của định lý. Điểm này không tính vào điểm.
2. **Số hiệu khối và "huy hiệu số".** Theo storyboard chung, số hiệu khối của ghi chú (Mệnh đề 05.17) được phép lên mặt trang. Xin xác nhận đó không phải "huy hiệu số" theo yêu cầu chung, và các kết quả khác của mạch có cần đánh số đồng bộ hay không.

---

## 6. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8: lý do cần TD đọc được trọn từ L05-3-01 và L05-3-14, nhưng chưa trang nào nói phương sai là phần bù cho độ chệch (L05-3-11 → L05-3-12). |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8: các bước và đường đi của thông tin khớp listing và chạy tay, còn thiếu lý do dùng mọi lần ghé, và listing tô cả `CẬP-NHẬT-TD` che việc chỉ mục tiêu đổi (L05-3-07). |
| Mạch dẫn dắt | 8,5 | Mốc 8: đúng trình tự NT-RL-14 cả mười bước, còn chỗ chuyển L05-3-11 → L05-3-12 thiếu lý do và liên hệ thực tế đứng trước tính chất ở L05-3-05. |
| Trực quan hóa | 8,5 | Mốc 8: mọi cấu trúc chính đã được vẽ, nhưng hình L05-3-06 chưa khai triển $\delta_k$ nên phải đoán cặp triệt tiêu, và hình L05-3-11 không cho trọng số ¾, ¼ mà công thức dùng. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8: mỗi công thức có dòng thay số, còn trọng số $P_\pi(\cdot\mid\mathrm M)$ ở L05-3-11, L05-3-12 và hệ số $\gamma^2$ chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: Mệnh đề 05.17, Định lý 05.21, 05.23 đều có trực giác kèm ý tưởng chứng minh, riêng Mệnh đề 05.20 ở L05-3-11 chỉ có phát biểu và hình, chưa có dòng chứng minh. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8: mục tiêu, giá trị 0 ở trạng thái kết thúc, giới hạn $L$ và lựa chọn bước học đều gắn với một tính chất đã nêu; còn đúng một bước, việc bỏ kiểm lần ghé đầu, chưa gắn với tính chất nào (tính Markov). |
