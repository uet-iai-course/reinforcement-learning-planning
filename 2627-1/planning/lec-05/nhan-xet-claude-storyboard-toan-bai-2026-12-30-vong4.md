# Nhận xét của Claude CLI (thay Codex): storyboard toàn bài "toàn bài", Bài 05 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-05/storyboard.md` tại `db89d39` cộng thay đổi chưa commit; 65 trang (L05-1-10, L05-5-04, L05-1-03, L05-2-01, L05-2-05, L05-2-09, L05-2-06, L05-2-08, L05-2-10, L05-2-13, L05-2-20, L05-3-02, L05-3-10, L05-2-14, L05-2-19, L05-3-01, L05-3-11, L05-3-16, L05-1-08, L05-4-01, L05-4-15, L05-2-04, L05-2-11, L05-2-12, L05-3-08, L05-3-09, L05-3-15, L05-4-05, L05-4-06, L05-4-12, L05-4-13, L05-1-02, L05-1-04, L05-5-01, L05-5-02, L05-5-03, L05-1-05, L05-1-06, L05-1-07, L05-1-09, L05-2-07, L05-3-03, L05-3-06, L05-4-02, L05-4-03, L05-3-07, L05-4-04, L05-4-11, L05-2-18, L05-3-14, L05-4-07, L05-2-15, L05-4-08, L05-3-12, L05-3-13, L05-4-10, L05-2-02, L05-2-03, L05-3-04, L05-1-01, L05-2-00, L05-3-00, L05-4-00, L05-5-00, L05-4-09).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-toan-bai-2026-12-30-vong3.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,07).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của Bài 05, phần kế hoạch chung (câu hỏi trung tâm, bảng mạch, danh sách trang): tệp `storyboard-chung.md`. Đây là kịch bản lập trước khi dựng trang chiếu. Nhận xét mạch truyện của cả bài: thứ tự các mạch, câu hỏi và đầu ra của từng mạch, liên kết giữa các mạch.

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
Nội dung nguồn là ghi chú bài giảng, tệp `ghi-chu.md`.
Mặt trang và hình dự kiến của mọi mạch (không có ghi chú diễn giả) ở `storyboard-cac-mach.md`; dùng tệp này để kể lại và chấm cả bài.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L05-1-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard Bài 05: Dự đoán phi mô hình (vòng 4, bản sau chỉnh sửa)

## 1. Kể lại như sinh viên

*Em chỉ đọc mục "Mặt trang" và hình dự kiến trong `storyboard-cac-mach.md`. Em không đọc ghi chú diễn giả, ghi chú bài giảng hay các cột "Quyết định".*

### 1.1. Ý đồ của bài

Ở Bài 04, mỗi lượt quét của đánh giá chính sách phải đọc xác suất chuyển $p$ ở mọi trạng thái (`L05-1-02`, `L05-1-05`). Bây giờ $p$ bị che, em chỉ có vài lượt xe đua sinh theo chính sách chọn đều, và vẫn phải ước lượng giá trị của chính sách đó (`L05-1-06`, `L05-1-07`, `L05-1-10`). Cách đầu tiên em nghĩ tới là đếm tần suất rồi giải hệ. Cách này sai $2{,}18$ ở Mát vì hai lượt quá ít (`L05-1-08`).

Bài đi qua ba cách. Cách thứ nhất lấy trung bình lợi tức đã xảy ra (Monte Carlo), nhưng phải chờ hết lượt. Cách thứ hai sửa bảng sau từng chuyển (TD(0)), nhưng kết quả phụ thuộc thứ tự lượt. Cách thứ ba quét lại một tập lượt cố định (theo lô). Cuối bài, em biết mỗi cách hội tụ về đâu và cần điều kiện gì.

### 1.2. Các phương pháp

**Mô hình đếm (`L05-1-08`)**
- Ý tưởng: dựng lại xác suất chuyển và thưởng trung bình từ các chuyển đã thấy, rồi giải phương trình Bellman như Bài 04.
- Các bước: gom các chuyển theo trạng thái xuất phát, kể cả tự chuyển. Đếm tỉ lệ đi tới mỗi nơi, lấy trung bình thưởng, rồi giải hệ.
- Giới hạn: ở Mát, ba trong bốn chuyển sang Nóng, trong khi xác suất thật chỉ là một phần tư. Vì thế mô hình đánh giá Mát quá thấp.
- Em chưa rõ đây có phải là "phi mô hình" hay không. Đầu vào chỉ gồm các lượt, nhưng tên lại là "mô hình". Vai trò "có mô hình" của trang này không rút ra được từ trang chiếu (`L05-1-08`).

**Monte Carlo lần ghé đầu tiên (`L05-2-01`–`L05-2-18`)**
- Ý tưởng: lợi tức sau mỗi lần ghé là một mẫu có kỳ vọng bằng giá trị cần tìm, nên chỉ cần lấy trung bình.
- Các bước:
  1. Đặt hai bảng (giá trị, đếm) bằng 0.
  2. Cho xe chạy hết một lượt.
  3. Tính lợi tức ngược từ cuối lượt.
  4. Duyệt xuôi để nhận ra lần đầu tới mỗi trạng thái.
  5. Ở lần đầu đó, tăng bộ đếm và kéo giá trị về lợi tức một phần bằng nghịch đảo số đếm.
  6. Bỏ qua các lần ghé sau trong cùng lượt.
  7. Sang lượt mới thì chỉ xóa tập đã ghé.
- Vì sao đúng: hai lịch sử khác nhau cùng tới Mát thì phần còn lại có cùng phân phối (hình H9). Mỗi lượt góp một mẫu, nên các mẫu độc lập.
- Khác mô hình đếm: không dựng mô hình, không giải hệ. Đổi lại phải chờ hết lượt, và cần 389 lượt để độ lệch chuẩn ở Mát không vượt 0,1.
- Hai biến thể: mọi lần ghé (`L05-2-16`) và bước hằng (`L05-2-17`).
  - Mọi lần ghé dùng cả lợi tức của lần ghé sau. Hai lợi tức này chung phần đuôi nên phụ thuộc nhau. Vì sao điều đó làm ước lượng có thể chệch thì chỉ rút ra được một nửa: lời giải "lượt ghé nhiều lần nặng hơn" (`L05-2-19`) chưa nói vì sao nặng hơn thì chệch.
  - Với bước hằng, mẫu mới luôn giữ một nửa trọng số nên bảng dao động mãi. Con số $1{,}29$ không rút ra được từ trang chiếu (`L05-2-17`).

