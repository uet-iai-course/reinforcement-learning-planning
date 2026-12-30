# Nhận xét của Codex: storyboard toàn bài "toàn bài", Bài 05 (2026-12-30)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-05/storyboard.md` tại `db89d39` cộng thay đổi chưa commit; 64 trang (L05-1-10, L05-5-04, L05-1-03, L05-2-01, L05-2-06, L05-2-10, L05-2-07, L05-2-09, L05-2-11, L05-2-14, L05-2-20, L05-3-02, L05-3-10, L05-2-15, L05-2-19, L05-3-01, L05-3-11, L05-3-16, L05-1-08, L05-4-01, L05-4-15, L05-2-05, L05-2-12, L05-2-13, L05-3-08, L05-3-09, L05-3-15, L05-4-05, L05-4-06, L05-4-12, L05-4-13, L05-1-02, L05-1-05, L05-1-04, L05-5-01, L05-5-02, L05-5-03, L05-1-06, L05-1-07, L05-1-09, L05-2-08, L05-3-03, L05-3-06, L05-4-02, L05-4-03, L05-3-07, L05-4-04, L05-4-11, L05-2-18, L05-3-14, L05-4-07, L05-2-16, L05-4-08, L05-4-10, L05-2-02, L05-2-04, L05-3-04, L05-3-13, L05-3-12, L05-1-01, L05-2-00, L05-3-00, L05-4-00, L05-5-00).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-toan-bai-2026-12-30-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,50).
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
# Nhận xét storyboard Bài 05 — Dự đoán phi mô hình, vòng 2

## 1. Kể lại như sinh viên

Phần này chỉ sử dụng nội dung **Mặt trang** và mô tả hình dự kiến trong `storyboard-cac-mach.md`, kể cả sáu hình H1–H6. Tôi chưa dùng ghi chú bài giảng, phần giải thích quyết định của người viết hay nhận xét vòng trước để bổ khuyết lời kể.

### 1.1. Ý đồ của cả bài

Ở Bài 04, em tính được giá trị của một chính sách vì biết xác suất chuyển ở mọi trạng thái. Bây giờ em chỉ có những lượt xe đua đã quan sát được, mà dựng lại mô hình từ hai lượt thì sai khá xa. Em sẽ học cách lấy trung bình kết quả của các lượt, cách sửa dự đoán ngay sau từng chuyển và cách tận dụng lại một tập dữ liệu cố định.

### 1.2. Em hiểu từng phương pháp như thế nào?

#### Đếm tần suất rồi giải hệ — `L05-1-05`–`L05-1-08`

**Ý tưởng.** Em dùng những gì đã quan sát được để dựng một mô hình thay cho mô hình thật bị che.

**Cách làm.**

1. Gom những chuyển cùng xuất phát từ một trạng thái.
2. Đếm xem chúng đi tới từng trạng thái khác bao nhiêu lần.
3. Tính phần thưởng trung bình và tần suất chuyển.
4. Dùng những con số này thay cho dữ liệu của môi trường trong phương trình Bellman rồi giải hệ.

Em làm được như vậy vì đã biết cách đánh giá chính sách khi có mô hình. Điểm khác với Bài 04 là mô hình bây giờ được suy ra từ dữ liệu.

Trên hai lượt, trong bốn lần rời Mát có ba lần sang Nóng. Tần suất này cao hơn nhiều so với xác suất thật nên giá trị tính ra sai tới 2,18 ở Mát.

**Không rút ra được từ trang chiếu — `L05-1-08`:** hình dự kiến cho thấy số đếm, tần suất và nghiệm, nhưng chưa thể hiện rõ bước tính phần thưởng trung bình và cách đưa các số đó vào từng phương trình. Đọc đến `L05-4-08` em mới nối được phép tính ở Mát.

#### Monte Carlo lần ghé đầu tiên — `L05-2-01`–`L05-2-18`

**Ý tưởng.** Mỗi lượt có ghé một trạng thái cho em một kết quả để ước lượng giá trị của trạng thái đó.

**Cách làm.**

1. Khởi tạo bảng giá trị và bảng đếm bằng không.
2. Cho xe chạy theo chính sách đang đánh giá tới khi lượt kết thúc.
3. Đi ngược từ cuối lượt để tính tổng phần thưởng còn lại sau mỗi thời điểm, có chiết khấu.
4. Đi xuôi từ đầu lượt, đánh dấu những trạng thái đã gặp.
5. Khi gặp một trạng thái lần đầu, lấy lợi tức tương ứng, tăng số mẫu và sửa trung bình của trạng thái đó.
6. Bỏ qua những lần quay lại cùng trạng thái trong lượt.
7. Sang lượt tiếp theo, giữ bảng giá trị và bảng đếm, xóa danh sách trạng thái đã gặp trong lượt trước.

Em hiểu vì sao cách này có tác dụng. Khi xe tới Mát, phần tương lai có cùng quy luật như khi bắt đầu từ Mát. Lợi tức sau lần ghé vì thế có kỳ vọng đúng bằng giá trị cần tìm. Mỗi lượt độc lập chỉ đóng góp một mẫu tại Mát nên các mẫu độc lập với nhau.

Trên hai lượt, em lấy được hai mẫu ở Mát là \(7/4\) và \(-1/2\), trung bình bằng \(5/8\). Em không phải dựng mô hình chuyển.

Khó khăn là phải chờ đến cuối lượt mới biết lợi tức. Nếu xe không bao giờ vào Quá nhiệt thì cách này không cập nhật được.

**Không rút ra được từ trang chiếu — `L05-2-15`:** em hiểu vì sao mẫu có kỳ vọng đúng, nhưng chưa thấy rõ lập luận đưa từ các mẫu độc lập tới kết luận hội tụ hầu chắc chắn.

#### Monte Carlo mọi lần ghé — `L05-2-04`, `L05-2-17`, `L05-4-09`

**Ý tưởng.** Em tận dụng cả những lần quay lại một trạng thái trong cùng lượt.

Em vẫn tính lợi tức từ cuối lượt, sau đó lấy tất cả lợi tức tại trạng thái đang xét để tính trung bình. Em bỏ thao tác kiểm tra xem trạng thái đã được ghé trong lượt hay chưa.

Cách này có nhiều mẫu hơn. Tuy nhiên, những mẫu trong cùng lượt có thể dùng chung các phần thưởng ở cuối lượt nên chúng phụ thuộc nhau.

Em đọc được rằng phương pháp vẫn hội tụ nếu số lần ghé trong một lượt có kỳ vọng hữu hạn.

**Không rút ra được từ trang chiếu — `L05-2-17`, `L05-2-19`:** vì sao từng mẫu có kỳ vọng đúng mà trung bình mọi lần ghé vẫn có thể chệch khi chỉ có hữu hạn lượt.

#### Cập nhật với bước học hằng — `L05-2-08`, `L05-2-09`, `L05-2-17`

**Ý tưởng.** Mỗi khi có mẫu mới, em kéo dự đoán cũ về phía mẫu đó một phần cố định của khoảng cách.

Em lấy mục tiêu mới, tính xem nó cao hay thấp hơn dự đoán cũ bao nhiêu, rồi sửa dự đoán theo một tỉ lệ cố định. Những mẫu mới ảnh hưởng mạnh hơn những mẫu cũ.

Khác với trung bình mẫu, bước sửa không nhỏ dần theo số mẫu đã nhận. Em hiểu vì sao bảng còn dao động khi đã học lâu.

**Không rút ra được từ trang chiếu — `L05-2-17`, hình H2:** công thức còn một phần trọng số dành cho giá trị khởi tạo, nhưng hình chia toàn bộ trọng số cho ba mẫu. Em không biết phần khởi tạo đã đi đâu và vì sao hai mẫu đầu có trọng số bằng nhau.

#### Sai phân thời gian TD(0) — `L05-3-01`–`L05-3-15`

**Ý tưởng.** Sau một chuyển, em dùng phần thưởng vừa nhận và dự đoán hiện tại ở nơi xe đi tới để thay cho phần tương lai chưa quan sát được.

**Cách làm.**

1. Khởi tạo bảng giá trị và bảng đếm.
2. Quan sát trạng thái hiện tại, chọn hành động theo chính sách.
3. Nhận phần thưởng và quan sát trạng thái kế tiếp.
4. Đọc giá trị của trạng thái kế tiếp, có chiết khấu, rồi cộng với phần thưởng vừa nhận.
5. So sánh kết quả với dự đoán ở trạng thái vừa rời.
6. Cập nhật ngay trạng thái vừa rời theo bước học đã chọn.
7. Tiếp tục cho đến khi kết thúc hoặc bị cắt lượt.

Nếu xe thực sự kết thúc thì giá trị tiếp nối bằng không. Nếu chỉ bị cắt lượt thì vẫn dùng giá trị đang học tại điểm cắt. Nếu xe tự chuyển về chính trạng thái hiện tại thì phải đọc giá trị cũ trước khi ghi.

Em hiểu cơ chế bootstrap qua hai chuyển của lượt 1. Khi từ Nóng về Mát, em đọc ô Mát vừa học. Khi từ Nóng vào Quá nhiệt, em dùng giá trị cố định bằng không.

Em cũng hiểu vì sao có thể học bằng một bảng chưa đúng. Trung bình các mục tiêu một bước đưa bảng về phía kết quả của phép đánh giá Bellman. Toán tử này có điểm bất động là bảng giá trị cần tìm.

TD cập nhật được sớm hơn Monte Carlo. Đổi lại, mục tiêu có thể chệch vì đọc một bảng còn sai. Phương sai cũng có thể lớn hơn phương sai của lợi tức nếu bảng đang học sai nhiều.

**Không rút ra được từ trang chiếu — `L05-3-02`:** tại sao mục tiêu bằng 2 lại cho giá trị Mát mới bằng 1. Đến `L05-3-08` em mới biết ví dụ dùng bước học bằng một nửa và bảng đầu bằng không.

**Không rút ra được từ trang chiếu — `L05-3-13`:** trong hai cách chọn bước học vừa dùng ở listing và chạy tay, cách nào thỏa điều kiện hội tụ được nêu trên trang này.

#### Cập nhật theo lô — `L05-4-01`–`L05-4-12`

**Ý tưởng.** Em giữ nguyên bảng trong lúc đọc toàn bộ dữ liệu, cộng các sai lệch rồi mới sửa bảng một lần.

**Cách làm.**

