# Nhận xét của Claude CLI (thay Codex): storyboard mạch 4 "Cập nhật theo lô", Bài 05 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-05/storyboard.md` tại `db89d39` cộng thay đổi chưa commit; 18 trang (L05-4-00, L05-4-01, L05-4-02, L05-4-03, L05-4-04, L05-4-05, L05-4-06, L05-4-07, L05-4-11, L05-4-12, L05-4-13, L05-4-15, L05-1-08, L05-4-08, L05-4-09, L05-4-10, L05-1-07, L05-4-14).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach4-2026-12-30-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,64).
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
# Nhận xét storyboard mạch 4 "Cập nhật theo lô", Bài 05 (bản sau chỉnh sửa vòng 2)

## 1. Kể lại như sinh viên

*Tôi chỉ đọc mục "Mặt trang" và mô tả hình của 16 trang. Phần "Số đếm", "Quyết định" và ghi chú bài giảng không dùng để lấp chỗ trống.*

### 1.1. Ý đồ của mạch

Em chỉ có hai lượt xe đua. TD(0) sửa bảng sau mỗi chuyển, nên khi đảo thứ tự hai lượt thì giá trị Nóng lệch 1,36, dù dữ liệu không đổi (L05-4-01). Mạch này dạy em giữ bảng cố định trong cả một lượt quét để kết quả không còn phụ thuộc thứ tự. Sau đó mạch cho em thấy hai loại mục tiêu dẫn tới hai điểm dừng khác nhau: Monte Carlo dừng ở trung bình mẫu, TD dừng ở nghiệm của mô hình đếm. Mạch so hai điểm dừng đó với $v_\pi$ và chỉ ra bước học phải nhỏ cỡ nào.

Có hai chỗ em không kể lại được:
- Vì sao phải quét lại cùng hai lượt **nhiều lần**. L05-4-01 chỉ nói "chỉ có hai lượt để học" rồi chuyển sang vấn đề thứ tự. Ý "muốn dùng lại mỗi lượt nhiều lần" **không rút ra được từ trang chiếu** L05-4-01, L05-4-02.
- L05-4-08 cho thấy TD theo lô ra đúng nghiệm của mô hình đếm. Vậy sao không dựng mô hình rồi giải hệ luôn? Lợi ích của việc quét (không lưu mô hình, mỗi lượt quét tỉ lệ với số mẫu) **không rút ra được từ trang chiếu** L05-4-04, L05-4-08.

### 1.2. Các phương pháp

**Cập nhật theo lô (L05-4-02–L05-4-04).**
- **Ý tưởng:** trong một lượt quét, mọi mẫu so mục tiêu của mình với cùng một bảng. Các sai lệch được cộng dồn, rồi bảng được ghi một lần.
- **Các bước:**
  1. Khởi tạo bảng bằng 0.
  2. Đầu mỗi lượt quét, đặt bảng gia số về 0.
  3. Với từng mẫu, tính mục tiêu, trừ dự báo đầu lượt quét và cộng phần lệch vào ô của trạng thái mẫu rời đi.
  4. Hết mẫu thì nhân gia số với bước học và sửa mọi ô cùng lúc.
  5. Dừng khi thay đổi lớn nhất nhỏ hơn ngưỡng hoặc hết số lượt quét cho phép.
- **Vì sao bỏ được phụ thuộc thứ tự:** cả bốn đóng góp 2, 2, 1, 2 đọc cùng bảng 0, mà tổng thì không đổi khi đổi thứ tự cộng. Hình H20 cho thấy điều này rất rõ.
- **Khác TD(0) ở đâu:** TD(0) trực tuyến đọc ô Nóng vừa bị sửa (phi ví dụ ở L05-4-02).

Chỗ còn vướng:
- Trên trang không có câu nào nói cập nhật theo lô **giữ lại** gì của TD(0): cùng mục tiêu, cùng dạng "mục tiêu trừ dự báo". Em phải tự suy ra.
- Định nghĩa ở L05-4-02 không nói lượt quét được **lặp lại trên cùng tập mẫu cố định**.
- Em dễ lẫn "lượt" (một lần chạy xe) với "lượt quét" (một lần đọc hết dữ liệu). Phi ví dụ viết "trong lượt", tiêu đề L05-4-05 viết "hai lượt quét", câu hỏi L05-4-12 viết "trên hai lượt".
- Ở listing, em không biết thuật toán chọn mục tiêu TD hay Monte Carlo bằng cách nào. Dòng "hoặc Y ← g" không gắn với tham số nào trong chữ ký thủ tục (**không rút ra được từ trang chiếu** L05-4-04).