**TD(0) (`L05-3-01`–`L05-3-15`)**
- Ý tưởng: sau một chuyển, thay phần lợi tức chưa biết bằng dự báo đang có ở trạng thái kế tiếp.
- Các bước: quan sát thưởng và trạng thái kế. Lập mục tiêu bằng thưởng cộng giá trị kế đã chiết khấu (bằng 0 nếu là trạng thái kết thúc). So mục tiêu với dự báo cũ, sửa một phần sai lệch, rồi đi tiếp. Lượt bị cắt ở giới hạn $L$ thì đọc giá trị tại điểm cắt.
- Vì sao đúng: trung bình mục tiêu là $T_\pi V$, mà $T_\pi$ co về $v_\pi$. Hai điều kiện bước học lần lượt cho bảng "đi đủ xa" và cho "nhiễu tắt dần".
- Khác Monte Carlo: học trước khi lượt kết thúc, chạy được cả dưới $\pi_1$ (lượt không bao giờ kết thúc). Đổi lại, mục tiêu có thể chệch khi bảng sai, và bảng sai có thể làm phương sai lớn hơn (16,5 so với 3,88).
- Em không chắc "hai điều kiện Robbins–Monro" ở `L05-3-14` có phải là (1), (2) của `L05-3-13` hay không, vì trang `L05-3-13` không ghi tên đó.

**Cập nhật theo lô (`L05-4-01`–`L05-4-12`)**
- Ý tưởng: giữ bảng cố định trong một lượt quét, cộng mọi sai lệch theo trạng thái, rồi mới ghi.
- Các bước: chọn mục tiêu trước. Mỗi lượt quét đặt tổng sai lệch về 0, đọc từng mẫu, lấy mục tiêu trừ dự báo đầu lượt quét, cộng vào ô của trạng thái xuất phát. Đọc đủ mẫu thì ghi mọi ô cùng lúc. Dừng khi bảng đổi ít hoặc hết ngân sách quét.
- Vì sao cần: TD trực tuyến cho hai bảng lệch $1{,}36$ ở Nóng khi đổi thứ tự hai lượt (`L05-4-01`).
- Kết quả: với mục tiêu Monte Carlo, bảng về trung bình mẫu. Với mục tiêu TD, bảng về nghiệm của mô hình đếm ở đầu bài. Trên xe đua, nghiệm Monte Carlo gần $v_\pi$ hơn. Ở ví dụ A–B, khi quá trình Markov, TD được kỳ vọng sai ít hơn.
- Ba chỗ em không rút ra được từ trang chiếu:
  - Ở `L05-4-02`, "lượt quét" trong ngữ cảnh dữ liệu cố định nghĩa là gì, khác "lượt" ở chỗ nào. Mãi tới `L05-4-04` mới có câu "mỗi lượt quét đọc mỗi mẫu một lần".
  - Ở `L05-4-08`, $n(s)$ của mục tiêu TD là số chuyển rời $s$, khác $n(s)=2$ của trang trước. Em phải đoán từ số 4 trong công thức.
  - Ở `L05-4-12`, vì sao đáp án là D. Lời giải chỉ ghi "D.".

**Khi nào chọn cách nào (`L05-5-01`–`L05-5-04`)**
Lượt kết thúc và độc lập thì dùng Monte Carlo. Cần cập nhật sau mỗi chuyển thì dùng TD(0) với điều kiện Robbins–Monro. Chỉ có tập lượt cố định thì dùng cập nhật theo lô. Điều kiện bước học của nhánh theo lô không rút ra được từ trang chiếu (`L05-5-04`). Em phải quay về `L05-4-11`.

### 1.3. Các công thức chính

- **Bellman và lợi tức (`L05-1-02`, `L05-2-01`).** $R_{t+1}$ là thưởng vừa nhận. $\gamma$ giảm trọng số phần xa. $G_t$ là kết quả thật của phần lượt còn lại, còn $v_\pi(s)$ là trung bình của nó. Trên lượt 1, tính ngược được $-10,-3,-\tfrac12,\tfrac74$.
- **Mô hình đếm (`L05-1-08`).** $\hat r$ là thưởng trung bình theo nơi xuất phát. $\hat p$ là tỉ lệ đi tới từng nơi. Hàng Mát gồm $\tfrac74$, $\tfrac14$, $\tfrac34$. Dòng ba cho khoảng cách $2{,}18$ tới giá trị đúng.
- **Mệnh đề 05.4 (`L05-2-04`, `L05-2-05`).** $N_e(s)$ là số lần ghé trong lượt. Điều kiện $\Pr(N_e\ge k)>0$ bảo đảm lần ghé thứ $k$ có thể xảy ra. Hàm chỉ báo chọn đúng thời điểm ghé. Tính Markov thay phần tương lai bằng $v_\pi(s)$. Cộng theo thời điểm rồi chia cho xác suất. Lần ghé đầu là trường hợp $k=1$.
- **Quy tắc cập nhật (`L05-2-07`).** (1) là giá trị cũ, (3) là mục tiêu từ lượt, (4) là sai lệch cho hướng và độ dài cần đi, (2) là phần thực sự đi. Thay số: $\tfrac74+\tfrac12(-\tfrac94)=\tfrac58$. Trục số H10 vẽ đúng phép tính này.
- **Trung bình mẫu (`L05-2-08`).** Đây là trường hợp $\alpha_n=1/n$. Dòng một cho thấy vì sao bước $1/n$ ra đúng trung bình.
- **Định lý 05.12 (`L05-2-14`, `L05-2-15`).** (1) là không chệch, (2) là hội tụ hầu chắc chắn, $\operatorname{Var}=\sigma^2/n$. Hai chỗ em không rút ra được từ trang chiếu:
  - $V^{(M)}$ khác $V_n$ ở chỗ nào (`L05-2-14`).
  - $\tfrac{9688}{1649}$ lấy từ đâu, và vì sao tác tử không biết $p$ mà vẫn có $\sigma^2$ (`L05-2-15`).