1. Chọn tập lượt cố định.
2. Nếu dùng TD, lấy tất cả các chuyển. Nếu dùng Monte Carlo lần ghé đầu, lấy những lợi tức đã chọn theo quy tắc này.
3. Khởi tạo bảng giá trị.
4. Khi bắt đầu một lượt quét, đặt mọi gia số bằng không.
5. Với từng mẫu, tính mục tiêu rồi cộng sai lệch vào ô tương ứng.
6. Sau khi đọc hết mẫu, cập nhật đồng thời các ô.
7. Quét lại dữ liệu cho đến khi bảng thay đổi đủ ít hoặc hết số lượt quét cho phép.

Em thấy được nguyên nhân cần cách này. TD trực tuyến cho hai kết quả khác nhau khi đảo thứ tự hai lượt, vì mẫu sau đọc bảng mà mẫu trước đã sửa. Giữ nguyên bảng trong lượt quét loại được ảnh hưởng của thứ tự cộng các mẫu.

Hai loại mục tiêu cho hai kết quả khác nhau.

- Với Monte Carlo, khi các sai lệch cộng lại bằng không thì bảng bằng trung bình các lợi tức đã chọn.
- Với TD, khi các sai lệch cộng lại bằng không thì bảng thỏa phương trình Bellman của mô hình đếm ở đầu bài.

Trên hai lượt xe đua, Monte Carlo lần ghé đầu gần giá trị thật hơn TD theo lô ở cả hai trạng thái. Trong ví dụ A–B, TD có thể tận dụng các lượt xuất phát từ B để đánh giá A.

**Không rút ra được từ trang chiếu — `L05-4-03`, `L05-4-06`:** trang định nghĩa nói mọi mục tiêu đọc cùng một bảng, còn hình Monte Carlo lại ghi không đọc bảng. Em chưa phân biệt được mục tiêu và phép tính sai lệch trong hai câu này.

**Không rút ra được từ trang chiếu — `L05-4-04`:** tên và vai trò chính xác của hai tham số dừng trong chữ ký thuật toán chưa được giới thiệu.

**Không rút ra được từ trang chiếu — `L05-4-10`:** em hiểu TD dùng được nhiều mẫu hơn ở A, nhưng chưa thấy câu kết luận giải thích vì sao trong trường hợp này có thể kỳ vọng TD chính xác hơn.

### 1.3. Em đọc các công thức chính như thế nào?

#### Giá trị, lợi tức và phương trình Bellman — `L05-1-02`, `L05-2-01`

- \(v_\pi(s)\) là giá trị cần ước lượng khi bắt đầu ở trạng thái đang xét và tiếp tục theo chính sách đã cho.
- \(G_t\) là lợi tức từ thời điểm hiện tại. Em lấy phần thưởng ngay sau thời điểm đó rồi cộng với lợi tức tương lai đã chiết khấu.
- \(\gamma\) quyết định phần tương lai được tính với trọng số bao nhiêu.
- \(T_\pi\) lấy kỳ vọng của phần thưởng và giá trị tiếp nối. Bảng giá trị đúng được giữ nguyên qua phép tính này.

Trên lượt 1, hình cho em đi ngược từ \(-10\) đến \(-3\), rồi \(-1/2\), cuối cùng là \(7/4\). Em biết chính xác mẫu ở Mát đến từ đâu.

#### Mô hình đếm — `L05-1-08`, `L05-4-08`

\[
\hat V=\hat r+\gamma\hat p\hat V.
\]

\(\hat r\) là phần thưởng trung bình. \(\hat p\) cho biết tỉ lệ đi tới từng trạng thái, dùng để lấy trung bình có trọng số của những giá trị tiếp nối. \(\hat V\) là nghiệm cần tìm.

Đến `L05-4-08`, em nhận ra số 7 là tổng phần thưởng của bốn chuyển rời Mát. Chia cho bốn được phần thưởng trung bình \(7/4\). Một lần ở lại Mát và ba lần sang Nóng cho hai trọng số \(1/4\) và \(3/4\).

**Không rút ra được từ trang chiếu — `L05-1-08`:** phép lập đầy đủ hai phương trình của hai lượt ngay tại lần đầu tiên xuất hiện nghiệm.

#### Kỳ vọng của lợi tức sau lần ghé — `L05-2-05`, `L05-2-06`

\[
\mathbb E_\pi[G_{t_k}\mid N_e(s)\ge k]=v_\pi(s).
\]

- \(N_e(s)\) đếm số lần ghé trạng thái trong một lượt.
- \(t_k\) là thời điểm ghé lần thứ \(k\).
- Điều kiện trong kỳ vọng chỉ giữ những lượt thực sự có lần ghé đó.
- Kết quả nói rằng thời điểm ghé có thể thay đổi mà kỳ vọng lợi tức sau lần ghé vẫn là giá trị cần tìm.

Trong chứng minh, biến chỉ báo giữ lại các lượt mà lần ghé thứ \(k\) xảy ra đúng vào thời điểm đang xét. Em cộng qua mọi thời điểm có thể xảy ra. Tính Markov cho phép dùng cùng một giá trị kỳ vọng ở những thời điểm đó.

Trường hợp \(k=1\) dẫn đến cách lấy mẫu của thuật toán chính.

#### Quy tắc cập nhật và trung bình mẫu — `L05-2-07`–`L05-2-10`

\[
V(s)\leftarrow V(s)+\alpha[Y-V(s)].
\]

Em lấy dự đoán cũ, tính khoảng cách có dấu đến mục tiêu, rồi đi một phần khoảng cách đó. Bước học càng lớn thì mẫu mới càng ảnh hưởng mạnh.

Ở Mát sau lượt 2, ước lượng cũ là \(7/4\), mục tiêu mới là \(-1/2\). Đi nửa khoảng cách cho kết quả \(5/8\).

Với \(g_n(s)\) là mẫu thứ \(n\) của trạng thái, chọn mục tiêu bằng mẫu đó và bước học bằng \(1/n\) cho trung bình của tất cả mẫu đã nhận.

Em hiểu được quan hệ tổng quát–riêng ở đây. Quy tắc cập nhật là công thức chung, còn cách duy trì trung bình mẫu là một lựa chọn cụ thể của mục tiêu và bước học.

#### Phương sai và hội tụ Monte Carlo — `L05-2-15`–`L05-2-17`

\[
\operatorname{Var}(V_n(s))=\frac{\sigma^2(s)}n.
\]

Phương sai của một mẫu đo mức phân tán của lợi tức. Chia cho số mẫu cho phương sai của trung bình. Độ lệch chuẩn giảm theo căn bậc hai số mẫu.

Ở Mát, phương sai một mẫu xấp xỉ 3,882. Muốn độ lệch chuẩn không quá 0,1 thì cần ít nhất 389 lượt. Em hiểu đây là phép tính để đánh giá thuật toán vì trang nói rõ phương sai được tính từ mô hình thật.

Em cũng phân biệt được \(n\) là số mẫu tại một trạng thái, còn \(M\) là số lượt đã sinh.

**Không rút ra được từ trang chiếu — `L05-2-16`:** cách tìm mômen bậc hai \(9688/1649\).

Với bước hằng,

\[
V_n=(1-\alpha)^nV_0+
\sum_{i=1}^{n}\alpha(1-\alpha)^{n-i}g_i.
\]

Số hạng đầu là ảnh hưởng còn lại của bảng khởi tạo. Trong tổng, mỗi mẫu cũ bị giảm trọng số qua những lần cập nhật sau.

**Không rút ra được từ trang chiếu — `L05-2-17`:** cách hình H2 biểu diễn đúng các số hạng này và đường tính phương sai giới hạn 1,29.

#### Mục tiêu TD và sai số TD — `L05-3-02`–`L05-3-06`

\[
\delta_t=R_{t+1}+\gamma V(S_{t+1})-V(S_t).
\]

Hai số hạng đầu tạo thành mục tiêu. Số hạng cuối là dự đoán trước khi đi. Hiệu của chúng đo mức bất ngờ sau một chuyển.

Ở chuyển từ Nóng về Mát, phần thưởng bằng 1, ô Mát vừa học bằng 1 và dự đoán ở Nóng bằng 0. Mục tiêu là \(3/2\), sai số cũng bằng \(3/2\). Sửa một nửa sai số đưa ô Nóng lên \(3/4\).

Với bảng cố định,

\[
G_t-V(S_t)=\sum_{k=t}^{T-1}\gamma^{k-t}\delta_k.
\]

Em hiểu sai số Monte Carlo nhìn hết phần còn lại của lượt. Mỗi sai số TD nhìn một chuyển, những sai số ở xa hơn được giảm trọng số. Trên bảng cố định của ví dụ, tổng bằng \(3/4\), dù sai số của chuyển đầu bằng \(-3/2\).

Em chưa được thấy trực tiếp các giá trị trung gian triệt tiêu thế nào trong phép cộng, nhưng có thể kiểm lại kết quả số.

#### Độ chệch, phương sai và hội tụ TD — `L05-3-11`–`L05-3-15`

\[
\mathbb E_\pi[\delta_t\mid S_t=s]=(T_\pi V)(s)-V(s).
\]

Vế phải là khoảng cách giữa kết quả đánh giá Bellman và dự đoán hiện tại. Hình cho thấy ở Mát, từ bảng bằng không, hai mục tiêu có thể là 1 và 2. Đích trung bình là \(3/2\), cao hơn giá trị thật \(3/34\).

Trong công thức độ chệch, em lấy sai số của các trạng thái kế tiếp, nhân với xác suất tới từng trạng thái, cộng lại và chiết khấu. Nếu bảng đã đúng thì phần sai số này bằng không.

Trong công thức phương sai, mục tiêu lý tưởng thay phần tương lai ngẫu nhiên bằng giá trị đúng của nơi tới. Phần bị trừ là phương sai còn lại của tương lai sau một bước, có tính chiết khấu. Ở Mát, phương sai giảm từ 3,88 xuống 1,35. Khi bảng sai nhiều, câu hỏi cuối mạch lại cho phương sai 16,5.

Hai điều kiện Robbins–Monro cho biết tổng các bước học phải đủ lớn để còn đi tới đích, còn tổng bình phương phải hữu hạn để kiểm soát nhiễu.

**Không rút ra được từ trang chiếu — `L05-3-12`, `L05-3-13`:** cách tính các cột phương sai lý tưởng từ xe đua và cách kiểm tra trực tiếp hai lịch bước học của thuật toán theo hai điều kiện này.

#### Gia số, hai nghiệm và điều kiện bước học theo lô — `L05-4-03`–`L05-4-12`