**Theo lô với mục tiêu TD (L05-4-05, L05-4-08).** Bảy chuyển được gom theo nơi rời (bốn rời Mát, ba rời Nóng). Ở lượt quét 2, mục tiêu được tính lại bằng bảng mới, nên dữ liệu giữ nguyên mà mục tiêu đổi. Hai dòng sai lệch $-\tfrac1{16}$ và $\tfrac9{16}$ giờ có đường tính. Theo L05-4-08, gia số bằng 0 khi bảng thỏa phương trình Bellman của mô hình đếm.

Chỗ còn vướng:
- Bước gom "ba mẫu sang Nóng và một mẫu ở lại" thành "4 nhân (¾ sang Nóng, ¼ ở lại)" em phải tự làm.
- Giá trị nghiệm $(-\tfrac{10}{13};-\tfrac{84}{13})$ không có trên L05-4-08. Mô tả hình thu gọn không có nó, dù phần "Quyết định" nói "đọc trên hình".
- Trang không nói nghiệm này **chính là** mốc "đếm rồi giải hệ" ở đầu bài. Cả hai điểm này **không rút ra được từ trang chiếu** L05-4-08.

**Theo lô với mục tiêu Monte Carlo (L05-4-06, L05-4-07).** Bốn lợi tức lần ghé đầu được cố định. Mỗi lượt quét đưa dự báo về gần trung bình mẫu. Với bước $\tfrac18$, khoảng cách còn lại ¾ sau mỗi lượt quét (hình đoạn thẳng H22).

Chỗ còn vướng: $n(s)$ xuất hiện ở L05-4-07 mà chưa được giải thích. Trang sau mới định nghĩa nó là "số mẫu rời $s$", và nghĩa đó là của mục tiêu TD. Em không biết với Monte Carlo thì $n(\mathrm M)=2$, nên không tự ra được ¾ (**không rút ra được từ trang chiếu** L05-4-07).

**Monte Carlo mọi lần ghé (dòng bảng ở L05-4-09).** Lần này em kể lại được, nhờ hình L05-4-06 ghi thêm $-3$, $-10$, $-3$ cạnh ba lần ghé sau. Ví dụ, Mát có bốn lợi tức $\tfrac74,-3,-\tfrac12,-3$, trung bình $-1{,}188$. Tuy vậy L05-4-09 không nhắc em quay lại hình đó.

**Đếm rồi giải hệ trong bài tập (L05-4-14, L05-4-15).** Em làm theo được. Riêng hai lợi tức mới $2$ và $-4$ của lượt 3 không có đường tính (**không rút ra được từ trang chiếu** L05-4-14).

### 1.3. Các công thức chính

- **L05-4-03, $V_{k+1}=V_k+\alpha\Delta_k$:**
  - (1) tổng sai lệch;
  - (2) mục tiêu của mẫu;
  - (3) dự báo đầu lượt quét;
  - $\alpha$ là phần của tổng được dùng để sửa ô.

  Dòng thay số $3\cdot2+1=7$, rồi $\tfrac78$, khớp hình. Em kể lại được trọn. Chỉ còn ký hiệu $i:\,s_i=s$ ("các mẫu rời $s$") và chỉ số $k$ là chưa được chú giải.
- **L05-4-07, truy hồi $V_{k+1}-\bar g=[1-\alpha n][V_k-\bar g]$:** vế trái là khoảng cách mới tới trung bình mẫu, vế phải là khoảng cách cũ nhân một hệ số. Dòng $\Delta_k=n[\bar g-V_k]$ cho thấy hệ số đến từ đâu. Em kể lại được, trừ $n(s)$ như đã nêu.
- **L05-4-08, $\Delta(s)=n(s)[(\hat TV)(s)-V(s)]$:**
  - dòng Mát: $4\cdot\tfrac74=7$ là tổng thưởng; ¼ và ¾ là tần suất trên hình;
  - $\hat T$ là "Bellman trên mô hình đếm".

  Em kể được. Nhưng trang không nói $\hat T$ là $T_\pi$ của Bài 04 với $(\hat p,\hat r)$ thay vào, nên em tưởng đây là một phép toán mới.