- **Trọng số bước hằng (`L05-2-17`).** $(1-\alpha)^n V_0$ là phần còn lại của bảng đầu. Mỗi mẫu cũ mất thêm một thừa số $(1-\alpha)$. Hình cho ba trọng số $\tfrac14,\tfrac14,\tfrac12$ và kết quả $\tfrac3{16}$.
- **Sai số TD (`L05-3-03`).** (1) là thưởng vừa nhận, (2) là giá trị kế đã chiết khấu, (3) là dự báo cũ. Thay số: $Y_1=1+\tfrac12\cdot1$, có nhãn cho biết ô nào được đọc.
- **Mệnh đề 05.17 (`L05-3-06`).** Vế trái là sai số Monte Carlo, vế phải cộng các sai số TD đã chiết khấu. Hình H14 cho thấy các dự báo ở giữa triệt tiêu, tổng ra $\tfrac34$.
- **Độ chệch TD (`L05-3-11`).** Dòng một là hướng sửa trung bình. Dòng hai cân sai số của từng trạng thái kế theo xác suất đi tới đó. Em đọc ra kết quả $\tfrac3{34}$, nhưng $P_\pi$ không có chú giải. Hai số $\tfrac34$, $\tfrac14$ em phải tìm lại ở cây bên trái hình `L05-3-02`.
- **Phương sai (`L05-3-12`).** Số hạng bị trừ là phần phương sai do tương lai còn ngẫu nhiên, và H17 vẽ đúng phần đó. Số $28{,}902$ ở Nóng không có nguồn trên trang.
- **Robbins–Monro (`L05-3-13`).** (1) cho tổng bước học vô hạn, tức bảng đi đủ xa. (2) cho tổng bình phương hữu hạn, tức nhiễu tắt dần.
- **Gia số theo lô (`L05-4-03`).** (1) là tổng sai lệch, (2) là mục tiêu của mẫu, (3) là dự báo đầu lượt quét. Thay số: $7\cdot\tfrac18=\tfrac78$.
- **Nghiệm Monte Carlo theo lô (`L05-4-07`).** Mỗi lượt quét giữ lại phần $1-\alpha n(s)$ của khoảng cách, ở đây là $\tfrac34$.
- **Nghiệm TD theo lô (`L05-4-08`).** Gia số tại Mát là $4[\ldots]$, với $\hat T$ là $T_\pi$ chạy trên mô hình đếm.
- **Hội tụ theo lô (`L05-4-11`).** Ô mới là trung bình có trọng số của ô cũ và $\hat T V_k$. Thay số cho $c=\tfrac{13}{16}$. Vì sao hệ số ở mỗi ô là $1-\alpha n(s)(1-\gamma)$ không rút ra được từ trang chiếu, vì trang thiếu mắt xích "$\hat T$ co với hệ số $\gamma$" (`L05-4-11`).

### 1.4. Các chỗ không rút ra được từ trang chiếu (cần sửa trước)

| Trang | Chỗ thiếu |
|---|---|
| `L05-1-08` | vai trò "mốc có mô hình" của phép đếm |
| `L05-2-14` | nghĩa của $V^{(M)}$ so với $V_n$ |
| `L05-2-15` | $\tfrac{9688}{1649}$ là số phân tích tính từ mô hình thật |
| `L05-2-17` | đường tính của $1{,}29$ |
| `L05-2-19` | vì sao trọng số theo số lần ghé gây chệch |
| `L05-3-11` | nghĩa của $P_\pi$ và nguồn của $\tfrac34$, $\tfrac14$ |
| `L05-3-13`/`L05-3-14` | tên Robbins–Monro gắn với hai tổng |
| `L05-4-02` | nghĩa của "lượt quét" khi dữ liệu cố định |
| `L05-4-08` | nghĩa của $n(s)$ với mục tiêu TD |
| `L05-4-11` | mắt xích về tính co |
| `L05-4-12` | lý do chọn D |
| `L05-5-04` | điều kiện bước học của nhánh theo lô |

So với vòng trước, danh sách ngắn hơn: các lỗ ở `L05-4-07`, ở dạng của hệ số co, và câu hỏi hai đáp án đã được vá.

---

## 2. Nhận xét chung

**Giữ nguyên năm mạch và thứ tự hiện có.** Mạch truyện của kế hoạch chung chặt chẽ:
- Mạch 1 cho một mốc sai có số.
- Mạch 2 đi từ tính chất tới thuật toán.
- Mạch 3 và mạch 4 mỗi mạch mở bằng một giới hạn có số của phương pháp trước: "không cập nhật lần nào dưới $\pi_1$" và "lệch $1{,}36$".
- Mạch 4 khép vòng bằng chính mốc mô hình đếm của mạch 1.

Bản này sửa đúng năm chỗ ưu tiên 1 của vòng trước. Đáng nhất là:
- `L05-4-12` giờ chỉ còn một đáp án đúng.
- `L05-5-02`, `L05-5-04` đã giữ điều kiện xác suất ghé dương, cùng phân phối và "mọi ô vô hạn lần".
- `L05-2-19` hỏi về phạm vi của bảo đảm.

Tôi đã tính lại các số cốt lõi: $v_\pi$, $v_{\pi_1}$, lợi tức lượt 1, hai lượt TD, độ lệch $1{,}36$, hai lượt quét của cả hai mục tiêu, ba nghiệm theo lô, hệ số $\tfrac{13}{16}$, dãy $3{,}5$; $-6{,}25$ khi $\alpha=\tfrac12$, phương sai $16{,}5$, H14, và lời giải ba lượt. **Không có số sai.**

Phần còn lại là ba loại việc:
1. Những con số phân tích chưa có nguồn trên trang: $\tfrac{9688}{1649}$, $1{,}29$, $P_\pi$, $28{,}902$.
2. Vài lý do chỉ có kết luận: `L05-4-12`, `L05-4-11`, `L05-2-19`.
3. Kế hoạch chung chưa khớp mặt trang ở khoảng mười chỗ (mục 7).

Mọi đề xuất dưới đây giữ 72 trang.

---

## 3. Đối chiếu với nhận xét trước