\[
V_{k+1}(s)=V_k(s)+\alpha\Delta_k(s),\qquad
\Delta_k(s)=\sum_{i:s_i=s}[Y_i-V_k(s)].
\]

\(k\) đếm lượt quét. \(V_k\) là bảng trước khi quét. Em gom các mẫu xuất phát từ cùng trạng thái, tính tổng sai lệch rồi dùng bước học để đổi tổng đó thành lượng sửa bảng.

Từ bảng bằng không, bốn chuyển rời Mát cho tổng sai lệch 7. Bước học \(1/8\) đưa giá trị mới lên \(7/8\).

Với Monte Carlo, em đọc được hệ số \(1-\alpha n(s)\) cho biết sau mỗi lượt quét còn bao nhiêu phần chênh lệch so với trung bình mẫu. Trên hai lượt, hệ số bằng \(3/4\).

Với TD,

\[
\Delta(s)=n(s)[(\hat TV)(s)-V(s)].
\]

Số mẫu nhân với khoảng cách từ bảng hiện tại tới kết quả Bellman của mô hình đếm cho tổng sai lệch. Khi tổng bằng không tại mọi trạng thái có mẫu, bảng thỏa phương trình của mô hình đếm.

Hai điều kiện bước học khác nhau. Monte Carlo cần tích bước học và số mẫu nằm giữa 0 và 2. TD có điều kiện đủ chặt hơn, tích này không quá 1. Ví dụ bước học quá lớn cho thấy bảng TD có thể dao động ngày càng xa nghiệm.

**Không rút ra được từ trang chiếu — `L05-4-07`, `L05-4-11`:** vì sao số mẫu lại nhân với bước học và vì sao từ đó có hệ số co \(13/16\). Em thay số kiểm tra được, nhưng chưa thấy phép biến đổi dẫn đến kết quả.

---

## 2. Nhận xét chung sau chỉnh sửa

**Nên giữ nguyên thứ tự năm mạch. Bản vòng 2 đã tiến bộ rõ ở những chỗ quan trọng nhất của câu chuyện.**

Mạch truyện hiện có bốn chuyển tiếp hợp lý.

- Từ thiếu mô hình đến khai thác trực tiếp lợi tức.
- Từ phải chờ hết lượt đến cập nhật sau một chuyển.
- Từ phụ thuộc thứ tự dữ liệu đến giữ nguyên bảng trong một lượt quét.
- Từ hai nghiệm trên cùng dữ liệu đến lựa chọn phương pháp theo điều kiện áp dụng.

Điểm mạnh nhất vẫn là việc **mô hình đếm ở đầu bài trở lại dưới dạng nghiệm TD theo lô**. Bản mới đã cho thấy phép biến đổi đại số làm nên sự trùng hợp này. Đây có thể trở thành kết quả sinh viên nhớ lâu nhất của bài.

So với vòng trước, ba cải thiện có giá trị nhất là H1 ở `L05-2-07`, H3 ở `L05-3-11` và H6 ở `L05-4-05`–`L05-4-06`. Chúng lần lượt giải thích cách chọn mẫu, hướng sửa trung bình và cách chuẩn bị dữ liệu cho hai loại mục tiêu.

Tôi đã tính lại các bảng Monte Carlo, hai thứ tự chạy TD, hai lượt quét đầu, kết quả lượt quét thứ 50 với bước học lớn và nghiệm của bài tổng hợp ba lượt. **Các kết quả số chính đều khớp với ghi chú.**

Ba việc cần sửa trước khi dựng trang là:

1. Sửa hình trọng số H2 để khớp công thức và sửa câu mô tả mục tiêu theo lô.
2. Khôi phục những giả thiết quyết định còn thiếu, nhất là ở Monte Carlo và ở lời kết luận toàn bài.
3. Làm cho bảng tổng kết diễn tả đúng phép cập nhật theo lô và bảo đảm của từng phương pháp.

Tất cả đề xuất dưới đây đều thực hiện được trong **72 trang hiện có**.

## 3. Đối chiếu với nhận xét vòng trước

### 3.1. Những đề xuất đã thực hiện tốt

- **Giới hạn của Bài 04 — `L05-1-05`.** Câu “Mỗi lượt quét của Bài 04 cần \(p\) ở mọi trạng thái” đã làm rõ điều kiện bị mất. Đầu vào, đầu ra cũng rõ hơn.
- **Ứng dụng thực tế — `L05-1-09`.** Đã phân biệt AlphaGo đánh giá chính sách cố định với TD-Gammon có thay đổi chính sách. Đây là một sửa đổi quan trọng về tính đúng.
- **Lý do lấy lần ghé đầu — `L05-2-07`, H1.** Đã thực hiện đúng trọng tâm đề xuất cũ. Hai lượt độc lập, hai mẫu được chọn và trung bình của chúng nằm trong cùng một hình.
- **Quan hệ tổng quát–riêng — `L05-2-08`, `L05-2-09`.** Miền bước học, tên mẫu thứ \(n\), trung bình \(n\) mẫu và trường hợp riêng \(1/n\) đều đã rõ hơn.
- **Điều kiện của đẳng thức sai số — `L05-3-00`, `L05-3-06`.** Đã đưa điều kiện bảng cố định vào cả khóa mạch lẫn phát biểu.
- **Hướng cập nhật TD — `L05-3-11`, H3.** Đã bổ sung đúng mắt xích lý thuyết còn thiếu ở vòng trước. Trục số phân biệt được dự đoán, mục tiêu mẫu, mục tiêu trung bình và giá trị thật.
- **Độ chệch TD — `L05-3-14`.** Đã sửa phát biểu quá mạnh thành điều kiện đủ. Hàng bước hằng cũng đã xác định trường hợp cập nhật trực tuyến.
- **Giới hạn của TD trực tuyến — `L05-4-01`, `L05-4-02`, H5.** Đã tách kết quả theo lô khỏi hình nêu vấn đề. Sinh viên có lý do tìm cách mới trước khi nhìn thấy lời giải.
- **Gom mẫu theo lô — `L05-4-04`–`L05-4-06`, H6.** Hai nhánh bảy chuyển và bốn lợi tức được phân biệt rõ. Việc tách chạy tay thành hai trang là hợp lý.
- **Mô hình đếm trở lại — `L05-4-08`.** Đã đưa phép gom bốn chuyển rời Mát lên mặt trang và chuyển điều kiện hội tụ sang `L05-4-11`.
- **Bài tổng hợp — `L05-4-13`–`L05-4-15`.** Giữ được cả hai trang lời giải và bổ sung tần suất lệch ở cả Mát lẫn Nóng.
- **Tổng kết — `L05-5-01`, `L05-5-02`, `L05-5-05`.** Đã gộp hai bảng trùng nội dung, bổ sung cầu nối và thay câu hỏi tự kiểm tra cuối bằng tình huống lượt bị cắt.
- **Thời lượng — mục 6 và các dòng “Thời lượng mạch”.** Đã sửa chênh lệch một phút của vòng trước. Tổng phân bổ chi tiết hiện bằng 120 phút.

### 3.2. Những đề xuất đã thực hiện một phần

- **`L05-1-08` — Liên kết ví dụ–toán.** Đã có chú giải \(\hat p,\hat r\), nhưng hình chưa mô tả bước tính phần thưởng trung bình như đề xuất trước.
- **`L05-2-15` — Cân bằng trực giác–chứng minh.** Đã phân biệt mẫu với lượt, bổ sung nhiều giả thiết và phản ví dụ giữ mẫu đầu. Còn thiếu cùng phân phối trạng thái đầu và lý do hội tụ.
- **`L05-2-17` — Trực quan hóa.** Đã bổ sung hình trọng số theo đề xuất, nhưng nhãn hình mới làm sai ý nghĩa công thức.
- **`L05-3-02` — Hiểu trực quan thuật toán.** Phép cập nhật đầu tiên vẫn chưa ghi đủ dữ kiện về bảng khởi tạo và bước học.
- **`L05-3-13` — Từ lý thuyết đến thuật toán.** Đã giải thích hai điều kiện Robbins–Monro, nhưng chưa nối trực tiếp với hai lịch bước học trong listing.
- **`L05-4-10` — Ý đồ của mạch.** Đã có giả thiết Markov, chuyển từ A sang B và giới hạn độ dài lượt. Còn thiếu giả thiết thưởng bằng không trên chuyển này trong câu kết luận và ý nghĩa về sai số kỳ vọng.
- **`L05-5-03`, `L05-5-04` — Từ lý thuyết đến thuật toán, Ý đồ của mạch.** Đã thêm chữ “cộng dồn” và câu trả lời có điều kiện, nhưng bảng phương pháp vẫn thiếu cột bảo đảm và giữ công thức một mẫu làm công thức chung cho cả ba hàng.

### 3.3. Những đề xuất cũ không tiếp tục tính điểm trừ

Theo các quyết định tại `storyboard-cac-mach.md`, mục 7, phần “Xử lý vòng 1”:

- Giữ `L05-3-06` trước listing TD.
- Giữ nhãn mạch ở `L05-1-04`.
- Giữ nguồn ứng dụng ở tài liệu tham khảo và ghi chú theo quy định, không đòi thêm nguồn dưới hình `L05-1-09`.
- Giữ hàng bước học hằng tại `L05-3-14`.
- Không đòi thêm một trang bài tập riêng trước bài tổng hợp của mạch 4.
- Áp dụng trần mật độ mới 40/80. Nhận xét cũ về 16 trang vượt trần 30/60 không còn hiệu lực.

Những điểm này đã được điều phối viên quyết định. Tôi không dùng chúng để hạ điểm vòng 2.

---

## 4. Câu hỏi trung tâm, đầu ra và liên kết từng mạch

### 4.1. Mạch 1 — Từ biết mô hình đến chỉ có các lượt

**Câu hỏi dẫn dắt.** Khi không còn biết xác suất chuyển, em có thể dùng thông tin nào để đánh giá chính sách đang xét?

**Đầu ra.** Một bài toán dự đoán phi mô hình, hai lượt xe đua, một mốc so sánh có mô hình và hai cách tạo mục tiêu trong thực tế.

**Đánh giá.** Mạch mở đầu đã đủ các thành phần theo yêu cầu. `L05-1-07` có câu hỏi đếm chuyển phù hợp với sinh viên mới học. `L05-1-10` đặt đúng câu hỏi trung tâm và tuân thủ NT11.

#### Điểm trừ — Ý đồ của mạch, Mạch dẫn dắt (`L05-1-05`, `L05-1-08`, `L05-2-01`)