- **L05-4-11, $V_{k+1}=[1-\alpha n]V_k+\alpha n\,\hat TV_k$:** em thấy hai trọng số cộng lại bằng 1. Nhưng câu "khi $0<\alpha n\le1$ thì ô mới là trung bình có trọng số của ô cũ và $\hat TV_k$" không có trên trang. Vì sao TD cần $\le1$ còn Monte Carlo chỉ cần $<2$ em phải tự đoán. Dòng $\max\{1-\tfrac48\cdot\tfrac12,\,1-\tfrac38\cdot\tfrac12\}=\tfrac{13}{16}$ chỉ có số, không có công thức tổng quát $c=\max_s[1-\alpha n(s)(1-\gamma)]$. Em không biết $\tfrac12$ là $1-\gamma$, cũng không biết $c$ đo gì (**không rút ra được từ trang chiếu** L05-4-11).
- **L05-4-12:** câu hỏi không nói mục tiêu nào. Nếu em hiểu là Monte Carlo thì $\alpha n=\tfrac12\cdot2=1$, và bảng tới trung bình mẫu ngay sau một lượt quét, tức phương án C đúng. Chỉ khi xem hình lời giải (đường nét đứt ở $-\tfrac{10}{13}$) em mới biết câu hỏi nói về mục tiêu TD (**không rút ra được từ trang chiếu** L05-4-12).
- **L05-4-15:** câu "tần suất sang Nóng và vào Quá nhiệt quá cao" không có số đi kèm ($\tfrac23$ so với $\tfrac14$; $\tfrac35$ so với $\tfrac12$). Mốc $v_\pi$ để em tự kiểm tra sai số nằm ở L05-4-09, không ở trang bài tập.

**Tóm tắt các chỗ cần sửa trước:** L05-4-12 (thiếu mục tiêu), L05-4-11 (thiếu $c$ tổng quát và lý do trung bình có trọng số), L05-4-08 (thiếu nghiệm và quan hệ với mốc đầu bài), L05-4-07 ($n(s)$), L05-4-01, L05-4-04 (lý do quét lại; chi phí so với giải hệ).

---

## 2. Đề xuất lần trước đã thực hiện đến đâu

| Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|
| 4.1 L05-4-01: tên ô, khung $\alpha=\tfrac12$, bảng đầu, ngoặc 1,36; khóa cuối "điều kiện đủ" | Đã làm | Tốt. Câu nối vẫn chưa nói nhu cầu **quét lại nhiều lần**; bản đề xuất của lần trước cũng thiếu ý này. |
| 4.2 L05-4-02: định nghĩa lên đầu, hình hiện dần 2, 2, 1, 2 → 7 → ×⅛, phi ví dụ nêu thuộc tính vi phạm | Đã làm | Tốt, lỗi trình tự định nghĩa–ví dụ đã hết. Còn hai chỗ thiếu: định nghĩa không có "tập mẫu cố định, lặp lượt quét"; câu "tương tự TD(0) … nhưng …" đã bị bỏ, nên trang không còn nói phần nào giữ nguyên so với TD(0). Lý do $\alpha=\tfrac18$ khác $\tfrac12$ chỉ nằm ở ghi chú diễn giả. |
| 4.3 Sửa "mọi mục tiêu đọc cùng bảng" | Đã làm | Rất tốt: chú giải (3) "dự báo đầu lượt quét", dòng "Trực quan." mới, câu nối L05-4-07, mũi tên tới phép trừ ở H21 đều khớp. |
| 4.4 Tô dòng 2, 4 và dòng cộng dồn; nghĩa $\eta$, $K$; mẫu Monte Carlo từ lượt kết thúc | Đã làm | Tốt. Câu "không lưu mô hình chuyển" chưa được dùng: dòng "Thuật toán." chỉ nói "đọc mỗi mẫu một lần", nên chi phí so với giải hệ vẫn chưa lên trang. |
| 4.5 Hai dòng sai lệch ở lượt quét 2; nhãn $-3$, $-10$, $-3$; câu nối L05-4-06 | Đã làm | Tốt. Hai sai lệch của Nóng ($\tfrac{61}{16}$, $-\tfrac{61}8$) vẫn phải tự suy theo mẫu, mức nhẹ. |
| 4.6 Hình đường đi của Mát qua các lượt quét | Chưa làm, chuyển cho tác giả | Lý do chưa làm (ghi chú không có số) đúng với P1. Xem mục 6. |
| 4.7 Dòng $\Delta_k=n[\bar g-V_k]$, truy hồi, hình đoạn thẳng | Đã làm | Tốt. Số ký hiệu nội dòng vẫn là **5**, dù "Số đếm" ghi 3 (xem 4.4). |
| 4.8 Giả thiết có mẫu, chú giải $\hat T$, tên kèm nghĩa, hình mô hình đếm dùng lại | Đã làm phần lớn | Thiếu giá trị nghiệm trên trang và câu nối với mốc đầu bài; $\hat T$ chưa được gọi là $T_\pi$ trên mô hình đếm. |
| 4.9 Hàng $v_\pi$, cột sai số tuyệt đối, tô ô nhỏ nhất, phép thế đầy đủ | Đã làm | Tốt. Câu kết bị cắt mất chủ ngữ nhân quả ("nghiệm TD dùng tần suất…"), nên còn như một cụm rời. |
| 4.10 Tiêu đề mới, hình H23, điều kiện "thưởng 0", "được kỳ vọng" | Đã làm phần lớn | Thiếu mắt xích $v(\mathrm A)=v(\mathrm B)$. Dòng "Nếu …:" treo lửng trước dòng kết. |
| 4.11 Dạng trộn, hệ số co có thay số, "điều kiện đủ" | Đã làm một phần | Có công thức nhưng thiếu câu "trung bình có trọng số" và thiếu dạng tổng quát của $c$. |
| 4.12 Bối cảnh câu hỏi, hình lời giải | Đã làm một phần | Có "hai lượt, bảng 0" nhưng **thiếu "mục tiêu TD"**, nên câu hỏi có hai đáp án. Hình chỉ có 3 điểm cộng lượt quét 50. |
| 4.13 Khôi phục "giải thích" ở (c), tô lượt 3, câu kết nhân quả | Đã làm | Tốt. Câu kết thiếu số tần suất. Dòng "Số đếm" của L05-4-13 vẫn ghi "giải thích … ở ghi chú diễn giả", mâu thuẫn với mặt trang. |
| 5.1 Sửa 1,32 thành 1,31 | Đã làm | Đúng: $\tfrac{961}{731}\approx1{,}3146$. |
| 5.3 Chi phí và Lunar Lander lên mặt trang | Chưa làm | Cả hai vẫn chỉ ở ghi chú diễn giả, nên khung khái niệm thiếu bước "liên hệ thực tế" (xem 4.6). |
| 6.3 Câu đủ nghĩa ở L05-4-13 | Chưa làm | "Câu hỏi: Với ba lượt, $\gamma=\tfrac12$:" vẫn là cụm cụt. |