| Đề xuất vòng trước | Trạng thái | Đánh giá |
|---|---|---|
| `L05-4-12` nêu mục tiêu TD; sửa mục 1.9 | **Làm tốt** | Câu hỏi chỉ còn một đáp án. Còn hai việc: phương án A "hội tụ nhanh hơn" thiếu vế so sánh (mục 1.9 ghi "với $\alpha=\tfrac18$"), và lời giải chỉ có "D." (mục 4.4). |
| `L05-5-02`–`L05-5-04` giữ điều kiện | **Phần lớn** | Hàng lợi tức, lần ghé đầu, TD(0) đã đủ điều kiện. Còn thiếu: nhánh theo lô ở `L05-5-04` không có điều kiện bước học, và viết "mục tiêu TD cho mô hình đếm" (lỗi H25 đã sửa ở vòng 2, nay quay lại). `L05-5-02` không có hàng theo lô, dù mục "Số đếm" của trang nói có hai hàng. |
| `L05-5-03` chỉ số tổng $i:s_i=s$ | **Làm tốt** | "ghi một lần" vẫn giữ (đề xuất "ghi cuối lượt quét" chưa làm). |
| `L05-2-19` hỏi phạm vi bảo đảm | **Làm tốt** | "nặng hơn" là chữ khẩu ngữ và chưa nêu cơ chế (tinh chỉnh). |
| Mục 1.4 "có thể chệch" | **Làm** | Khớp `L05-3-00`. |
| `L05-2-14`, `L05-2-15` nối số lượt với số mẫu | **Làm tốt** | Dòng "Xác suất ghé dương cho vô hạn mẫu" và câu "Mọi lượt bắt đầu ở Mát" đúng mắt xích của chứng minh. Nhưng câu "lấy từ mô hình thật" chưa lên trang. Mục "Số đếm" của `L05-2-15` nói câu nối có ý này, mặt trang thì không. |
| `L05-3-02` báo hiệu quay lại $\pi_{\mathrm{deu}}$ | **Làm tốt** | Dùng câu nối thay cho tiêu đề, cũng được. |
| `L05-4-04`–`L05-4-07` tách mẫu theo mục tiêu, ghi $n(s)$ | **Một phần** | `L05-4-07` đã định nghĩa $n(s)$ qua $\bar g(s)$. Chữ ký `CỘNG-GIA-SỐ(Δ, (s, r, s′, g))` và nhãn $n$ trên H6 hoãn. |
| `L05-4-06`/`L05-4-09` khai thác thứ tự đảo | **Chưa làm** (hoãn) | Có cách làm không tốn âm tiết (mục 4.4). |
| `L05-4-11` hệ số co từ dạng trộn | **Làm tốt** | $c=\max_s[\ldots]$ có dòng thay số. Còn thiếu một mắt xích tính co. |
| `L05-1-08` tiêu đề "mốc có mô hình", câu "kéo xuống $2{,}18$" | **Chưa làm** | Dòng ba của công thức đã giảm hiểu nhầm về $2{,}18$. Vai trò có mô hình vẫn chưa rõ. |
| Ký hiệu nội dòng `L05-2-03`, `L05-2-05`, `L05-2-18`, `L05-2-20`, `L05-3-13` | **Một phần** | `L05-2-18` và `L05-3-13` đạt. `L05-2-03`, `L05-2-05`, `L05-2-20` vẫn có năm cụm. |
| `L05-3-13` gắn tên Robbins–Monro | **Chưa làm** | Khóa `L05-3-00` thay bằng "bước học giảm đủ chậm (Robbins–Monro)". Cách viết này chỉ nêu một nửa điều kiện (mục 4.3). |
| `L05-3-14` "có thể bootstrap" | **Chưa làm** | Tinh chỉnh. |
| `L05-2-02` bỏ chữ "Bước 2" | **Chưa làm** | Vẫn trái luật "không ghi Bước 1, Bước 2" (mục 6). |
| `L05-2-08` đầu bảng "lần ghé đầu, từ bảng 0" | **Chưa làm** | Tinh chỉnh. |
| `L05-2-17` phản ví dụ không chệch ≠ hội tụ | **Chưa làm** | Có chỗ đặt ở `L05-2-15` (mục 4.2). |
| Đồng bộ mục 1.5, 1.7, 1.8, 1.11, 2, 9 | **Một phần** | Chỉ mục 1.4, mục 1.5 (câu chi phí) và mục 1.9 (`L05-4-12`) đã đồng bộ (mục 7). |

---

## 4. Câu hỏi, đầu ra và liên kết từng mạch

### 4.1. Mạch 1: từ có $p$ tới chỉ có lượt

- **Câu hỏi của mạch:** khi $p$ bị che, dữ liệu nào còn lại, và cách thô nhất sai bao nhiêu?
- **Đầu ra:** bài toán; xe đua dưới $\pi_{\mathrm{deu}}$ với $\gamma=\tfrac12$; hai lượt; giá trị đúng để so sánh; mốc mô hình đếm sai $2{,}18$; ba ứng dụng.
- Trình tự `L05-1-05` → `L05-1-06` → `L05-1-07` → `L05-1-08` → `L05-1-09` → `L05-1-10` đúng thứ tự NT-RL-14. H26 tách tốt xác suất chọn hành động (½) khỏi xác suất chuyển (dấu hỏi).

**Điểm trừ: Ý đồ của mạch, Mạch dẫn dắt (`L05-1-08`).** Sinh viên dễ hiểu phép đếm cũng là một lời giải "phi mô hình", vì đầu vào chỉ gồm các lượt. Khi đó câu nối "để ước lượng trực tiếp" ở `L05-2-01` mất lý do. Cách sửa (tiêu đề không tính âm tiết):
- Tiêu đề: "Mốc có mô hình: đếm tần suất rồi giải hệ".
- Câu cuối: "Tần suất $\tfrac34$ quá cao làm nghiệm Mát thấp hơn giá trị đúng $2{,}18$." (khoảng +2 âm tiết, đo lại; trang đang 35/40).

**Điểm trừ: Trực quan hóa (`L05-1-05`), tinh chỉnh.** Trang bài toán chỉ có hai dòng "Đầu vào/Đầu ra". Có thể dùng lại khối "bài toán" của nền H25 đã vẽ (các lượt đi vào bảng giá trị trống, $p$ bị che), cắt bằng viewBox. Đây không phải hình mới, và không tăng số trang.

**Điểm trừ: Mạch dẫn dắt (`L05-1-02`), tinh chỉnh.** "thấy đủ trạng thái" có thể đọc thành "mọi trạng thái được ghé". Nên viết "trạng thái quan sát đầy đủ".

**Liên kết 1 → 2:** tốt, sau khi `L05-1-08` nói rõ vai trò.

### 4.2. Mạch 2: Monte Carlo lần ghé đầu tiên

- **Câu hỏi của mạch:** lấy mẫu nào, vì sao mẫu có kỳ vọng $v_\pi(s)$, cập nhật thế nào, cần bao nhiêu dữ liệu?
- **Đầu ra:** chạy tay được tới $(\tfrac58;-\tfrac{21}4)$; không chệch; $\sigma^2/n$; hội tụ hầu chắc chắn; 389 lượt, khoảng 3 100 bước.
- Chuỗi H9 (vì sao kỳ vọng đúng) → H1 (lấy mẫu nào) → H10 (bảng đổi thế nào) vẫn là điểm mạnh nhất của bài.