Câu chuyện dễ để lại ấn tượng rằng Monte Carlo được chọn vì mô hình đếm đã cho một kết quả sai. Hai lượt quá ít có thể khiến cả hai cách đều sai đáng kể.

Lý do bền vững hơn để chuyển sang Monte Carlo là mỗi lượt đã chứa đại lượng có kỳ vọng đúng, nên có thể học trực tiếp mà không cần dựng rồi giải mô hình.

Nên thay câu nối ở `L05-2-01` bằng một câu gắn rõ kết quả quan sát với nhu cầu mới:

> Mô hình đếm sai 2,18 ở Mát. Mỗi lượt đã cho sẵn lợi tức để ước lượng trực tiếp.

Ở `L05-1-08`, nên nhận diện cách đếm là cách **có mô hình**. Điều này giúp sinh viên hiểu vì sao bài có tiêu đề “Dự đoán phi mô hình” vẫn mở đầu bằng một phương trình của mô hình đếm.

#### Điểm trừ — Liên kết ví dụ–toán (`L05-1-08`, `L05-4-08`)

Nên sửa hình đếm hiện có thành ba vùng nối từ trái sang phải.

- Bốn chuyển rời Mát có phần thưởng \(2,2,1,2\), ba chuyển rời Nóng có phần thưởng \(1,-10,-10\).
- Hai hàng kết quả ghi phần thưởng trung bình \(7/4\), \(-19/3\) và tần suất tương ứng.
- Hai nghiệm đặt cạnh giá trị thật, tô khoảng sai 2,18 ở Mát.

Đến `L05-4-08`, dùng lại đúng màu và bố trí của hàng Mát. Sinh viên sẽ nhận ra các hệ số của phương trình vừa xuất hiện ở đầu bài.

#### Điểm trừ — Ý đồ của mạch (`L05-1-09`, `L05-1-02`)

AlphaGo và TD-Gammon đã được phân biệt tốt. Lunar Lander vẫn cần một dấu hiệu cho biết đây là bài thực hành có giới hạn riêng.

Theo Tình huống 05.1 của ghi chú, các ô gộp quan sát trong Lunar Lander không có tính Markov. Có thể thay nhãn hàng cuối hình thành “Lunar Lander, ô gộp” và dùng một chú thích ngắn “Ô gộp mất tính Markov”.

Đây là liên hệ thực tế đáng giá cho giả thiết sẽ được dùng ở `L05-2-06`.

### 4.2. Mạch 2 — Từ lợi tức quan sát được đến Monte Carlo

**Câu hỏi dẫn dắt.** Khi một lượt ghé cùng trạng thái nhiều lần, em nên lấy những mẫu nào và vì sao trung bình của chúng có thể tin cậy?

**Đầu ra.** Thuật toán Monte Carlo lần ghé đầu, hai bảng sau chạy tay, bảo đảm thống kê, số lượt cần thiết và chi phí chờ.

**Đánh giá.** Đây vẫn là mạch có trình tự hoàn chỉnh nhất. H1 đã giải quyết được phần lớn điểm yếu của vòng trước. Sinh viên thấy lý do của thao tác đánh dấu trạng thái đã ghé trong listing.

#### Điểm trừ ưu tiên cao — Trực quan hóa, Liên kết ví dụ–toán (`L05-2-17`, H2)

H2 hiện ghi ba đoạn:

- Mẫu 1 có trọng số \(1/4\).
- Mẫu 2 có trọng số \(1/4\).
- Mẫu 3 có trọng số \(1/2\).

Với công thức trên trang, bước học \(1/2\) và ba mẫu, kết quả thực sự là

\[
V_3=\tfrac18V_0+\tfrac18g_1+\tfrac14g_2+\tfrac12g_3.
\]

Trong khi đó, ba độ dài mà người viết chọn lại **đúng cho hai mẫu và giá trị khởi tạo**:

\[
V_2=\tfrac14V_0+\tfrac14g_1+\tfrac12g_2.
\]

Cách sửa tốt nhất là giữ nguyên hình ba đoạn, đổi nhãn thành:

- “Khởi tạo” — \(1/4\).
- “Lượt 1” — \(1/4\).
- “Lượt 2” — \(1/2\).

Tô đoạn lượt 2, gạch chéo nhẹ đoạn khởi tạo. Sửa đồng thời mô tả H2 và văn bản thay thế của hình.

Dùng chính số ở Mát, sinh viên kiểm được

\[
\tfrac14\cdot0+\tfrac14\cdot\tfrac74+
\tfrac12\cdot(-\tfrac12)=\tfrac3{16}.
\]

Kết quả này khớp bảng `L05-2-09`. Hình cũng giải thích được vì sao kỳ vọng sau hai lượt ở `L05-2-19` chỉ bằng \(18/17\).

Một lần sửa hình giải quyết được ba chỗ đang tách rời nhau.

#### Điểm trừ — Cân bằng trực giác–chứng minh (`L05-2-15`–`L05-2-17`)

Định lý 05.12 trong ghi chú yêu cầu các lượt độc lập, cùng phân phối trạng thái đầu, kết thúc hầu chắc chắn và có xác suất ghé trạng thái đang xét dương.

Mặt trang hiện còn thiếu điều kiện cùng phân phối trạng thái đầu. Quan trọng hơn, trang đưa ba kết luận liên tiếp mà chưa cho sinh viên thấy đường suy luận dẫn tới hội tụ.

Nên tổ chức lại `L05-2-15` theo ba ý:

- Mỗi lượt có ghé trạng thái đang xét đóng góp một mẫu độc lập, cùng phân phối.
- Số mẫu tăng vô hạn vì xác suất ghé dương.
- Luật mạnh số lớn đưa trung bình mẫu về kỳ vọng.

Giữ hai dòng công thức hiện có. Chuyển câu phản ví dụ giữ mẫu đầu sang phần giải thích đáp án `L05-2-19`, hoặc rút chú giải tiếng Anh để lấy chỗ cho ý tưởng chứng minh.

Ở `L05-2-16`, nên ghi rõ \(9688/1649\) là kết quả giải hệ mômen bậc hai trong Ví dụ 05.7. Không cần triển khai hệ đó trên deck. Chỉ cần sinh viên biết con số này được tính độc lập từ mô hình thật.

Ở `L05-2-17`, hai kết quả về mọi lần ghé và bước hằng thuộc hai lựa chọn khác nhau. Nên chuyển câu giải thích các mẫu chung phần đuôi về `L05-2-04`, nơi đang có bảng thể hiện chính những mẫu đó. Phần dung lượng tiết kiệm được dành cho việc chỉ rõ phương sai giới hạn 1,29 xét trên các mẫu độc lập của lần ghé đầu.

#### Điểm trừ — Hiểu trực quan thuật toán (`L05-2-08`, `L05-2-10`)

Phần “Số đếm” của `L05-2-08` nói mục tiêu đã được giải thích là một số tính từ dữ liệu. Trong **Mặt trang**, chú giải hiện chỉ ghi “mục tiêu (update target)”.

Nên sửa chú giải thành:

> (3) mục tiêu, số tính từ dữ liệu

Giữ tên tiếng Anh ở lần giới thiệu và rút phần lặp “Định nghĩa. Quy tắc cập nhật” nếu cần.

Tại `L05-2-10`, cần giữ chính xác phạm vi của phi ví dụ. Phần thưởng đầu tiên không phải mục tiêu Monte Carlo **trên lượt đang xét** vì bỏ phần tương lai. Bản thân một phần thưởng vẫn có thể là mục tiêu cập nhật hợp lệ trong trường hợp khác.

#### Điểm trừ — Liên kết ví dụ–toán (`L05-2-19`)

Câu hỏi hiện hỏi cấu hình không chệch “ở mọi số lượt”, chưa chỉ rõ trạng thái đang xét.

Định lý không chệch phát biểu theo số mẫu \(n\ge1\) tại một trạng thái. Nếu một trạng thái chưa được ghé, bảng vẫn giữ giá trị khởi tạo.

Nên sửa thành:

> Tại Mát, từ bảng bằng không, cấu hình nào không chệch sau mọi số lượt dương?

Vì mọi lượt xe đua đều bắt đầu ở Mát, câu hỏi này khớp với cả định lý và phép tính trong lời giải.

**Liên kết sang mạch 3.** `L05-2-18` và `L05-3-01` tạo thành một cặp chuyển mạch rất tốt. Một trang cho thấy độ dài lượt trung bình tám bước, trang sau cho thấy thời điểm cập nhật trên lượt cụ thể và trường hợp không kết thúc. Nên giữ nguyên cấu trúc này.

### 4.3. Mạch 3 — Từ chờ hết lượt đến học sau mỗi chuyển

**Câu hỏi dẫn dắt.** Có thể sửa dự đoán trước khi quan sát hết tương lai không, và việc dùng dự đoán để tạo mục tiêu phải trả giá gì?

**Đầu ra.** TD(0), hai lượt chạy tay, bootstrap, độ chệch, phương sai, bảo đảm hội tụ và giới hạn về thứ tự cập nhật.

**Đánh giá.** Bản mới giải thích được cơ chế học của TD tốt hơn đáng kể. H3 là thay đổi có giá trị nhất về mặt lý thuyết trong toàn bộ vòng sửa.

#### Điểm trừ — Hiểu trực quan thuật toán, Liên kết ví dụ–toán (`L05-3-02`, `L05-3-03`, `L05-3-08`)

Đề xuất của vòng trước về dữ kiện cho cập nhật đầu tiên chưa được thực hiện trên mặt trang.

Ở khung phải của hình `L05-3-02`, nên đặt ngay bên cạnh chuyển Mát → Nóng:

- Bảng đầu \((0;0)\).
- Bước học \(1/2\).
- Phần thưởng 2.
- Mũi tên trên trục nhỏ từ 0 đến mục tiêu 2, đánh dấu giá trị mới 1 ở giữa.

Giữ màu riêng cho phần thưởng, mục tiêu và giá trị mới theo quy ước chung.

Như vậy sinh viên hiểu ngay phép sửa đầu tiên và có thể đọc tiếp phép sửa thứ hai ở `L05-3-03`. Cần phân biệt rõ hai số \(1/2\) đang làm hai việc khác nhau, một số là hệ số chiết khấu, số kia là bước học.

#### Điểm trừ — Mạch dẫn dắt (`L05-3-06`, `L05-3-07`)

Tôi giữ vị trí `L05-3-06` theo quyết định điều phối viên. Chỗ cần chỉnh là tín hiệu chuyển giữa hai chế độ của bảng.