**Nhận định chung.** Tác giả đã làm hầu hết đề xuất, và các lỗi nặng nhất của bản trước đã hết: mâu thuẫn về mục tiêu Monte Carlo, thứ tự định nghĩa–ví dụ, số 1,32, thiếu mốc $v_\pi$. Phần còn lại tập trung ở cuối mạch (L05-4-08, L05-4-11, L05-4-12). Ở đó công thức đã có nhưng câu giải nghĩa bị lược vì trang chạm trần.

---

## 3. Kiểm trình tự NT-RL-14 (một bài toán, mười bước)

| Bước | Trang | Kết quả |
|---|---|---|
| 1 Bài toán, giới hạn Bài 04 | L05-1-05; bản đồ mạch 1 ("đánh giá chính sách đọc $p$") | Đạt theo bản đồ. Cần một câu đủ nghĩa trên trang về việc quy hoạch động cần $p$ ở mọi trạng thái. |
| 2 Ví dụ chung | L05-1-06–08, xe đua, $\pi_{\mathrm{deu}}$, $\gamma=\tfrac12$, mốc mô hình đếm | Đạt |
| 3 Ứng dụng có nguồn | L05-1-09 | Đạt về vị trí. Theo 1.10, "Nguồn" nằm ở ghi chú diễn giả; nên có ít nhất tên nguồn ngắn trên mặt trang. |
| 4 Tính chất | L05-2-01–05 | Đạt |
| 5 Ý tưởng, cập nhật tính tay, $\alpha_n=1/n$ là trường hợp riêng | L05-2-06–09; L05-3-02; L05-4-02, 03 | Đạt. Ở mạch 4, quan hệ "cùng quy tắc, khác mục tiêu" với TD(0) và Monte Carlo không còn được nói thẳng, vì câu "tương tự … nhưng …" đã bị bỏ. |
| 6 Listing, chạy tay ngay sau | L05-2-10–12; L05-3-07–09; L05-4-04–06 | Đạt |
| 7 Cài đặt | L05-2-13, L05-3-10; mạch 4 không đòi | Đạt |
| 8 Đánh giá | L05-2-14–18; L05-3-11–14; L05-4-07–11 | Đạt về vị trí. Chi phí của cập nhật theo lô chưa có trên trang. |
| 9 Cải tiến, giới hạn có số | L05-3-01; L05-4-01 (1,36) | Đạt |
| 10 Câu hỏi, bài tập | L05-1-07, L05-2-19/20, L05-3-15/16, L05-4-12, L05-4-13–15 | Đạt. Bài tập tổng hợp có lời giải ở cuối mạch nội dung cuối. |