**Điểm trừ: Liên kết ví dụ–toán (`L05-2-15`, `L05-2-17`).** Hai số phân tích không có nguồn trên trang.
- `L05-2-15` (29/40): thêm vào câu nối "…; $\sigma^2$: phương sai một mẫu, tính từ mô hình thật." (+5). Sinh viên cần thấy tác tử không có số này, nó chỉ dùng để phân tích. Đồng thời sửa mục "Số đếm" cho khớp.
- `L05-2-17`: thay $1{,}29$ bằng $\tfrac{\alpha\sigma^2}{2-\alpha}\approx1{,}29$ trong cùng công thức nội dòng. Số đếm không đổi, vì một công thức nội dòng vẫn tính 1, và $\sigma^2$ đã có ở trang trước. Mục "Xử lý vòng 3" ghi "$1{,}29$ giữ ở ghi chú diễn giả", trong khi mặt trang vẫn có số này. Cần sửa một trong hai chỗ.

**Điểm trừ: Cân bằng trực giác–chứng minh, khung khái niệm (`L05-2-14`, `L05-2-15`).** "Không chệch" và "hội tụ hầu chắc chắn" là hai khái niệm mới (Định nghĩa 05.11). Hai khái niệm này chỉ có nhãn (1), (2), chưa có phi ví dụ.
- Ở `L05-2-15`, thay câu "Cần ít nhất 389 lượt…" bằng "Chỉ giữ mẫu đầu: không chệch, nhưng phương sai mãi là $\sigma^2$."
- Đưa "tức $n\ge389$" vào cuối dòng ba của công thức hiển thị. Trang còn khoảng 31/40.
- Bổ sung hàng khái niệm này vào mục 9.

**Điểm trừ: Liên kết ví dụ–toán (`L05-2-14`).** $V^{(M)}$ chưa được nhắc. Trang ở trần 50, nên không thêm chữ được. Cách sửa: viết vế (2) là $\Pr(\lim_{n\to\infty}V_n(s)=v_\pi(s))=1$. Dòng ý tưởng chứng minh đã có sẵn đúng mắt xích "xác suất ghé dương cho vô hạn mẫu", nên không cần ký hiệu mới.

**Điểm trừ: Hiểu trực quan thuật toán (`L05-2-19`), tinh chỉnh.** "lượt ghé nhiều lần nặng hơn" chưa nói vì sao điều đó gây chệch. Nên viết "C: số mẫu của một lượt đi cùng lợi tức của lượt đó." Số âm tiết gần bằng, đo lại vì trang đang 39/40.

**Liên kết 2 → 3:** rất tốt. `L05-2-18` đổi chi phí thống kê thành số bước tương tác. `L05-3-01` cho trường hợp Monte Carlo không cập nhật lần nào.

### 4.3. Mạch 3: TD(0)

- **Câu hỏi của mạch:** có cập nhật được ngay sau một chuyển không, và phải trả giá gì khi đọc bảng đang học?
- **Đầu ra:** $(\tfrac{93}{128};-\tfrac{117}{16})$; kỳ vọng mục tiêu $T_\pi V$; phương sai của mục tiêu lý tưởng; Robbins–Monro; bảng so sánh với Monte Carlo.

**Điểm trừ: Ý đồ của mạch, Cân bằng trực giác–chứng minh (`L05-3-00`, `L05-3-13`).**
- Khóa "bước học giảm đủ chậm (Robbins–Monro)" chỉ nêu điều kiện (1). Điều kiện (2) đòi bước học cũng phải giảm đủ nhanh. Nên viết "bước học có tổng vô hạn và tổng bình phương hữu hạn (Robbins–Monro)".
- Đổi tiêu đề `L05-3-13` thành "Hội tụ: TD(0) dạng bảng với bước Robbins–Monro". Tiêu đề không tính âm tiết, và nhờ đó câu ở `L05-3-14` gọi đúng tên của hai tổng trên trang trước.

**Điểm trừ: Liên kết ví dụ–toán (`L05-3-11`).** $P_\pi$ chưa có chú giải, và hai số $\tfrac34$, $\tfrac14$ trong dòng thay số không có nguồn trên trang. Trang mới ở 24/40, nên thêm chú giải "$P_\pi(s'\mid s)$: xác suất chuyển thật dưới $\pi$, chỉ để phân tích" (khoảng +12).

**Điểm trừ: Hiểu trực quan thuật toán (`L05-3-02`), tinh chỉnh.** Hình so TD với Bài 04, nhưng sinh viên cũng cần thấy TD khác Monte Carlo ở đâu. Câu "Bước học $\alpha=\tfrac12$ kéo dự báo…" lặp nhãn mũi tên đã có trên hình. Nên thay bằng "Như Monte Carlo, TD học từ mẫu; như Bài 04, TD đọc giá trị kế." Số âm tiết gần bằng.

**Điểm trừ: Hiểu trực quan thuật toán (`L05-3-14`), tinh chỉnh.** Ô "bootstrap" của TD nên viết "có thể bootstrap", để không xóa mất trường hợp $\gamma=0$ và trường hợp trạng thái kết thúc vừa học ở `L05-3-04`.

**Liên kết 3 → 4:** rất tốt (H19: cùng bảng đầu, cùng bước học, cùng bảy chuyển).

### 4.4. Mạch 4: cập nhật theo lô

- **Câu hỏi của mạch:** dùng lại tập lượt cố định thế nào để kết quả không phụ thuộc thứ tự, và quét mãi thì bảng tới đâu?
- **Đầu ra:** trung bình mẫu khi $0<\alpha n(s)<2$; ước lượng tương đương chắc chắn khi $0<\alpha n(s)\le1$; ba nghiệm so với $v_\pi$; ví dụ A–B; bài tổng hợp có lời giải.

**Điểm trừ: Hiểu trực quan thuật toán (`L05-4-12`).**
- Lời giải chỉ có "D." trên một trang 40/40. Cách sửa không tốn âm tiết: thêm nhãn "$\alpha n(\mathrm M)=2$" cạnh đường dao động của H24. Nhãn ≤ 5 âm tiết thì không tính. Sinh viên nối được ngay với dòng "$0<\alpha n(s)\le1$" của `L05-4-11`.
- Phương án A "hội tụ nhanh hơn" là cụm cụt, vì không có vế so sánh. Nên thay bằng "hội tụ về nghiệm". Đây là hiểu nhầm "TD theo lô luôn hội tụ", có nguồn ở deck nguồn tr. 28. Sửa mục 1.9 theo.