Trang này xét bảng cố định \((1;-5)\) để cộng các sai số. Ngay sau đó, thuật toán cập nhật bảng sau từng chuyển.

Có thể thay câu mở đầu của `L05-3-07` bằng:

> TD(0) ghi ngay sau mỗi chuyển. Những chuyển sau đọc bảng vừa cập nhật.

Ở `L05-3-06`, tô những cặp giá trị trung gian triệt tiêu trong tổng bằng cùng một kiểu gạch dưới. Việc này giải thích được đẳng thức mà không cần thêm trang chứng minh.

Điểm trừ nằm ở chỗ chuyển chế độ chưa được đánh dấu đủ rõ, không nằm ở vị trí trang đã chốt.

#### Điểm trừ — Cân bằng trực giác–chứng minh (`L05-3-11`–`L05-3-13`)

H3 hiện đã trình bày trực quan đích trung bình của mục tiêu TD. Cần bảo đảm khi dựng, mũi tên đậm tới \(3/2\) được hiểu là **hướng về đích trung bình**, tránh để sinh viên hiểu đây là độ dài của một cập nhật với bước học \(1/2\).

Ở `L05-3-12`, nên thay câu nối hiện tại bằng ý tưởng của chứng minh Định lý 05.21:

> Biết chuyển đầu tiên, kỳ vọng của lợi tức là mục tiêu một bước lý tưởng.

Trên hình hai cặp cột, tô riêng khoảng chênh giữa hai cột và ghi “phương sai phần tương lai”. Ở Mát, khoảng chênh xấp xỉ 2,53. Ở Nóng, khoảng chênh xấp xỉ 2,05.

Sinh viên sẽ hiểu nguồn gốc số hạng bị trừ trong công thức phương sai toàn phần.

Ở `L05-3-13`, nên đặt ngay dưới hai điều kiện bước học một dòng so sánh ngắn:

> Bước \(1/n\) thỏa cả hai điều kiện. Bước hằng không thỏa điều kiện thứ hai.

Để giữ trần 50, rút câu nhắc lại thành “\(T_\pi\) co về điểm bất động \(v_\pi\)” và rút chú giải của hai tổng.

Điều kiện mọi trạng thái được cập nhật vô hạn lần phải được hiểu là xảy ra hầu chắc chắn. Nên ghi rõ điều này trong dòng giả thiết theo Định lý 05.23.

#### Điểm trừ — Ý đồ của mạch, Liên kết ví dụ–toán (`L05-3-09`, `L05-3-14`, `L05-3-15`)

`L05-3-09` đã ghi bước học Monte Carlo ở dòng so sánh. Tuy nhiên, TD chạy với bước hằng và Monte Carlo chạy với bước giảm dần. Hai bảng khác nhau theo cả mục tiêu lẫn lịch bước học.

Nên ghi hai cấu hình đặt cạnh nhau ngay tại kết quả cuối lượt 2. Tên hai hàng có thể là “TD, bước hằng \(1/2\)” và “Monte Carlo, bước \(1/n\)”.

Tại `L05-3-14`, ô phương sai của TD hiện chỉ ghi “một bước”. Nên thay bằng “thấp hơn khi lý tưởng” hoặc diễn đạt chính xác hơn bằng bất đẳng thức không lớn hơn trong trường hợp lý tưởng.

`L05-3-15` là câu hỏi phản chứng tốt. Đáp án 16,5 xử lý trực tiếp ngộ nhận TD luôn có phương sai nhỏ hơn Monte Carlo.

Có thể làm lời giải dễ kiểm hơn bằng cách thay dòng chỉ liệt kê xác suất bằng một dòng tính:

\[
\mathbb E[Y]=-1,\qquad
\operatorname{Var}(Y)=17{,}5-(-1)^2=16{,}5.
\]

Giữ ba giá trị và xác suất trong hình hoặc chú giải ngắn. Không cần thêm ví dụ.

**Liên kết sang mạch 4.** Con số 1,36 ở `L05-4-01` hiện đã có câu giải thích nguyên nhân. Đây là đoạn nối thành công. Nên gắn lại nhãn bước hằng \(1/2\) vào hai hàng đầu của hình H5 để sinh viên biết phép đảo thứ tự đang dùng cùng một cấu hình.

### 4.4. Mạch 4 — Từ dữ liệu cố định đến hai loại nghiệm

**Câu hỏi dẫn dắt.** Khi không thu thêm dữ liệu, em có thể dùng lại các lượt thế nào để thứ tự không chi phối kết quả và bảng sẽ tiến tới đâu?

**Đầu ra.** Thuật toán cập nhật theo lô, hai loại điểm bất động, điều kiện bước học, so sánh có điều kiện và bài tổng hợp.

**Đánh giá.** Đây là mạch tiến bộ nhiều nhất về trình bày. H5 tạo nhu cầu, H6 giải thích cách chuẩn bị mẫu, còn `L05-4-08` khép lại vấn đề đã đặt ra từ `L05-1-08`.

#### Điểm trừ ưu tiên cao — Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán (`L05-4-02`–`L05-4-06`)

Câu ở `L05-4-03`:

> Mọi mục tiêu trong lượt quét đọc cùng một bảng.

không đúng cho mục tiêu Monte Carlo. Chính H6 ở `L05-4-06` lại ghi đúng rằng mục tiêu Monte Carlo không đọc bảng.

Đại lượng chung của hai phương pháp là **sai lệch được tính bằng cùng bảng đầu lượt quét**.

Đề nghị sửa đồng thời:

- `L05-4-02` đổi “sau khi đã cộng mọi mẫu” thành “sau khi cộng đủ các sai lệch”.
- `L05-4-03` đổi chú giải (2) thành “mục tiêu của mẫu”.
- `L05-4-03` đổi dòng trực quan thành “Mọi sai lệch đều dùng bảng đầu lượt quét.”
- `L05-4-06` giữ nhãn “mục tiêu không đọc bảng”, bổ sung một mũi tên từ bảng đầu lượt quét tới phép trừ để tính sai lệch.

Hình H6 sau sửa nên có ba vị trí cố định. Bên trái là dữ liệu, giữa là mục tiêu, bên phải là sai lệch được cộng vào từng ô. Chỉ nhánh TD có thêm mũi tên từ bảng tới mục tiêu. Cả hai nhánh đều có mũi tên từ bảng tới phép trừ.

Đây là cách thể hiện trực quan nhất sự khác nhau giữa hai nghiệm.

#### Điểm trừ — Từ lý thuyết đến thuật toán (`L05-4-04`, `L05-4-05`, `L05-4-06`)

Listing có ngưỡng \(\eta\) và ngân sách \(K\), nhưng phần đầu vào chưa giải thích chúng. Hai trang chạy tay dừng sau hai lượt quét mà không ghi đây là ngân sách minh họa.

Có thể thêm chú thích ngay trên dòng kiểm dừng của listing:

> \(\eta\) là ngưỡng đổi bảng, \(K\) là số lượt quét tối đa.

Khối mã giả hiện còn đủ dòng theo giới hạn hai cột.

Đối với hàm `CỘNG-GIA-SỐ`, nên phân biệt rõ mẫu chuyển của TD với mẫu lợi tức của Monte Carlo. Chữ ký bốn thành phần hiện khiến người đọc có thể nghĩ TD cũng phải tính sẵn lợi tức.

Tại `L05-4-06`, nên ghi lại \(\alpha=1/8\) và bảng đầu bằng không trong câu mở đầu. Người đọc cần biết nhánh Monte Carlo bắt đầu lại từ bảng đầu, thay vì tiếp tục bảng vừa chạy xong ở trang TD.

#### Điểm trừ — Liên kết ví dụ–toán, Cân bằng trực giác–chứng minh (`L05-4-07`, `L05-4-08`, `L05-4-11`)

Mạch này còn thiếu một phép biến đổi ngắn có khả năng giải thích cả nghiệm lẫn điều kiện bước học.

Với Monte Carlo, trước công thức hội tụ hiện tại ở `L05-4-07`, nên đặt:

\[
\Delta(s)=n(s)[\bar g(s)-V_k(s)].
\]

Từ đó, sinh viên thấy ngay tại sao bước học trong một lượt quét có tác dụng như bước \(\alpha n(s)\) hướng tới trung bình mẫu.

Với TD, `L05-4-08` đã có phép gom tương ứng. Cần thêm điều kiện mọi trạng thái được xét đều có mẫu. Nếu không có mẫu thì gia số tại ô đó luôn bằng không, không thể suy ra ô này đã thỏa phương trình đánh giá.

Có thể sửa phát biểu thành:

> Khi mỗi trạng thái có mẫu, gia số bằng không đúng khi bảng thỏa phương trình của mô hình đếm.

Ở `L05-4-11`, dưới bảng điều kiện nên cho thấy phép quét TD là phép trộn hai bảng:

\[
V_{k+1}(s)=
[1-\alpha n(s)]V_k(s)+
\alpha n(s)(\hat TV_k)(s).
\]

Khi trọng số nằm trong miền đã nêu, bảng được kéo về phía kết quả của toán tử co. Đây là lời giải thích cho điều kiện đủ, đồng thời nhắc lại được kiến thức Bài 04.

Hệ số \(13/16\) có thể giữ dưới dạng kết quả thay số, không cần thêm một trang chứng minh.

#### Điểm trừ — Ý đồ của mạch (`L05-4-07`–`L05-4-10`)

Ba vấn đề cần làm rõ.

**Thứ nhất, hai loại nghiệm và ba hàng kết quả.** `L05-4-00` nói hai nghiệm, `L05-4-09` trình bày ba nghiệm. Điều này đúng về toán vì Monte Carlo có hai quy tắc lấy mẫu, nhưng tiêu đề hiện chưa nói rõ quan hệ phân loại.

Nên thay câu nối `L05-4-09` bằng:

> Hai quy tắc lấy mẫu Monte Carlo và mục tiêu TD cho ba nghiệm trên cùng dữ liệu.

**Thứ hai, ý nghĩa của tên “ước lượng tương đương chắc chắn”.** `L05-4-08` đã đưa tên lên mặt trang nhưng còn thiếu giải thích bằng lời.

Có thể thay câu cuối bằng:

> Ước lượng tương đương chắc chắn coi mô hình đếm là mô hình đúng.

Giữ nghiệm số ngay cạnh phương trình hoặc trong hình tái sử dụng từ `L05-1-08`.

**Thứ ba, ý nghĩa của ví dụ ngược A–B.** `L05-4-10` hiện mới kết luận TD dùng được cả tám lượt.