Ranh giới với Bài 02–04 được giữ: L05-4-11 chỉ dùng lại tính co, L05-4-08 dùng lại phương trình Bellman. Các giả thiết lượt kết thúc (L05-4-04), "mỗi trạng thái có mẫu" (L05-4-08), $\gamma<1$ (L05-4-11) và Markov (L05-4-10) đều có trên trang. Hướng "TD xa $v_\pi$ hơn trên xe đua, A–B thì ngược lại" đúng và có điều kiện.

**Điểm trừ trình tự (Mạch dẫn dắt):**
- **L05-4-06 → L05-4-07–09.** L05-4-06 kết bằng "Mát 0,92 với TD, 0,27 với Monte Carlo". Ba trang sau, nghiệm TD ở Mát lại là $-0{,}769$, thấp hơn Monte Carlo. Không có trang hay hình nào báo trước sự đảo chiều, nên chỗ chuyển thiếu lý do.
- **L05-4-02, khung khái niệm.** Cập nhật theo lô và ước lượng tương đương chắc chắn đều thiếu bước "liên hệ thực tế" trên trang.
- **L05-4-10 → L05-4-11.** Đi từ $\gamma=1$ về $\gamma<1$: nhãn hàng "TD, $\gamma<1$" đã đỡ, nhưng câu nối chưa nói "trở lại xe đua". Mức nhẹ.

---

## 4. Điểm trừ và đề xuất theo trang (theo thứ tự ưu tiên)

### 4.1. L05-4-12: câu hỏi có hai đáp án (Hiểu trực quan thuật toán, Cân bằng trực giác–chứng minh)
Với mục tiêu Monte Carlo, $\alpha=\tfrac12$ cho $\alpha n=1$, và bảng tới $(\tfrac58;-\tfrac{21}4)$ ngay sau một lượt quét. Như vậy phương án C đúng. Hình lời giải lại vẽ đường TD.

**Sửa:**
- Câu hỏi: "**Câu hỏi:** Trên hai lượt xe đua, mục tiêu TD, từ bảng 0 và $\alpha=\tfrac12$, giá trị Mát thay đổi thế nào qua các lượt quét?"
- Các phương án viết đủ đối tượng:
  - A. "hội tụ nhanh hơn so với $\alpha=\tfrac18$"
  - B. "dao động quanh nghiệm, biên độ không đổi"
  - C. "hội tụ về trung bình mẫu"
  - D. giữ nguyên
- Bù số âm tiết bằng cách để nhãn đường nét đứt trên hình là "nghiệm TD" (≤ 5 âm tiết).

### 4.2. L05-4-11: điều kiện bước học chỉ có công thức (Hiểu trực quan thuật toán, Cân bằng, Liên kết ví dụ–toán)
- Thay câu nối bằng: "Khi $0<\alpha n(s)\le1$, ô mới là trung bình có trọng số của ô cũ và $(\hat T\tD{V_k})(s)$:" Độ dài gần bằng câu cũ.
- Công thức hiển thị thứ hai viết đủ: $c=\max_s\bigl[1-\alpha n(s)(1-\tB\gamma)\bigr]=\max\{1-\tfrac48\cdot\tfrac12,\ 1-\tfrac38\cdot\tfrac12\}=\tfrac{13}{16}$.
- Bảo đảm nói rõ $c$ đo gì: "**Bảo đảm:** khi điều kiện đủ đúng, mỗi lượt quét nhân khoảng cách tới nghiệm mô hình đếm với nhiều nhất $c$."
- Nếu vượt 50, rút ô bảng "Monte Carlo lần ghé đầu" thành "Monte Carlo".

Với câu trung bình có trọng số, sinh viên tự giải thích được vì sao TD cần $\le1$: trọng số phải không âm vì mục tiêu đọc bảng đang đổi. Monte Carlo chỉ cần $<2$, vì mục tiêu cố định và có vượt qua trung bình mẫu thì khoảng cách vẫn giảm.

### 4.3. L05-4-08: nghiệm và mốc đầu bài (Ý đồ, Liên kết ví dụ–toán, Từ lý thuyết đến thuật toán)
- Công thức hiển thị dạng `aligned` thêm một dòng đầu, chính là ý tưởng chứng minh Mệnh đề 05.27(a) trên ví dụ:
  $\Delta(\mathrm M)=3\bigl[\tA2+\tB{\tfrac12}\tD{V(\mathrm N)}-\tD{V(\mathrm M)}\bigr]+\bigl[\tA1+\tB{\tfrac12}\tD{V(\mathrm M)}-\tD{V(\mathrm M)}\bigr]=4\bigl[\tfrac74+\tfrac12(\tfrac14V(\mathrm M)+\tfrac34V(\mathrm N))-V(\mathrm M)\bigr]$.
  Dòng này vẫn nằm trong một công thức hiển thị.