**Điểm trừ: Liên kết ví dụ–toán (`L05-4-05`, `L05-4-06`, `L05-4-08`).** $n(s)$ đổi nghĩa theo mục tiêu: $n(\mathrm M)=2$ ở `L05-4-07`, rồi bằng 4 ở `L05-4-08`. Cách sửa không tốn âm tiết: lớp `batch-samples-td.svg` ghi "$n(\mathrm M)=4$", "$n(\mathrm N)=3$", lớp `-mc` ghi "$n=2$" ở mỗi trạng thái.

**Điểm trừ: Mạch dẫn dắt, Ý đồ của mạch (`L05-4-06`, `L05-4-09`).** Thứ tự đảo vẫn chưa được kể. Sau hai lượt quét TD gần $v_\pi$ hơn ($0{,}92$ so với $0{,}27$), nhưng khi hội tụ thì Monte Carlo gần hơn ($0{,}625$ so với $-0{,}769$). Hai cách sửa không tốn chỗ:
- `L05-4-06`: thay câu cuối bằng "Sau hai lượt quét, TD ở Mát gần $v_\pi$ hơn: $0{,}92$ so với $0{,}27$." (số âm tiết gần bằng).
- `L05-4-09`: thay câu đầu bằng "Ở đây Monte Carlo lần ghé đầu gần $v_\pi$ nhất; nghiệm TD tin tần suất Mát sang Nóng $\tfrac34$, thật là $\tfrac14$." (+3, trang lên 76/80). Câu này nói luôn nguyên nhân thuộc về nghiệm nào. Bản hiện tại đặt nguyên nhân cạnh Monte Carlo nên dễ đọc ngược.

**Điểm trừ: Cân bằng trực giác–chứng minh (`L05-4-11`).** Từ dạng trộn tới $c$ còn thiếu mắt xích "$\hat T$ co với hệ số $\gamma$". Nên thay câu "Bảo đảm:" bằng "**Ý tưởng chứng minh.** $\hat T$ co hệ số $\gamma$, nên ô $s$ giữ nhiều nhất $1-\alpha n(s)(1-\gamma)$ khoảng cách tới nghiệm." Trang đang 48/50, cần đo lại. Nếu vượt, bỏ chữ "Trên hai lượt" ở đầu cột ba vì các ô đã ghi $n$.

**Điểm trừ: Mọi tên được giải thích ở lần dùng đầu (`L05-4-01`, `L05-4-02`).** "Lượt quét" theo nghĩa đọc hết tập dữ liệu xuất hiện ở `L05-4-00` và `L05-4-02` trước khi được giải nghĩa ở `L05-4-04`. Sinh viên dễ lẫn với "lượt" (một lượt chơi). Thay câu nối `L05-4-01` bằng "Chỉ có hai lượt; một lượt quét là một lần đọc hết chúng." Câu thứ hai của trang đã nói việc TD sửa bảng sau mỗi chuyển.

**Điểm trừ: Từ lý thuyết đến thuật toán (`L05-4-04`), lặp lại.** Chữ ký `CỘNG-GIA-SỐ(Δ, (s, r, s′, g))` gợi ý TD cũng cần $g$. Đổi thành `CỘNG-GIA-SỐ(Δ, mẫu)` với hai dòng "đọc $(s,r,s')$ nếu dùng TD", "đọc $(s,g)$ nếu dùng Monte Carlo". Chữ trong `<pre>` không tính, thủ tục vẫn dưới 20 dòng.

**Tinh chỉnh (`L05-4-14`).** Trong $\tfrac13(\tfrac74-\tfrac12+2)$, phần tô màu mục tiêu nên bao cả dấu trừ, vì mục tiêu là $-\tfrac12$.

**Liên kết 4 → 5:** đúng về ý (hai nghiệm phụ thuộc dữ liệu). Nhưng kế hoạch chung hứa "cả ba phương pháp chỉ đánh giá một chính sách cố định" ở `L05-4-09`, `L05-5-01`, `L05-5-03`, mà không trang nào có câu đó (mục 7).

### 4.5. Mạch 5: Tổng kết

- **Trả lời câu hỏi trung tâm (`L05-5-04`):** định tính, không lặp số ví dụ, hai nhánh đầu đủ điều kiện. Nhánh theo lô vừa thiếu điều kiện bước học, vừa viết "mục tiêu TD cho mô hình đếm". Nên sửa thành "Tập lượt cố định, $\alpha n(s)$ đủ nhỏ: theo lô; lợi tức cho trung bình mẫu, mục tiêu TD cho giá trị mô hình đếm." Để bù khoảng +6 âm tiết, rút câu dẫn của hộp thành "Chỉ có các lượt của một chính sách cố định." Câu hỏi trong hộp giữ nguyên lời ghi chú (NT11). Đo lại vì trang đang 76/80.
- **Bảng phương pháp (`L05-5-03`):** đủ cột. Giới hạn của Monte Carlo mở TD, giới hạn của TD mở theo lô. Có ba việc:
  - Ô bảo đảm theo lô chưa ghép mục tiêu với nghiệm. Nên viết "lợi tức: trung bình mẫu; TD: mô hình đếm".
  - "ghi một lần" nên đổi thành "ghi cuối lượt quét".
  - Để có chỗ (trang đang 78/80), rút câu nối thành "Hai dạng ghi bảng:" (tiết kiệm khoảng 9).
- **Bảng kết quả (`L05-5-02`):** không có hàng nào cho Mệnh đề 05.26 và 05.27, trong khi mục "Số đếm" nói có hai hàng theo lô. Trang ở 79/80, nên giữ bảng như hiện tại và sửa lời của mục "Số đếm". Điều kiện theo lô lên trang qua `L05-5-03` và `L05-5-04` như trên.
- **Câu hỏi tự kiểm tra (`L05-5-05`):** đạt. Có câu khái niệm (Markov), câu điều kiện (TD không chệch), câu vận dụng (mọi lượt bị cắt).

---

## 5. Kiểm trình tự NT-RL-14 theo mười bước