Đề nghị giữ nguyên hình kết quả và viết câu kết luận có điều kiện:

> Nếu A luôn sang B với thưởng 0 và quá trình là Markov, TD dùng tám lượt nên được kỳ vọng có sai số nhỏ hơn.

Rút câu dẫn về độ dài lượt để giữ trần 40. Hình cần ghi rõ thưởng 0 trên cạnh A → B.

Không khẳng định \(3/4\) là giá trị thật đã biết. Trong ví dụ này, ưu thế được kỳ vọng dựa vào cấu trúc quá trình và số mẫu sử dụng.

#### Điểm trừ — Mạch dẫn dắt (`L05-4-11`, `L05-4-12`, `L05-4-13`)

`L05-4-12` đã thay bằng kết quả sau 50 lượt quét, đúng đề xuất vòng trước. Tuy nhiên, hai điểm đầu và cuối vẫn chưa trực quan bằng một đoạn dao động ngắn.

Nên giữ kết quả cuối và thay hai vector rời bằng một hình nhỏ biểu diễn giá trị Mát qua ba lượt quét 48, 49, 50. Tôi tính lại được các giá trị xấp xỉ \(-162{,}9\), \(173{,}7\), \(-188{,}4\). Đường ngang đánh dấu nghiệm \(-0{,}769\).

Hình cho thấy đồng thời hiện tượng đổi phía quanh nghiệm và biên độ tăng. Đây là minh họa trên cùng dữ liệu hai lượt.

Ở `L05-4-13`, câu (c) của bài tổng hợp trong ghi chú còn yêu cầu giải thích độ lệch mô hình đếm. Nên khôi phục đầy đủ yêu cầu:

> So sánh hai nghiệm với \(v_\pi\) và giải thích độ lệch của mô hình đếm.

Hai trang lời giải hiện tại đã có đủ dữ liệu để trả lời. Giữ nguyên vị trí cuối mạch.

### 4.5. Mạch 5 — Từ kết quả riêng đến quyết định chọn phương pháp

**Câu hỏi cần trả lời.** Với dữ liệu đang có và thời điểm cần cập nhật, em chọn phương pháp nào và được bảo đảm điều gì?

**Đầu ra.** Sơ đồ toàn bài, các điều kiện hội tụ, bảng phương pháp, câu trả lời trung tâm và câu hỏi tự kiểm tra.

**Đánh giá.** Việc gộp hai bảng kết quả là đúng. Câu nối ở `L05-5-01` đã giúp sinh viên rời bài tập ba lượt và trở về vấn đề chung. Mạch giữ được tính định tính, không lặp lại số của xe đua.

#### Điểm trừ ưu tiên cao — Từ lý thuyết đến thuật toán (`L05-5-03`)

Đây là đề xuất lớn của vòng trước chưa được xử lý đầy đủ.

Trang vẫn dùng công thức

\[
V(s)\leftarrow V(s)+\alpha[Y-V(s)]
\]

để giới thiệu chung cả ba phương pháp. Công thức này diễn tả cập nhật một mẫu. Ở phương pháp theo lô, lượng nhân với bước học là tổng các sai lệch.

Chỉ thêm chữ “cộng dồn” vào ô mục tiêu chưa giải quyết được sự khác biệt.

Nên thay câu dẫn bằng:

> Mỗi lần ghi bảng, phương pháp sửa một sai lệch hoặc tổng sai lệch của cả lô.

Bảng nên có năm cột gồm tên phương pháp, quy tắc cập nhật, dữ liệu dùng, bảo đảm và giới hạn.

Nội dung từng hàng có thể rút thành:

- **Monte Carlo lần ghé đầu.** Sửa theo lợi tức, dùng lượt kết thúc, trung bình mẫu không chệch dưới giả thiết đã nêu, phải chờ hết lượt.
- **TD(0).** Sửa theo sai số một bước, dùng từng chuyển, hội tụ với đủ cập nhật và bước học thích hợp, phụ thuộc thứ tự.
- **Theo lô.** Sửa theo tổng sai lệch, dùng dữ liệu cố định, hội tụ về trung bình mẫu hoặc nghiệm mô hình đếm với bước phù hợp, phải lưu dữ liệu.

Có thể ghép điều kiện dừng ngắn vào cột dữ liệu hoặc quy tắc nếu cần giữ khuôn của học phần. Điều kiện chi tiết đã có trong listing và bảng `L05-5-02`.

#### Điểm trừ — Ý đồ của mạch, Cân bằng trực giác–chứng minh (`L05-5-01`, `L05-5-02`, `L05-5-04`)

Câu trả lời trung tâm đã có điều kiện, nhưng còn một số giả thiết mang tính quyết định:

- Monte Carlo cần trạng thái có khả năng được ghé và cần phân biệt lượt hoàn chỉnh với lượt bị cắt.
- TD cần mọi trạng thái được cập nhật vô hạn lần.
- Theo lô cần có mẫu tại những trạng thái được đánh giá và bước học phù hợp với số mẫu.

Ở `L05-5-02`, nên sửa hàng lần ghé đầu để có xác suất ghé dương. Hàng lợi tức sau lần ghé thứ \(k\) cần chỉ rõ biến cố điều kiện có xác suất dương.

Ở `L05-5-04`, có thể rút gọn ba dòng trả lời như sau, giữ nguyên hộp câu hỏi:

> - Lượt độc lập, kết thúc và có ghé trạng thái cho phép lấy trung bình lợi tức lần ghé đầu.
> - TD(0) học từng chuyển, cần đủ lần cập nhật và bước Robbins–Monro.
> - Với dữ liệu cố định, bước học thích hợp cho nghiệm theo từng loại mục tiêu.

Cần đo lại khi dựng vì trang hiện ở mức 73/80.

#### Câu hỏi tự kiểm tra — `L05-5-05`

Đã đạt tốt yêu cầu có câu khái niệm và câu vận dụng. Câu về các lượt bị cắt buộc sinh viên dùng cả giả thiết kết thúc, cách xử lý giá trị tiếp nối và điều kiện hội tụ.

Câu thứ hai “Khi nào mục tiêu TD không chệch?” có thể khiến sinh viên hiểu rằng phải tìm điều kiện cần và đủ. Nên sửa thành:

> Nêu một điều kiện đủ để mục tiêu TD không chệch.

Cách hỏi này khớp với sửa đổi ở `L05-3-14`.

---

## 5. Kiểm trình tự NT-RL-14 theo mười bước

Đánh giá theo **một bài toán dự đoán phi mô hình**, một thuật toán chính và hai mạch cải tiến.

### 1. Bài toán — Đạt

`L05-1-05` nêu giới hạn của Bài 04, chính sách cố định, dữ liệu sinh theo chính sách đó, thiếu hàm động lực và bảng cần tìm.

Cần đồng bộ giả thiết môi trường không đổi với `L05-1-02`. Đây là vấn đề đặc tả, không phải lỗi đảo trình tự.

### 2. Ví dụ — Đạt

`L05-1-06`–`L05-1-08` dùng đúng xe đua, chính sách chọn đều, \(\gamma=1/2\) và hai lượt quan sát.

Lượt 3 được dùng để luyện tập và tổng hợp trên chính ví dụ chung. Chính sách không kết thúc ở `L05-3-01` đóng vai trò phản chứng giới hạn của Monte Carlo.

### 3. Ứng dụng thực tế có nguồn — Đạt

`L05-1-09` có AlphaGo và TD-Gammon. `L05-5-07` có nguồn tương ứng của Silver và cộng sự, Tesauro, Sutton và Barto.

Đã đứng đúng sau ví dụ và trước phần tính chất. Không yêu cầu đặt thêm nguồn cạnh hình.

### 4. Tính chất của bài toán — Đạt

`L05-2-01`–`L05-2-06` đi từ thời điểm cố định tới thời điểm ghé ngẫu nhiên, rồi dùng tính Markov để xác lập kỳ vọng của lợi tức.

Đây là tính chất thực sự sinh ra thuật toán Monte Carlo.

### 5. Ý tưởng và một cập nhật tính tay — Đạt với Monte Carlo, còn thiếu dữ kiện ở TD

`L05-2-07`–`L05-2-10` đã có cách chọn mẫu, cập nhật cụ thể và quan hệ tổng quát–riêng.

`L05-4-02`, `L05-4-03` có phép cập nhật tính tay đầy đủ.

**Điểm trừ — Mạch dẫn dắt (`L05-3-02`).** Cập nhật đầu tiên của TD cho kết quả trước khi cho đủ dữ kiện tính kết quả. Bổ sung bảng đầu và bước học trực tiếp trên hình.

### 6. Listing và chạy tay hiện dần — Đạt

Ba chuỗi đều đặt đúng thứ tự:

- `L05-2-11` → `L05-2-12`, `L05-2-13`.
- `L05-3-07` → `L05-3-08`, `L05-3-09`.
- `L05-4-04` → `L05-4-05`, `L05-4-06`.

Các listing có thủ tục con mang tên, các cải tiến đã chỉ định dòng thay đổi, các bảng chạy tay hiện dần và tô ô đổi.

Riêng `L05-4-04` cần giải thích tham số dừng và làm rõ loại mẫu như đã nêu.

### 7. Cài đặt — Đạt

`L05-2-14` nêu tính ngược, nhớ trạng thái đã ghé, lưu bảng và xử lý lượt bị cắt.

`L05-3-10` nêu đủ ba tình huống quan trọng gồm kết thúc, tự chuyển và cắt lượt.

Không yêu cầu trang cài đặt riêng cho cập nhật theo lô vì đây là vòng rút gọn.

### 8. Đánh giá — Đạt phần lớn

`L05-2-15`–`L05-2-18` có không chệch, hội tụ, phương sai, số lượt và chi phí.

`L05-3-11`–`L05-3-14` có đánh giá riêng về độ chệch, phương sai, hội tụ và bộ nhớ.

`L05-4-07`–`L05-4-11` phân biệt hai điểm bất động và điều kiện bước học.

**Điểm trừ — Mạch dẫn dắt (`L05-2-15`, `L05-3-13`, `L05-4-07`).** Một số điều kiện và kết luận xuất hiện trước khi sinh viên thấy lý do từ phép cập nhật. Ba phép nối cần bổ sung lần lượt là luật mạnh số lớn, lịch \(1/n\) thỏa Robbins–Monro và gia số Monte Carlo bằng số mẫu nhân độ lệch tới trung bình.