- Gộp tên vào mệnh đề: "**Mệnh đề.** Khi mỗi trạng thái có mẫu, gia số bằng 0 đúng khi $\tD V=\hat T\tD V$; nghiệm đó là ước lượng tương đương chắc chắn (certainty-equivalence estimate), coi mô hình đếm là đúng."
- Chú giải: "$\hat T$: $T_\pi$ với $(\hat p,\hat r)$ thay mô hình thật". Như vậy $\hat T$ là một lần nhắc lại, không thành phần tử mới, và quan hệ tổng quát–riêng được nói rõ.
- Bỏ "$n(s)$: số mẫu rời $s$" vì hình đã ghi "bốn chuyển", "ba chuyển".
- Trên hình mô hình đếm, thêm nhãn "$\hat V=(-\tfrac{10}{13};-\tfrac{84}{13})$" và nhãn ngắn "mốc đầu bài".

### 4.4. L05-4-07: $n(s)$ và mật độ (Liên kết ví dụ–toán)
Phần chữ hiện có 5 ký hiệu nội dòng ($\bar g(s)$, $\alpha n(s)\in(0,2)$, $\alpha=\tfrac18$, $\tfrac34$, $(\tfrac58;-\tfrac{21}4)$), vượt trần 4.

**Sửa:**
- Câu nối: "Lợi tức Monte Carlo giữ nguyên qua mọi lượt quét; $\bar g(s)$ là trung bình của $n(s)$ lợi tức tại $s$:"
- Chuyển dòng "Với $\alpha=\tfrac18$ …" thành công thức hiển thị thứ hai: $1-\tfrac18\cdot2=\tfrac34,\quad \tD{V_k}\to(\tfrac58;-\tfrac{21}4)$.
- Trên hình H22, thêm nhãn ngắn "$\alpha n=1$: tới ngay $\bar g$". Nhãn này nối với trường hợp riêng $\alpha_n=1/n$ của mạch 2: một lượt quét với $\alpha=1/n(s)$ cho đúng trung bình mẫu.

### 4.5. L05-4-01, L05-4-02, L05-4-04: lý do quét lại, phần giữ nguyên, chi phí (Ý đồ, Mạch dẫn dắt, Từ lý thuyết đến thuật toán)
- **L05-4-01, câu nối:** "Chỉ có hai lượt, nên muốn dùng lại chúng nhiều lần; TD(0) sửa bảng sau mỗi chuyển." Bù bằng cách rút câu cuối thành "Đảo thứ tự lượt làm Nóng lệch $1{,}36$."
- **L05-4-02, định nghĩa:** "**Định nghĩa.** Cập nhật theo lô (batch updating) quét lặp một tập mẫu cố định với cùng mục tiêu như TD(0), nhưng giữ bảng nguyên trong mỗi lượt quét và ghi tổng sai lệch một lần."
  - Câu này đưa câu "tương tự … nhưng …" trở lại trong định nghĩa.
  - Phi ví dụ đổi "trong lượt" thành "trong lượt quét", để không lẫn với "lượt".
- **L05-4-04:**
  - Dòng "Thuật toán.": "Mỗi lượt quét đọc mỗi mẫu một lần, tốn $O(\lvert\mathcal D\rvert)$, và không lưu mô hình chuyển."
  - Chữ ký: CẬP-NHẬT-THEO-LÔ($\mathcal D,\gamma,\alpha,\eta,K$, *mục tiêu*).
  - Hàm con: CỘNG-GIA-SỐ($\Delta$, $V$, mẫu, *mục tiêu*) với "nếu mục tiêu = TD: … ngược lại: …". Khi truyền $V$ vào hàm con chỉ để đọc, listing tự cho thấy bảng đầu lượt quét không bị sửa giữa chừng.

### 4.6. L05-4-10: mắt xích $v(\mathrm A)=v(\mathrm B)$ và liên hệ thực tế (Cân bằng, Mạch dẫn dắt)
- Chuyển "$\gamma=1$" và "≤ 2 bước" vào nhãn hình (≤ 5 âm tiết). Phần chữ được giải phóng chừng 12 âm tiết.
- Hai dòng chữ:
  - "Nếu A luôn sang B với thưởng 0 và quá trình Markov thì $v(\mathrm A)=v(\mathrm B)$."
  - "Nghiệm TD ước lượng A từ cả tám lượt, nên được kỳ vọng sai số nhỏ hơn Monte Carlo trên dữ liệu mới."