| Bước | Trang | Kết quả |
|---|---|---|
| 1. Bài toán và giới hạn của Bài 04 | `L05-1-02`, `L05-1-05` | Đạt: "Mỗi lượt quét của Bài 04 cần $p$ ở mọi trạng thái"; đầu vào và đầu ra rõ. |
| 2. Ví dụ chung | `L05-1-06`–`L05-1-08` | Đạt: xe đua, $\pi_{\mathrm{deu}}$, $\gamma=\tfrac12$, hai lượt, mốc đếm. |
| 3. Ứng dụng có nguồn | `L05-1-09`, nguồn ở `L05-5-07` | Đạt theo luật (nguồn không ghi cạnh hình). |
| 4. Tính chất | `L05-2-01`–`L05-2-05` | Đạt tốt. |
| 5. Ý tưởng và một cập nhật tính tay | `L05-2-06` ($\tfrac74\to\tfrac58$), `L05-3-02` ($0\to1$), `L05-4-02` ($7\to\tfrac78$) | Đạt. |
| 6. Listing rồi ngay sau là chạy tay hiện dần | `L05-2-10`→`L05-2-11`, `L05-2-12`; `L05-3-07`→`L05-3-08`, `L05-3-09`; `L05-4-04`→`L05-4-05`, `L05-4-06` | Đạt; dòng đổi được tô; không trang nào chen giữa. |
| 7. Cài đặt (không mã) | `L05-2-13`, `L05-3-10` | Đạt; theo lô được phép không có trang riêng. |
| 8. Đánh giá | `L05-2-14`–`L05-2-18`; `L05-3-11`–`L05-3-14`; `L05-4-07`–`L05-4-11` | Đạt; TD có đủ độ chệch, phương sai, hội tụ. Các mắt xích còn thiếu ở `L05-2-15`, `L05-4-11`. |
| 9. Cải tiến mở bằng một con số | `L05-3-01` (không cập nhật lần nào, $v_{\pi_1}=(\tfrac72;\tfrac52)$), `L05-4-01` ($1{,}36$) | Đạt. |
| 10. Câu hỏi, bài tập; bài tổng hợp có lời giải ở cuối mạch nội dung cuối | `L05-1-07`; `L05-2-19`, `L05-2-20`; `L05-3-15`, `L05-3-16`; `L05-4-12`, `L05-4-13`–`L05-4-15` | Đạt về vị trí. |

**Điểm trừ: Mạch dẫn dắt (kế hoạch chung, mục 1.5).** Bảng ánh xạ vẫn đặt hàng "9 giới hạn có số" giữa bước 4 và bước 5, như vòng trước. Người đọc kế hoạch phải tự dựng lại thứ tự thực. Nên xếp hàng theo thứ tự chạy: 1–3 (mạch 1), 4–8 (mạch 2), rồi 9 mở hai vòng cải tiến, mỗi vòng quay lại 5–8, cuối cùng là 10. Dòng "mở bằng câu 'tương tự … nhưng …'" ở mục 1.5 cũng không còn đúng: mặt trang `L05-3-02` và `L05-4-02` không có câu đó (`L05-4-02` đã thay bằng định nghĩa ở vòng 2). Danh sách trang thực tế thì đúng thứ tự.

---

## 6. Yêu cầu chung, giả thiết, ranh giới

- **Bìa** (`L05-1-01`): không có luận điểm. Đạt.
- **Khóa mạch** (`L05-2-00`–`L05-5-00`): nêu kiến thức thu được, mỗi trang ≤ 5 khóa. Riêng khóa cuối `L05-3-00` chưa đúng nghĩa (mục 4.3).
- **Khung khái niệm:** lần ghé, mục tiêu cập nhật, bootstrap, cập nhật theo lô và ước lượng tương đương chắc chắn đều có định nghĩa, ví dụ và phi ví dụ vi phạm đúng một thuộc tính. Thiếu cặp "không chệch / hội tụ hầu chắc chắn" (mục 4.2).
- **Quan hệ tổng quát–riêng:** đạt. $\alpha_n=1/n$ (`L05-2-08`), $k=1$ (`L05-2-04`), $\gamma=0$ (`L05-3-04`), $\hat T$ là $T_\pi$ trên mô hình đếm (`L05-4-08`).
- **Không ghi "Bước 1", "Bước 2"; không mã nội bộ.** Điểm trừ ở `L05-2-02`, mục Mạch dẫn dắt: câu "Bước 2 của lượt 1 không là lần ghé đầu, vì bước 0 đã ghé Mát." mở đầu đúng bằng chữ bị cấm. Nên viết "Ở lượt 1, Mát tại thời điểm 2 không là lần ghé đầu: thời điểm 0 đã ghé." Câu này không thêm ký hiệu; đo lại vì trang đang 39/40.
- **Ký hiệu nội dòng ≤ 4:** điểm trừ (Trực quan hóa) ở `L05-2-03`, `L05-2-05`, `L05-2-20`, mỗi trang có năm cụm.
  - `L05-2-03`: bỏ $G_{t_1}$, viết "Lần ghé đầu tiên chỉ lấy lợi tức sau lần ghé đầu; mọi lần ghé lấy mọi $G_{t_k}$."
  - `L05-2-05`: viết mục ba là "Cộng theo mọi thời điểm rồi chia cho xác suất có lần ghé đó."
  - `L05-2-20`: viết "Từ hai bảng bằng 0, $\alpha_n=1/n$, …".
- **Giả thiết đúng như ghi chú:**
  - Lượt kết thúc: có ở `L05-2-14` ("kết thúc hầu chắc chắn"), `L05-2-13`, `L05-5-02`.
  - Tính Markov: có ở `L05-1-02` ("MDP hữu hạn"), `L05-5-02`, `L05-4-10`.
  - Điều kiện bước học: có ở `L05-3-13`, `L05-4-07`, `L05-4-11`.
  - Mệnh đề 05.27 cần "mỗi trạng thái có mẫu": có ở `L05-4-08`.
- **Ranh giới với Bài 02–04:** đạt. $v_\pi$, Bellman, $T_\pi$, tính co và đánh giá lặp chỉ được nhắc lại (`L05-1-02`, `L05-2-06`, `L05-3-02`, `L05-3-13`, `L05-4-08`), không định nghĩa lại.
- **Không khẳng định "TD tốt hơn MC" khi thiếu điều kiện:** đạt.
  - `L05-3-09` chỉ đặt hai bảng sai số cạnh nhau.
  - `L05-4-09` nói "ở đây".
  - `L05-4-10` có giả thiết Markov và chữ "được kỳ vọng".
  - `L05-5-01` nói "còn phụ thuộc dữ liệu".

---

## 7. Đồng bộ `storyboard-chung.md` với mặt trang

**Điểm trừ: Ý đồ của mạch, Từ lý thuyết đến thuật toán (kế hoạch chung).** Các chỗ sau vẫn mô tả nội dung không có trên trang:

| Mục | Chỗ lệch | Sửa |
|---|---|---|
| 1.5 | thứ tự hàng; câu "tương tự … nhưng" | như mục 5 |
| 1.7, hàng 2 | dòng thay số ghi $3{,}882/389\approx0{,}00998$; mặt trang giải $n\ge3{,}882/0{,}01\approx388{,}2$ | ghi đúng đường tính trên trang |
| 1.8 | "cập nhật theo lô (batch updating) `L05-4-03`": thuật ngữ nằm ở `L05-4-02`. "điều kiện Robbins–Monro `L05-3-13`": tên không có trên trang đó | sửa mã trang, hoặc đổi tiêu đề `L05-3-13` như mục 4.3 |
| 1.9 | phương án A của `L05-4-12` ghi "với $\alpha=\tfrac18$", mặt trang không có; câu hỏi `L05-2-19` khác chữ trên trang | theo mục 4.4; chép đúng câu trên trang |
| 1.11 | nhãn "mô hình đếm lệch" so với H8 "tần suất có thể sai" | thống nhất theo H8 |
| 2, hàng mạch 5 | đầu ra "cần giá trị hành động để chọn hành động" không có trên trang | bỏ khỏi bảng, hoặc thêm ở `L05-5-01` câu "Cả ba phương pháp chỉ đánh giá chính sách sinh dữ liệu." (24/80, còn chỗ; không nêu tên bài sau) |
| 2, liên kết 4 → 5 | dẫn `L05-4-09`, `L05-5-03` cho ý "chỉ đánh giá chính sách cố định" | dẫn đúng trang sau khi thêm câu ở `L05-5-01` |
| 9 | liên hệ thực tế ghi "AlphaGo Zero" ở `L05-1-09`; trang ghi AlphaGo | thống nhất |
| `L05-2-15`, `L05-2-17`, `L05-4-02`, `L05-5-02` (mục "Số đếm"/"Xử lý") | mô tả câu "mô hình thật", việc đưa $1{,}29$ sang ghi chú diễn giả, câu "tương tự … nhưng", hai hàng theo lô; cả bốn đều không có trên trang | sửa lời mô tả cho khớp mặt trang |

---

## 8. Thứ tự sửa đề nghị

**Ưu tiên 1: chỗ sinh viên không tự kể lại được**
1. `L05-4-12`: nhãn $\alpha n(\mathrm M)=2$ trên H24; phương án A thành "hội tụ về nghiệm"; sửa mục 1.9.
2. `L05-5-04`, `L05-5-03`: điều kiện bước học của nhánh theo lô; "giá trị mô hình đếm"; ghép mục tiêu với nghiệm; "ghi cuối lượt quét".
3. `L05-2-15`, `L05-2-17`, `L05-3-11`: nguồn của $\sigma^2$, đường tính $\tfrac{\alpha\sigma^2}{2-\alpha}$, chú giải $P_\pi$.
4. `L05-4-05`, `L05-4-06`: nhãn $n(s)$ trên H6.

**Ưu tiên 2: mắt xích và lời dẫn**

5. `L05-4-11`: mắt xích "$\hat T$ co hệ số $\gamma$".
6. `L05-3-00`, `L05-3-13`: viết đủ hai điều kiện Robbins–Monro; gắn tên vào tiêu đề.
7. `L05-4-06`, `L05-4-09`: kể thứ tự đảo; đặt nguyên nhân cạnh đúng nghiệm.
8. `L05-1-08`: tiêu đề "Mốc có mô hình", câu $2{,}18$.
9. `L05-2-15`: phản ví dụ "chỉ giữ mẫu đầu".
10. `L05-4-01`: giải nghĩa "lượt quét".

**Ưu tiên 3: hoàn thiện**

11. `L05-2-02` (bỏ chữ "Bước 2"); `L05-2-03`, `L05-2-05`, `L05-2-20` (ký hiệu nội dòng); `L05-2-14` ($V^{(M)}$).
12. `L05-4-04` (chữ ký thủ tục); `L05-3-02`, `L05-3-14`, `L05-2-19`, `L05-1-02`, `L05-1-05`, `L05-4-14` (tinh chỉnh).
13. Đồng bộ kế hoạch chung theo mục 7.

---

## 9. Câu hỏi cho tác giả

Không điểm trừ nào trong báo cáo này chỉ sửa được bằng cách trái luật cố định. Cả bảng điểm đã tính đủ mọi điểm trừ. Còn một câu hỏi để tác giả xác nhận, không trừ điểm:

- **`L05-3-16` (lái xe về nhà).** Bài tập 05.14(a) do điều phối viên chọn dùng một ví dụ thứ hai, sinh viên phải tính tay đủ năm trạng thái. TB25 cho phép ví dụ khác chỉ còn một dòng kết quả. Luật này có áp cho trang "Bài tập: …" không có lời giải không? Nếu có, câu 05.12(c) trên lượt 3 của xe đua giữ được ví dụ chung, nhưng cần câu (a), (b) đi trước.

---

## 10. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8 (+0,5): trang mở mạch và trạm dừng cho thấy vì sao cần từng phương pháp, nhưng vai trò "có mô hình" của `L05-1-08` và điều kiện của nhánh theo lô ở `L05-5-04` chưa có trên trang. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8 (+0,5): ba thuật toán kể lại được bằng lời và khớp lượt chạy tay; còn thiếu lý do của đáp án `L05-4-12` và nghĩa của $n(s)$ theo mục tiêu ở `L05-4-08`. |
| Mạch dẫn dắt | 8,5 | Mốc 8 (+0,5): danh sách trang đúng mười bước và các chỗ chuyển có lý do; bảng ánh xạ ở mục 1.5 vẫn lệch thứ tự, và thứ tự đảo giữa `L05-4-06` và `L05-4-09` chưa được kể. |
| Trực quan hóa | 8,5 | Mốc 8 (+0,5): H9, H10, H13, H14, H17, H20 mang được lập luận chính; `L05-1-05` và `L05-2-13` vẫn chỉ có chữ, H6 và H24 còn thiếu nhãn then chốt. |
| Liên kết ví dụ–toán | 8 | Mốc 8: số hạng của các công thức trung tâm có dòng thay số, nhưng $\tfrac{9688}{1649}$, $1{,}29$, $P_\pi$ và $V^{(M)}$ chưa có nghĩa hay đường tính trên trang. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8 (+0,5): đa số kết quả đã có mắt xích chứng minh ngay trên trang kết quả; còn thiếu bước tính co ở `L05-4-11` và phản ví dụ phân biệt không chệch với hội tụ. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8 (+0,5): mỗi dòng của ba listing gắn với một tính chất đã nêu; còn chữ ký `CỘNG-GIA-SỐ` gợi sai loại mẫu, và bảng `L05-5-03` chưa ghép mục tiêu với nghiệm. |