Chi phí theo lô hiện chỉ được thể hiện qua giới hạn lưu dữ liệu ở tổng kết. Có thể thay một dòng lặp ở `L05-4-11` bằng “Mỗi lượt quét đọc toàn bộ tập mẫu một lần.” Điều này đủ cho vòng rút gọn.

### 9. Cải tiến — Đạt về cấu trúc

TD(0) mở bằng bốn bước chờ của lượt 1 và trường hợp không kết thúc tại `L05-3-01`.

Cập nhật theo lô mở bằng độ lệch 1,36 ở `L05-4-01`. Kết quả cải tiến được chuyển sang trang ý tưởng đúng như đề xuất trước.

Hai mạch đều có ý tưởng, dòng đổi, chạy tay và kết quả. Không cần bắt chúng đi lại toàn bộ vòng của thuật toán chính.

**Điểm trừ — Mạch dẫn dắt (`L05-3-06`, `L05-3-07`).** Cần đánh dấu rõ việc chuyển từ bảng cố định trong đẳng thức phân tích sang bảng thay đổi trong thuật toán.

### 10. Câu hỏi và bài tập — Đạt

- Mạch 1 có `L05-1-07`, lời giải ở `L05-1-08`.
- Mạch 2 có `L05-2-19`, đề luyện tập ở `L05-2-20`.
- Mạch 3 có `L05-3-15`, đề luyện tập ở `L05-3-16`.
- Mạch 4 có `L05-4-12`, bài tổng hợp ở `L05-4-13` và hai trang “Lời giải:” ở `L05-4-14`, `L05-4-15`.
- Mạch Tổng kết có câu tự kiểm tra tại `L05-5-05`.

Vị trí bài tổng hợp đúng yêu cầu. Tôi đã đối chiếu đề với Bài tập 05.6 trong `ghi-chu.md`. Riêng nội dung nguyên văn của 05.9(d) và 05.14(a) chưa thể kiểm độc lập vì bộ tệp được giao không có `exercises.md`.

---

## 6. Kiểm giả thiết, khung khái niệm và ranh giới kiến thức

### 6.1. Những giả thiết cần giữ đúng trên mặt trang

**Điểm trừ — Cân bằng trực giác–chứng minh.**

- **`L05-1-02`, `L05-1-05` — Định nghĩa 05.1.** Đã có MDP hữu hạn, quan sát trạng thái, phần thưởng bị chặn, hệ số chiết khấu và chính sách cố định. Cần bổ sung môi trường có quy luật không đổi theo thời gian. Có thể rút câu nhắc lại đầu trang để lấy chỗ.
- **`L05-2-05`, `L05-2-06` — Mệnh đề 05.4.** Đã có điều kiện xác suất dương, chính sách cố định và lý do Markov. Đây là phần thực hiện tốt.
- **`L05-2-14`, `L05-2-15` — Nhận xét 05.10, Định lý 05.12.** Bỏ lượt bị cắt là cách cài đặt đã chọn. Cần phân biệt với bảo đảm không chệch trên những lượt hoàn chỉnh được sinh tự nhiên. Theo Tình huống 05.2, chỉ giữ các lượt kết thúc trước một ngưỡng cắt có thể gây thiên lệch chọn mẫu.
- **`L05-2-17` — Định lý 05.13.** Điều kiện số lần ghé có kỳ vọng hữu hạn đã được bổ sung. Nên dùng từ “thêm” để sinh viên hiểu các giả thiết của định lý trước vẫn được giữ.
- **`L05-3-13` — Định lý 05.23.** Điều kiện bước học được viết theo từng trạng thái là đúng. Cần cho biết việc cập nhật vô hạn lần phải xảy ra với xác suất một.
- **`L05-4-08`, `L05-4-11` — Mệnh đề 05.27.** Cần mọi trạng thái đang xét có mẫu. Phải giữ cụm “điều kiện đủ” đối với TD theo lô.
- **`L05-3-16`, `L05-4-10`.** Hai tình huống dùng \(\gamma=1\) nằm ngoài giả thiết chiết khấu chung. Bài tập lái xe có lượt hữu hạn, A–B có lượt dài nhiều nhất hai bước. Không áp dụng nguyên văn bảo đảm co với \(\gamma<1\) cho hai trường hợp này.

### 6.2. Khung định nghĩa → ví dụ → phi ví dụ → tính chất → thực tế

Bảng khái niệm ở mục 9 của storyboard đã được hoàn thiện, đặc biệt có thêm sai số TD. Tuy nhiên, vẫn có khoảng cách giữa khung người viết dự kiến và điều sinh viên thực sự đọc được.

#### Lần ghé và lần ghé đầu — `L05-2-02`–`L05-2-07`

Định nghĩa, ví dụ, phi ví dụ và tính chất đều tốt. Mát ở thời điểm 2 vẫn là một lần ghé hợp lệ, chỉ vi phạm thuộc tính sớm nhất.

**Điểm trừ — Hiểu trực quan thuật toán (`L05-1-09`, `L05-2-07`).** Liên hệ thực tế về việc AlphaGo lấy một thế cờ từ mỗi ván mới nằm ở phần dành cho người viết.

Có thể thay một nhãn trong hàng AlphaGo ở `L05-1-09` bằng “mỗi ván một thế cờ”. Đến H1, sinh viên nhận ra nguyên tắc giảm phụ thuộc giữa các mẫu. Không đồng nhất cách chọn thế cờ của AlphaGo với quy tắc lần ghé đầu.

#### Mục tiêu cập nhật và bước học — `L05-2-08`–`L05-2-10`

Quan hệ tổng quát–riêng đã tốt. Bước học bằng 2 vi phạm đúng miền của bước học vừa định nghĩa.

**Điểm trừ — Mạch dẫn dắt, Hiểu trực quan thuật toán (`L05-2-08`).** Cùng trang đang đưa ra cả quy tắc cập nhật, mục tiêu, bước học và sai lệch.

Nên dùng H1 để giới thiệu trước lợi tức được chọn làm mục tiêu bằng một nhãn ngắn. Khi sang `L05-2-08`, phần mới cần tập trung là cách di chuyển từ giá trị cũ đến mục tiêu theo bước học. Cách này giảm số thành phần phải học đồng thời.

#### Không chệch và hội tụ — `L05-2-15`, `L05-2-19`

Phản ví dụ giữ mẫu đầu rất phù hợp để tách hai khái niệm.

**Điểm trừ — Cân bằng trực giác–chứng minh (`L05-2-15`).** Nên diễn giải hai đẳng thức bằng lời ngắn, chẳng hạn “trung bình qua nhiều lần thử đúng” và “một dãy ước lượng tiến về giá trị đúng”. Hai cách đọc này giúp sinh viên phân biệt kỳ vọng ở một cỡ mẫu với giới hạn của một quá trình học.

#### Sai số TD và bootstrap — `L05-3-03`–`L05-3-06`

Đây là cụm khái niệm được thực hiện tốt nhất trong bản mới.

- Sai số Monte Carlo và sai số TD được so trên cùng bảng cố định.
- Hai chuyển Nóng → Mát và Nóng → Quá nhiệt phân biệt rõ một ô đang học với một ô cố định.
- H4 đã thêm liên hệ TD-Gammon.

Có thể giữ nguyên cấu trúc. Chỉ cần chú giải ở `L05-3-03` gọi số hạng thứ hai là “giá trị nơi tới đã chiết khấu” để diễn đạt đúng toàn bộ số hạng.

#### Cập nhật theo lô — `L05-4-01`–`L05-4-06`

Phi ví dụ TD trực tuyến hiện đã có ý nghĩa. Nó vi phạm điều kiện giữ nguyên bảng trong một lượt quét.

**Điểm trừ — Mạch dẫn dắt (`L05-4-02`, `L05-4-03`).** Phi ví dụ hiện xuất hiện trước trang định nghĩa chính thức. Có thể mở `L05-4-02` bằng một câu định nghĩa đủ nghĩa:

> Cập nhật theo lô giữ nguyên bảng trong cả lượt quét và ghi một lần khi quét xong.

Sau đó hiện hình ví dụ và trường hợp TD ghi ngay. `L05-4-03` dành cho biểu thức toán của quy tắc.

**Điểm trừ — Ý đồ của mạch (`L05-4-11`).** Liên hệ thực tế ở Tình huống 05.1 vẫn vắng trên mặt trang. Có thể dùng một dòng kết quả ngắn về Lunar Lander dừng sau 598 lượt quét để làm rõ chi phí quét lại dữ liệu. Không triển khai thành ví dụ tính tay thứ hai.

#### Ước lượng tương đương chắc chắn — `L05-4-08`, `L05-4-09`

Phi ví dụ đã đúng và có số kiểm tra:

\[
-\tfrac9{64}\ne\tfrac58.
\]

Nghiệm Monte Carlo vẫn là một bảng giá trị tính từ cùng dữ liệu, nhưng không thỏa phương trình của mô hình đếm. Thuộc tính bị vi phạm được cô lập tốt.

Cần bổ sung ý nghĩa của tên như nhận xét ở mục 4.4.

### 6.3. Ranh giới với Bài 02–04

`L05-1-02`, `L05-2-06`, `L05-2-07`, `L05-3-02`, `L05-3-13` đang dùng đúng vai trò nhắc lại kiến thức cũ.

Không cần thêm định nghĩa mới về \(v_\pi\), phương trình Bellman, \(T_\pi\), tính co hay đánh giá chính sách lặp.

Một điểm đáng giữ là hai hình đối chiếu:

- `L05-2-07` cho thấy thay kỳ vọng bằng trung bình lợi tức.
- `L05-3-02` cho thấy thay phép lấy kỳ vọng qua mọi nhánh bằng một chuyển quan sát được.

Hai hình này giải thích được vì sao Bài 05 tiếp nối Bài 04.

---

## 7. Khả năng dựng trang, mật độ và thời lượng

### 7.1. Số trang và thời gian

Tôi đếm được đúng 72 mã trang khác nhau:

- Mở đầu có 10 trang, 12 phút.
- Monte Carlo có 21 trang, 34 phút.
- TD(0) có 17 trang, 34 phút.
- Cập nhật theo lô có 16 trang, 27 phút.
- Tổng kết có 8 trang, 13 phút.

Tổng cộng năm mạch, 72 trang và 120 phút. Phân bổ chi tiết hiện cộng đúng.

**Điểm trừ — Mạch dẫn dắt (`L05-4-05`, `L05-4-06`, `L05-4-13`–`L05-4-15`).** Ba phút cho hai lượt quét của hai mục tiêu là khá căng, nhất là khi sinh viên phải đọc hình gom mẫu rồi theo dõi các phân số của lượt quét thứ hai.