- Thêm một dòng kết quả thực tế (cho phép theo TB25), lấy từ Tình huống 05.1: "Lunar Lander gộp quan sát thành ô không Markov: trên 2 000 lượt, TD theo lô sai số lớn hơn Monte Carlo." Dòng này là bước "liên hệ thực tế" cho cả hai khái niệm mới, và cho thấy điều kiện Markov là giới hạn có thật.

### 4.7. L05-4-09: câu kết có chủ thể (Liên kết ví dụ–toán)
"Ở đây Monte Carlo lần ghé đầu gần $\tD{v_\pi}$ nhất; nghiệm TD dùng tần suất Mát sang Nóng $\tfrac34$, còn xác suất thật là $\tfrac14$." Thêm khoảng 4 âm tiết, trang còn dưới 80.

Nhỏ: trong phép thế, viết $\tfrac34\cdot\bigl(-\tfrac{21}4\bigr)$ thay cho "$-\tfrac34\cdot\tfrac{21}4$" để khớp từng số hạng với $\tfrac34V(\mathrm N)$ ở L05-4-08.

### 4.8. L05-4-13–15: bài tập tự kiểm được (Liên kết ví dụ–toán)
- **L05-4-13:** "**Câu hỏi:** Với ba lượt trên và $\tB\gamma=\tfrac12$, trả lời ba câu sau." (c): "So hai nghiệm với $\tD{v_\pi}$ và giải thích độ lệch của mô hình đếm." Bù bằng cách bỏ chữ "Tính" ở (a), vì động từ đã có trong câu dẫn.
- **L05-4-14:** công thức hiển thị thứ nhất đổi thành `aligned`, dòng đầu là hai lợi tức của lượt 3: $2+\tfrac12\cdot2+\tfrac14\cdot1+\tfrac18(-10)=2$ và $1+\tfrac12(-10)=-4$. Vẫn là một công thức hiển thị.
- **L05-4-15:** thêm hàng "giá trị đúng $\tD{v_\pi}$: $1{,}412$; $-4{,}941$" vào bảng sai số (số trong ô không tính). Thay câu cuối bằng một hình nhỏ hai cặp cột "đếm / thật": Mát sang Nóng $\tfrac23$ / $\tfrac14$; Nóng vào Quá nhiệt $\tfrac35$ / $\tfrac12$. Câu nhân quả giữ ngắn.

### 4.9. Trực quan hóa còn thiếu (Trực quan hóa)
- Quá trình tiến tới hai nghiệm (L05-4-06 → L05-4-09) và điều kiện bước học (L05-4-11) vẫn chỉ có chữ, bảng và công thức. Hình đường đi ở mục 6 là đề xuất có lợi nhất. Nó cho thấy TD ở Mát tăng tới $0{,}92$ rồi giảm theo Nóng: mục tiêu Mát đọc ô Nóng, nên bootstrap hiện lên trực quan.
- L05-4-05: có thể nối dài khối `aligned` thêm hai dòng sai lệch của Nóng, vẫn trong một công thức hiển thị.

---

## 5. Kiểm số liệu và độ nhất quán của storyboard

Tôi đã tính lại và thấy đúng:
- các bảng của L05-4-05, L05-4-06;
- $\tfrac58-\tfrac5{32}=\tfrac34\cdot\tfrac58$ (H22);
- $-\tfrac9{64}$ ở L05-4-09;
- $\tfrac{13}{16}$ ở L05-4-11;
- các điểm $3{,}5$; $-6{,}25$ của L05-4-12;
- $\tfrac{13}{12}$, $-\tfrac{29}6$, $\hat r=(\tfrac{11}6;-\tfrac{28}5)$, các hệ số $\tfrac16,\tfrac13,\tfrac1{10}$ và bốn sai số $0{,}33$; $0{,}11$; $1{,}71$; $1{,}31$ ở L05-4-14, 15.

Những chỗ storyboard tự mâu thuẫn, cần sửa để người dựng trang không làm theo phần cũ:
- **L05-4-02 "Số đếm":** còn ghi "Câu 'tương tự … nhưng …' lên mặt trang", nhưng mặt trang không còn câu đó. Mục 1.5 và 1.8 của `storyboard-chung.md` cũng vậy: mục 1.8 vẫn ghi tên "cập nhật theo lô" lên trang lần đầu ở L05-4-03.
- **L05-4-07 "Số đếm":** ghi "ba ký hiệu nội dòng", thực tế là 5.
- **L05-4-08 "Quyết định":** ghi "nghiệm đọc trên hình", nhưng mô tả hình không có nghiệm.
- **L05-4-13 "Số đếm":** ghi "giải thích độ lệch … ở ghi chú diễn giả", trái với mặt trang.
- **L05-4-04 "Quyết định":** ghi "câu chi phí theo Nhận xét 05.28", nhưng mặt trang không nói "không lưu mô hình".
- **"Câu chuyện" đầu mạch:** câu "nếu không, bảng dao động với biên độ tăng" nói quá. Theo mục "Đọc thêm" của ghi chú, $\alpha=\tfrac14$ vẫn hội tụ dù đã ở biên điều kiện đủ, và trên hai lượt này lượt quét TD hội tụ khi và chỉ khi $\alpha<0{,}482$. Câu này không lên trang, nhưng không được đưa vào ghi chú diễn giả.

---

## 6. Câu hỏi cho tác giả

Không có điểm trừ nào trong báo cáo chỉ sửa được bằng cách trái luật cố định. Ba việc dưới đây cần tác giả quyết vì đụng tới ghi chú nguồn (P1) hoặc trần trang.

1. **Hình đường đi của Mát (L05-4-06 hoặc L05-4-07).** Tôi tính lại theo quy tắc của Thuật toán 05.25, với $\alpha=\tfrac18$:

   | Lượt quét | 0 | 1 | 2 | 3 | 4 | 5 | 10 | giới hạn |
   |---|---|---|---|---|---|---|---|---|
   | TD, Mát | 0 | 0,875 | 0,922 | 0,680 | 0,377 | 0,100 | −0,597 | −0,769 |
   | Monte Carlo, Mát | 0 | 0,156 | 0,273 | 0,361 | 0,427 | 0,477 | 0,590 | 0,625 |

   Hai đường cắt nhau giữa lượt quét 3 và 4. Nếu tác giả bổ sung các số này vào Ví dụ 05.14, hình có thể thay câu "0,92 với TD và 0,27 với Monte Carlo" ở L05-4-06, không thêm trang.
2. **Hình dao động ở L05-4-12.** Với $\alpha=\tfrac12$, lượt quét 3 và 4 cho Mát là $5{,}28$ và $-7{,}30$ (tôi đã kiểm). Có bổ sung vào Nhận xét 05.28 để hình có năm điểm đầu liên tục không?
3. **Mạch 4 không có trang "Bài tập: …" riêng** (lời giải không trên trang, ví dụ Bài tập 05.5). Deck đang ở trần 72 trang. Bài tập tổng hợp L05-4-13–15 có được tính là bài tập cuối mạch 4 không? Nếu không, trang nào sẽ được gộp?

---

## 7. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: nhu cầu bỏ phụ thuộc thứ tự rõ từ L05-4-01, nhưng lý do quét lại nhiều lần và lợi ích của việc quét so với giải hệ mô hình đếm vẫn cần kiến thức ngoài trang. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: ý tưởng, các bước, listing và chạy tay khớp nhau, nhưng điều kiện bước học của TD (L05-4-11) chỉ có công thức, và L05-4-12 không nói mục tiêu nên có hai đáp án. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: trình tự vòng rút gọn đúng và lỗi định nghĩa–ví dụ đã sửa, còn chỗ đảo chiều 0,92 → −0,769 không được báo trước, và bước liên hệ thực tế của hai khái niệm vắng mặt trên trang. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: H20, H21, H22, H23, H24 mang ý chính, nhưng quá trình tiến tới hai nghiệm và lý do điều kiện bước học (L05-4-11) chưa được vẽ. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: L05-4-03, 05, 07, 08 có dòng thay số, còn $n(s)$ ở L05-4-07, $c$ tổng quát ở L05-4-11, lợi tức lượt 3 ở L05-4-14 và tần suất ở L05-4-15 chưa có nghĩa hoặc đường tính trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: nghiệm Monte Carlo có cả trực giác (đoạn thẳng) lẫn dòng chứng minh, nhưng tính co của lượt quét TD thiếu câu trực giác "trung bình có trọng số", và A–B thiếu mắt xích $v(\mathrm A)=v(\mathrm B)$. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: dòng đặt lại $\Delta$, dòng ghi đồng thời và dòng dừng gắn với tính chất đã nêu, còn việc chọn mục tiêu chưa thành tham số của listing và chi phí không lưu mô hình chưa lên trang. |