Nên chuyển một phút trong 9,5 phút đánh giá mạch 4 sang chạy tay, nâng thời gian chạy tay lên bốn phút. Giữ năm phút cho bài tổng hợp.

### 7.2. Mật độ chữ và ký hiệu

Theo bảng số đo ở mục 4, có 67 trang được đếm và trung vị bằng 34. Tôi kiểm lại trung vị từ các số liệu trong bảng và được cùng kết quả.

Không có trang vượt trần âm tiết hiện hành theo số đo đã công bố. Các trang `L05-2-06`, `L05-2-15`, `L05-3-13` thuộc ngoại lệ trần 50 hợp lệ.

**Điểm trừ — Trực quan hóa, Liên kết ví dụ–toán.**

Ngoài số âm tiết, khi rà riêng các cụm toán nội dòng có chứa biến trong phần chữ, một số trang vẫn cần kiểm theo trần bốn ký hiệu:

- `L05-2-06` có sáu cụm toán trong danh sách chứng minh. Nên bỏ hai lần lặp chỉ số thời gian bằng cách viết “tới thời điểm đó” và “cộng theo mọi thời điểm”.
- `L05-2-11` có sáu cụm trong phần mô tả thuật toán, đầu vào và đầu ra. Có thể bỏ lần nhắc miền chiết khấu đã có ở trang tiên quyết và dùng “ước lượng giá trị chính sách” trong câu dẫn.
- `L05-2-12`, `L05-2-13` lặp bảng trước, bộ đếm, dãy lợi tức và bảng kết quả trong phần chữ. Đưa dãy lợi tức thành công thức hiển thị hoặc hàng đầu của bảng chạy tay.
- `L05-2-18` nên ghép phần chi phí thành một biểu thức hiển thị, dành phần chữ cho ý nghĩa phải lưu cả lượt.
- `L05-3-04`, `L05-3-06`, `L05-3-08` còn nhiều lần lặp ký hiệu trong câu giải thích. Có thể thay các lần lặp bằng “trạng thái kế tiếp”, “bảng cố định”, “hàng trước” khi đối tượng đã rõ.

Tôi không tính các phân số thuần số là ký hiệu mới, phù hợp với cách giải thích TB11 tại `L05-2-09`. Việc xác nhận cuối cùng vẫn cần thực hiện trên HTML đã dựng.

### 7.3. Bìa, khóa mạch, văn phong và tên gọi

- `L05-1-01` đạt yêu cầu bìa không có luận điểm.
- `L05-2-00`, `L05-3-00`, `L05-4-00`, `L05-5-00` có số, tên và khóa kiến thức. Các khóa mới đã dùng “số mẫu” và “khi bảng cố định” đúng hơn vòng trước.
- Không thấy mã trang nội bộ trong phần chữ dự kiến. Số mệnh đề và số bài tập có chức năng đối chiếu tài liệu.
- Việc bỏ nhãn “Phi ví dụ:” và thay bằng câu giải thích đã làm các trang dễ đọc hơn.
- Các tên Mát, Nóng, Quá nhiệt, chậm, nhanh, lượt 3 và thuật toán MC-LẦN-GHÉ-ĐẦU đã có bối cảnh tốt hơn.

**Điểm trừ — Mạch dẫn dắt, Liên kết ví dụ–toán.**

- `L05-1-05` dùng đúng nội dung dữ liệu theo chính sách, nhưng tên “dữ liệu theo chính sách (on-policy data)” được mục 1.8 của kế hoạch ghi là đã xuất hiện trong khi mặt trang chưa có. Nên đồng bộ hai nơi.
- `L05-2-04` dùng \(t_k\) trước khi chú giải ở `L05-2-05`. Có thể đặt tên lần ghé thứ \(k\) ngay tại `L05-2-02` bằng nhãn trên trục thời gian.
- `L05-2-15` dùng \(\sigma^2(s)\) trước khi gọi tên tại `L05-2-16`. Chuyển chú giải phương sai một mẫu về đúng lần xuất hiện đầu.
- `L05-4-04` cần giải thích \(\eta,K\).
- `L05-4-08` cần giải nghĩa tên ước lượng tương đương chắc chắn.
- `L05-5-00` nên đổi cụm “hai loại mục tiêu: lợi tức và mục tiêu bootstrap” thành “hai loại mục tiêu: lợi tức và mục tiêu TD”. Chính `L05-3-05` đã cho thấy có mục tiêu TD không bootstrap.

### 7.4. Đồng bộ kế hoạch chung với mặt trang

**Điểm trừ — Ý đồ của mạch, Từ lý thuyết đến thuật toán.**

Một số cam kết trong `storyboard-chung.md` đang đầy đủ hơn mặt trang thực tế:

- Mục 1.4 dẫn dòng “Giả thiết:” ở `L05-1-05`, trong khi mặt trang chỉ có đầu vào và đầu ra, giả thiết chung ở `L05-1-02`.
- Mục 1.7 ghi `L05-2-15` có chú giải phương sai một mẫu và `L05-2-16` có dòng thay số \(3{,}882/389\). Mặt trang hiện dùng cách trình bày khác.
- Mục 1.8 ghi dữ liệu theo chính sách được gọi tên ở `L05-1-05`, nhưng mặt trang mới mô tả nội dung.
- Mục 2 ghi đầu ra mạch 4 là điều kiện \(\alpha n(s)\le1\). Đây chỉ là miền đủ của TD theo lô. Nên ghi riêng hai miền cho hai mục tiêu.
- Mục 2 mô tả liên kết mạch 4 → 5 bằng độ lệch \(145/104\) trên hai lượt, trong khi trang cuối mạch 4 vừa giải bài ba lượt. Nên dùng kết luận định tính chung cho đoạn nối này, đúng như câu dẫn mới ở `L05-5-01`.

Những chỗ này cần được đồng bộ ngay trong storyboard để người dựng trang không hiểu nhầm rằng nội dung đã có trên mặt trang.

---

## 8. Thứ tự chỉnh sửa đề nghị

### Ưu tiên 1 — Sửa những chỗ có thể làm sinh viên hiểu sai

1. `L05-2-17`, H2 — đổi nhãn thành khởi tạo, lượt 1, lượt 2.
2. `L05-4-03`, `L05-4-06`, H6 — phân biệt mục tiêu với sai lệch.
3. `L05-2-15`, `L05-3-13`, `L05-4-08` — khôi phục các giả thiết quyết định.
4. `L05-5-03` — phân biệt cập nhật một mẫu với cập nhật tổng sai lệch.

### Ưu tiên 2 — Giúp sinh viên tự giải thích thuật toán

5. `L05-3-02` — bổ sung bảng đầu, bước học và hình sửa từ 0 tới 1.
6. `L05-2-15`, `L05-3-12`, `L05-3-13` — bổ sung các mắt xích chứng minh ngắn.
7. `L05-4-07`, `L05-4-11` — làm rõ vai trò của số mẫu trong bước học theo lô.
8. `L05-1-08`, `L05-4-08` — dùng chung bố trí hình để khép lại mô hình đếm.
9. `L05-4-10` — hoàn chỉnh kết luận có điều kiện về ưu thế kỳ vọng của TD.

### Ưu tiên 3 — Hoàn thiện trước khi dựng

10. `L05-2-19`, `L05-3-15`, `L05-4-12` — làm rõ phạm vi câu hỏi và đường tính đáp án.
11. `L05-5-02`–`L05-5-04` — hoàn thiện các bảo đảm và điều kiện lựa chọn phương pháp.
12. `storyboard-chung.md`, mục 1.4, 1.7, 1.8 và 2 — đồng bộ với nội dung thực tế, rà lại ký hiệu và đo mật độ sau thay chữ.

**Kết luận chung:** bản vòng 2 đã có một câu chuyện thống nhất và có thể giữ nguyên khung để dựng trang. Phần cần đầu tư thêm tập trung ở tính chính xác của hình, đường suy luận từ định lý tới phép cập nhật và điều kiện đi kèm những bảo đảm cuối bài.

## 9. Câu hỏi cho tác giả

Không có điểm trừ nào trong báo cáo này buộc phải sửa bằng cách vi phạm luật cố định.

Những đề xuất vòng trước đã bị điều phối viên bác bỏ được giữ theo quyết định hiện hành, không tính điểm trừ và không cần xin quyết định lại.

Phạm vi đánh giá là storyboard và mô tả hình dự kiến. Tôi chưa thể xác nhận độ đọc được của SVG thực tế, bố cục ở các kích thước màn hình hoặc kết quả chạy `deck_lint.py` trên HTML chưa dựng.

## 10. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8,5 | Mốc 8–9. Sinh viên kể được mục đích và nhu cầu của cả ba phương pháp, còn thiếu ý nghĩa đầy đủ của trường hợp A–B và điều kiện lựa chọn ở `L05-5-04`. |
| Hiểu trực quan thuật toán | 8 | Mốc 8. H1, H3 và H6 đã giải thích phần lớn cơ chế học, nhưng `L05-3-02` thiếu dữ kiện và `L05-4-03` còn gây nhầm giữa mục tiêu với sai lệch. |
| Mạch dẫn dắt | 8,5 | Mốc 8–9. Năm mạch và vòng thuật toán đúng thứ tự, còn vài đoạn chuyển thiếu mắt xích tại `L05-3-02`, `L05-3-06`–`L05-3-07` và `L05-4-07`. |
| Trực quan hóa | 8 | Mốc 8. Các hình mới mang được ý chính của quá trình học, nhưng H2 ở `L05-2-17` sai nhãn trọng số và phần đọc bảng trong H6 cần phân biệt rõ hơn. |
| Liên kết ví dụ–toán | 8 | Mốc 8. Các phép chạy tay và nghiệm được kiểm tra đúng, còn thiếu đường tính hoặc ý nghĩa một số hạng tại `L05-1-08`, `L05-2-17`, `L05-3-02` và `L05-4-11`. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8. Đã có chứng minh kỳ vọng sau lần ghé và trực giác hướng cập nhật TD, còn thiếu lý do hội tụ Monte Carlo, phép tách phương sai và cơ chế co của cập nhật theo lô. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8. Đã thấy rõ tính chất dẫn tới cách chọn mẫu và cập nhật TD, còn thiếu liên kết giữa bước học, tổng sai lệch, điều kiện dừng và bảng phương pháp ở `L05-4-04`, `L05-4-11`, `L05-5-03`. |
