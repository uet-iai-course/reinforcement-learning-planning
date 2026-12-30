# Nhận xét của Claude CLI (thay Codex): storyboard mạch 2 "Dự đoán bằng Monte Carlo lần ghé đầu tiên", Bài 05 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-05/storyboard.md` tại `db89d39` cộng thay đổi chưa commit; 24 trang (L05-2-00, L05-2-01, L05-2-05, L05-2-06, L05-2-09, L05-2-10, L05-2-11, L05-2-12, L05-2-13, L05-2-14, L05-2-18, L05-2-19, L05-2-20, L05-2-02, L05-2-03, L05-2-04, L05-2-07, L05-2-08, L05-2-16, L05-2-17, L05-1-02, L05-2-15, L05-1-07, L05-4-13).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach2-2026-12-30-vong2.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng -0,07).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 2 "Dự đoán bằng Monte Carlo lần ghé đầu tiên", Bài 05: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L05-2-05). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard Bài 05, mạch 2 "Dự đoán bằng Monte Carlo lần ghé đầu tiên" (bản sau chỉnh sửa)

## 1. Kể lại như sinh viên

*Chỉ dựa vào mục "Mặt trang" và mô tả hình dự kiến của `storyboard-mach.md`.*

### 1.1. Ý đồ của phần này

Ở mạch trước, mô hình dựng bằng cách đếm trên hai lượt sai 2,18 ở Mát. Giá trị của một trạng thái là kỳ vọng của lợi tức, mà mỗi lượt đã cho sẵn các lợi tức. Vì thế em lấy trung bình các lợi tức thay cho kỳ vọng và không cần dựng mô hình (L05-2-01). Mạch đi theo thứ tự: tính chất kỳ vọng; chọn lợi tức nào làm mẫu (lần ghé đầu); viết trung bình thành quy tắc cập nhật; thuật toán và chạy tay trên hai lượt, được $V=(\tfrac58;-\tfrac{21}4)$, sai 0,79 ở Mát; cuối cùng là đánh giá: không chệch, hội tụ, cần 389 lượt cho độ lệch chuẩn 0,1, và mỗi cập nhật phải chờ hết lượt.

Những chỗ em phải đoán:
- **L05-2-01 → L05-2-02:** vì sao đột nhiên phải định nghĩa "lần ghé". Em chỉ đoán được từ hình: Mát có hai lợi tức $\tfrac74$ và $-3$. Không trang nào nói "một lượt ghé một trạng thái nhiều lần nên phải chọn mẫu". **Không rút ra được từ trang chiếu** (L05-2-01, L05-2-02).
- **L05-2-04:** vì sao cần một mệnh đề mới khi L05-2-01 đã có $\mathbb E_\pi[G_t\mid S_t=s]=v_\pi(s)$. Chỉ có cụm "bước cố định" ở L05-2-01 gợi ý. Ý "thời điểm ghé là ngẫu nhiên nên đẳng thức ở bước cố định chưa đủ" **không rút ra được từ trang chiếu** (L05-2-01, L05-2-04).
- Em không thấy ví dụ thực tế nào dùng quy tắc lần ghé đầu hay mục tiêu Monte Carlo trong mạch này.

### 1.2. Các phương pháp

**Monte Carlo lần ghé đầu tiên (L05-2-06 đến L05-2-13)**

- *Ý tưởng.* Mỗi lượt có ghé một trạng thái góp đúng một mẫu: lợi tức từ lần ghé sớm nhất. Trung bình các mẫu ước lượng giá trị của trạng thái đó.
- *Các bước.* Đặt bảng giá trị và bảng đếm bằng 0. Mỗi lượt: sinh lượt theo chính sách, bỏ lượt bị cắt. Tính mọi lợi tức bằng một lần đi ngược từ cuối lượt: mỗi vị trí lấy phần thưởng ngay sau nó cộng một nửa lợi tức của vị trí kế. Sau đó đi xuôi với một tập "đã ghé" rỗng. Gặp trạng thái chưa có trong tập thì đánh dấu, tăng số đếm, rồi kéo giá trị về phía lợi tức với bước bằng một chia số đếm. Gặp lại trạng thái đã có thì bỏ qua. Sang lượt mới, xóa tập, giữ hai bảng.
- *Vì sao giải được bài toán.* Sau mỗi lần tới Mát, phần còn lại của lượt có cùng phân phối (hình L05-2-04), nên mẫu có kỳ vọng đúng. Lượt độc lập cho mẫu độc lập (L05-2-06). Bước một chia số đếm cho đúng trung bình mẫu (L05-2-08).
- *Khác Bài 04.* Không dùng kỳ vọng theo $p$, chỉ lấy trung bình trên các lượt (L05-2-06).
- *Chỗ hở:*
  - Vì sao phải tách hai pha, và nếu đánh dấu ngay khi đi ngược thì sai thế nào: **không rút ra được từ trang chiếu** (L05-2-10, L05-2-11, L05-2-13). Trang chỉ nói "lần ghé đầu nhận ra khi duyệt xuôi".
  - "Bỏ lượt bị cắt" chỉ là chú thích cuối dòng 3 của listing. Em không thấy lệnh nào trong vòng lặp thực hiện việc bỏ (L05-2-10).

**Monte Carlo mọi lần ghé (L05-2-03, L05-2-16, L05-2-19)**

- *Ý tưởng.* Lấy mọi lợi tức sau mọi lần ghé, nên mỗi lượt cho nhiều mẫu hơn (bảng L05-2-03).
- *Các bước.* Em đoán là bỏ phép thử "đã ghé". Nhưng listing và L05-2-16 không nói dòng nào đổi, nên chỗ này **không rút ra được từ trang chiếu** (L05-2-10, L05-2-16).
- *Bảo đảm:*
  - Phương pháp hội tụ hầu chắc chắn. Hội tụ về đâu: **không rút ra được từ trang chiếu** (L05-2-16).
  - "Luật mạnh số lớn áp cho tổng lợi tức và tổng số lần ghé": tổng theo cái gì, và vì sao luật số lớn dùng được khi các mẫu phụ thuộc nhau: **không rút ra được từ trang chiếu** (L05-2-16).
  - Lời giải "C: lượt ghé nhiều lần nặng hơn": vì sao nặng hơn thì mất bảo đảm không chệch: **không rút ra được từ trang chiếu** (L05-2-19).

**Bước học hằng (L05-2-08, L05-2-17)**

- *Ý tưởng.* Mỗi lần cập nhật đi một phần cố định của sai lệch. Với $\alpha=\tfrac12$, giá trị mới là trung điểm của giá trị cũ và mục tiêu.
- *Khác trung bình mẫu.* Mẫu mới luôn có nửa trọng số, giá trị khởi tạo còn sót lại ($\tfrac14$ sau hai lượt), nên bảng dao động mãi. Câu hỏi L05-2-19 cho thấy, từ bảng 0, kỳ vọng sau hai lượt chỉ là $\tfrac{18}{17}$.
- *Chỗ hở.* Con số 1,29 **không rút ra được từ trang chiếu** (L05-2-17).

### 1.3. Các công thức chính

- **$\mathbb E_\pi[G_t\mid S_t=s]=v_\pi(s)$ (L05-2-01).** Khi xe ở $s$ tại một bước cố định, lợi tức từ đó tới cuối lượt có trung bình bằng giá trị cần tìm. Bốn lợi tức của lượt 1 đọc được trên hình tính ngược.
- **Mệnh đề 05.4 (L05-2-04).**
  - $N_e(s)$ đếm số lần ghé trong một lượt, $t_k$ là lần ghé thứ $k$.
  - Nếu lần ghé thứ $k$ có thể xảy ra, thì trong những lượt có lần ghé ấy, lợi tức sau nó vẫn có kỳ vọng $v_\pi(s)$. Lần ghé đầu là trường hợp $k=1$.
  - Hình hai lịch sử cho trực giác, nhưng em không thấy cả hai nút Mát trên hình đều là lần ghé thứ hai, xảy ra ở hai thời điểm khác nhau ($t=2$ và $t=1$).
- **Ý tưởng chứng minh (L05-2-05).** Hàm chỉ báo giữ lại các lượt có lần ghé thứ $k$ đúng tại bước $t$. Biến cố đó chỉ phụ thuộc quá khứ, nên tính Markov thay kỳ vọng phần sau bằng $v_\pi(s)$. Cộng theo $t$ rồi chia cho xác suất có lần ghé thứ $k$ thì ra kết quả. Em hiểu được.
- **Quy tắc cập nhật (L05-2-07).**
  - Giá trị cũ là số đang lưu. Mục tiêu là số lấy từ lượt. Sai lệch là mục tiêu trừ giá trị cũ, cho biết đi về phía nào và xa bao nhiêu. Bước học quyết định đi bao nhiêu phần của khoảng đó.
  - Thay số: $-\tfrac12-\tfrac74=-\tfrac94$; đi một nửa thì được $\tfrac58$, trùng trung bình ở L05-2-06. Trục số giúp em thấy phép tính.
- **Trung bình gia tăng (L05-2-08).** Trung bình cũ nhân số mẫu cũ cho tổng cũ; cộng mẫu mới rồi chia cho $n$. Viết lại được thành quy tắc cập nhật với bước $\tfrac1n$. Hai điều sau **không rút ra được từ trang chiếu** (L05-2-08): bảng hai cột dùng mẫu lần ghé đầu, và cả hai cột bắt đầu từ bảng 0.
- **Định lý không chệch và hội tụ (L05-2-14).**
  - Vế (1): trung bình $n$ mẫu có kỳ vọng đúng. Vì sao như vậy thì trang không nói: dòng ý tưởng chứng minh chỉ lo cho (2).
  - Vế (2) có ký hiệu $V^{(M)}(s)$. Ký hiệu này là gì, và quan hệ thế nào với $V_n(s)$: **không rút ra được từ trang chiếu** (L05-2-14).
  - Định lý cũng không nói nó chỉ áp cho bước học $\tfrac1n$, dù trang trước đó vừa đưa ra bước hằng.
- **Phương sai (L05-2-15).**
  - $\operatorname{Var}(V_n)=\sigma^2/n$: lấy trung bình $n$ mẫu thì phương sai một mẫu chia cho $n$. Ở Mát, một lượt cho một mẫu, nên 389 mẫu là 389 lượt. Dòng cuối của công thức cho em đường tính tới 389.
  - Vì sao chia cho $n$ (cần các mẫu độc lập) thì trang không nói.
  - Con số $\tfrac{9688}{1649}$ ở đâu ra: **không rút ra được từ trang chiếu** (L05-2-15).
- **Trọng số của bước hằng (L05-2-17).** Giá trị đầu còn $(1-\alpha)^n$. Mẫu thứ $i$ nhận $\alpha$ rồi bị nhân $(1-\alpha)$ sau mỗi lần cập nhật tiếp theo. Thanh ba đoạn $\tfrac14,\tfrac14,\tfrac12$ và dòng thay số $\tfrac3{16}$ khớp nhau. Con số 1,29 thì không có đường tính.
- **Chi phí (L05-2-18).** Mỗi lượt có $O(T)$ phép tính. Bộ nhớ gồm hai bảng theo số trạng thái và lượt đang giữ. Từ vạch trung bình 8 trên hình, em tự nhân được $389\times8\approx3\,100$ bước.

---

## 2. Đề xuất lần trước: đã làm, làm một phần, chưa làm

Phần lớn chỉnh sửa vòng này theo "Codex toàn bài vòng 3" và điều phối viên (khuôn "đường tính", "mắt xích"). Phần lớn đề xuất riêng của nhận xét mạch 2 chưa được xử lý. Mục "Quyết định" cũng không ghi lý do không làm.

| Trang | Đề xuất (mục ở `nhan-xet-truoc.md`) | Trạng thái | Nhận xét |
|---|---|---|---|
| L05-2-07 | Thay số mỗi dòng một phép tính (điều phối viên) | Đã làm tốt | Dòng sai lệch rồi dòng bước học, kết thúc ở $\tfrac58$ của L05-2-06. |
| L05-2-15 | Đường tính tới 389; số lượt bằng số mẫu (5.7, 4.2) | Đã làm | Câu nối "mọi lượt bắt đầu ở Mát" đúng mắt xích còn thiếu. Dòng $n\ge388{,}2$ có đường tính. |
| L05-2-19 | Hỏi về "bảo đảm" (5.10) | Đã làm phần câu hỏi | Lời giải đổi thành "C: lượt ghé nhiều lần nặng hơn". Đây là cụm cụt, và lý do vẫn chưa đủ (mục 4.1, điểm 4). |
| L05-2-14 | Ba cặp nguyên nhân–kết quả (5.6) | Một phần | Có ý tưởng chứng minh cho hội tụ. Không chệch chưa có lý do. Lại thêm ký hiệu mới $V^{(M)}$ không được giải thích. |
| L05-2-14 | Tiêu đề nêu phạm vi "trung bình mẫu lần ghé đầu tiên" (5.6) | Chưa | Hệ quả: định lý không nêu điều kiện bước học (mục 4.1, điểm 1). |
| L05-2-15 | Bỏ $\tfrac{9688}{1649}$; ghi 3,882 là số tính từ mô hình thật; hình độ lệch chuẩn (5.7) | Chưa | Mục "Số đếm" nói câu nối đã ghi "số phân tích tính từ mô hình thật", nhưng mặt trang không có câu đó. |
| L05-2-16 | Tiêu đề, đích hội tụ, dòng gộp theo lượt $-\tfrac{19}{16}$ (5.8) | Chưa | |
| L05-2-17 | Đường tính cho 1,29 hoặc bỏ số (5.9) | Chưa | |
| L05-2-03 | Sửa câu "chung phần thưởng cuối, nên phụ thuộc"; hình ngoặc (5.1) | Chưa | Lập luận vẫn sai về nguyên nhân (mục 4.1, điểm 3). |
| L05-2-03 | Ký hiệu nội dòng ≤ 4 (6.4) | Chưa | Vẫn có năm: $t_k,k,s,G_{t_1},G_{t_k}$. |
| L05-2-07 → L05-2-09 → L05-2-08 | Đổi thứ tự (4.5) | Chưa, không ghi lý do | |
| L05-2-07 | Gọi đủ "mục tiêu cập nhật" (5.4) | Chưa | Chú giải ghi "mục tiêu (update target), từ lượt"; "từ lượt" là cụm cụt. |
| L05-2-08 | Nêu bối cảnh của bảng (5.4) | Chưa | Bối cảnh vẫn chỉ ở ghi chú diễn giả. |
| L05-2-11, L05-2-13, L05-2-10 | Hình hai chiều duyệt; câu "đánh dấu khi duyệt ngược chọn lần ghé cuối"; nhánh bỏ lượt (5.5) | Chưa | |
| L05-2-04 | Nhãn $t_2$ trên hình; "với chính sách cố định" (5.3, 6.2) | Chưa | |
| L05-2-06 | Nhãn phép tính trung bình; câu có chủ thể (5.2, 6.3) | Chưa | |
| L05-2-02 | Tránh chữ "Bước 2" (6.3) | Chưa | Chạm luật "không có 'Bước <số>' trên mặt trang" (storyboard chung 1.10). |
| L05-2-03 hoặc L05-2-06 | Liên hệ thực tế AlphaGo (6.1) | Chưa | Cả mạch không có liên hệ thực tế (mục 4.2). |
| L05-2-18 | Thêm "trung bình" vào câu 3 100 bước (5.7) | Chưa | Việc nhỏ. |
| L05-2-20 | Ký hiệu nội dòng, trần 80 (6.4) | Chưa | |
| L05-2-00 | Đổi khóa đầu (5.2) | Chưa | Tôi không trừ điểm: khóa hiện tại là kiến thức thu được, hợp NT-RL-18. |

---

## 3. Kiểm trình tự NT-RL-14 (một bài toán, mười bước)

Mạch 1, 3, 4 kiểm qua bản đồ và bảng 1.5 của `storyboard-chung.md`. Tệp chung không có mục từng trang của các mạch đó.

| Bước | Trang | Kết quả |
|---|---|---|
| 1. Bài toán | L05-1-05 | Đạt. Giới hạn Bài 04 (đánh giá chính sách cần $p$ ở mọi trạng thái) nằm ở đầu vào của mạch 1. |
| 2. Ví dụ | L05-1-06 đến L05-1-08 | Đạt. Xe đua, $\pi_{\mathrm{deu}}$, $\gamma=\tfrac12$, hai lượt, mốc mô hình đếm. |
| 3. Ứng dụng có nguồn | L05-1-09 | Đạt (Sutton và Barto 2018, §16.6). Mạch 2 không nối lại ứng dụng này (mục 4.2). |
| 4. Tính chất | L05-2-01 đến L05-2-05 | Đạt. Thiếu câu nối nêu vì sao thời điểm ghé ngẫu nhiên cần mệnh đề riêng. |
| 5. Ý tưởng, cập nhật tính tay | L05-2-06 đến L05-2-09 | Đủ thành phần. **Điểm trừ Mạch dẫn dắt:** mục tiêu Monte Carlo được định nghĩa (L05-2-09) sau trang đã dùng nó trong bảng hai bước học (L05-2-08). |
| 6. Listing, chạy tay | L05-2-10 đến L05-2-12 | Đạt: ba thủ tục có tên, chạy tay ngay sau listing, hiện từng hàng. **Điểm trừ nhỏ:** "bỏ lượt bị cắt" là chú thích, chưa là một bước của listing. |
| 7. Cài đặt | L05-2-13 | Đạt, không có mã. |
| 8. Đánh giá | L05-2-14 đến L05-2-18 | Đủ mục (hội tụ, chệch, phương sai, chi phí). **Điểm trừ Mạch dẫn dắt:** L05-2-14 không nói định lý áp cho bước $\tfrac1n$; L05-2-16 và L05-2-17 đánh giá hai biến thể nhưng không báo trục nào đang đổi so với listing. |
| 9. Cải tiến | L05-3-01, L05-4-01 | Đạt theo bản đồ. Giới hạn có số: "đổi bảng sau bước thứ tư; dưới $\pi_1$ không cập nhật lần nào"; "lệch 1,36". TD(0) có chạy tay trên cùng lượt (L05-3-08, L05-3-09) và đánh giá riêng (L05-3-11 đến L05-3-14). L05-2-18 dẫn sang mạch 3 bằng "chờ hết lượt", không nêu tên bài sau. |
| 10. Câu hỏi, bài tập | L05-2-19, L05-2-20; L05-3-15, L05-3-16; L05-4-12 đến L05-4-15 | Đạt. Bài tổng hợp có lời giải ở cuối mạch 4. |

Ranh giới với Bài 02–04:
- L05-2-01 dùng lại $v_\pi$ đúng mức nhắc lại, nhưng chưa có nhãn "Nhắc lại:".
- Mạch 2 không có khẳng định nào kiểu "TD tốt hơn MC".
- Theo bản đồ, L05-4-09 kết luận "nghiệm nào gần $v_\pi$ hơn phụ thuộc dữ liệu". Như vậy là đúng yêu cầu.

---

## 4. Điểm trừ và cách sửa

### 4.1. Ưu tiên cao: sinh viên phải tự giải thích được các bảo đảm

**1. L05-2-14: định lý thiếu điều kiện bước học, và ký hiệu $V^{(M)}$ chưa được giải thích.** Tiêu chí: Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh.

- Đổi tiêu đề thành "Hội tụ: trung bình mẫu lần ghé đầu tiên". Tiêu đề không tính âm tiết, mà vẫn đưa điều kiện $\alpha_n=1/n$ lên trang.
- Bỏ $V^{(M)}$. Viết vế (2) là $\Pr\bigl(\lim_{n\to\infty}V_n(s)=v_\pi(s)\bigr)=1$. Sửa dòng ý tưởng: "Xác suất ghé dương: vô hạn lượt cho vô hạn mẫu; luật mạnh số lớn cho (2)." Độ dài gần như cũ.
- Đưa lý do của (1) vào chính công thức hiển thị (không tốn âm tiết): $\mathbb E[V_n(s)]=\tfrac1n\sum_{i=1}^n\mathbb E[g_i(s)]=v_\pi(s)$. Sinh viên thấy ngay mỗi mẫu có kỳ vọng $v_\pi$ theo L05-2-04 với $k=1$.
- Sửa mục "Số đếm" và "Quyết định": "dòng cuối tách hai tính chất bằng phản ví dụ" và "ba kết luận có nhãn" không còn khớp với mặt trang.

**2. L05-2-15: số $\tfrac{9688}{1649}$ không có nguồn; cần hình cho cách độ lệch chuẩn giảm.** Tiêu chí: Trực quan hóa; Liên kết ví dụ–toán.

- Công thức: thay dòng hai bằng $\sigma^2(\mathrm M)\approx3{,}882$. Viết dòng một là $\operatorname{Var}(V_n)=\tfrac1{n^2}\sum_i\operatorname{Var}(g_i)=\tfrac{\sigma^2}n$ để thấy chỗ dùng tính độc lập.
- Câu nối: "Mọi lượt bắt đầu ở Mát, nên số lượt bằng số mẫu; $\sigma^2\approx3{,}882$ tính từ mô hình thật."
- **Hình đề xuất:**
  - Trục ngang là số lượt $n$, thang log, có các mốc 2, 25, 100, 389. Trục dọc là độ lệch chuẩn $\sigma/\sqrt n$.
  - Các điểm: 1,39 tại $n=2$; 0,39 tại $n=25$; 0,20 tại $n=100$; 0,10 tại $n=389$. Kẻ vạch ngang ở 0,1.
  - Giữa 25 và 100 đặt mũi tên "gấp 4 lượt, độ lệch chuẩn giảm nửa". Tại $n=2$ đặt dấu "sai số chạy tay 0,79".
  - Hình nối thẳng với L05-2-12: sai số 0,79 sau hai lượt nhỏ hơn một độ lệch chuẩn, tức là bình thường.
  - Bỏ câu cuối "Cần ít nhất 389 lượt…" vì hình đã mang ý đó. Như vậy số đếm vẫn ≤ 40.

**3. L05-2-03: lập luận về sự phụ thuộc sai nguyên nhân.** Tiêu chí: Cân bằng trực giác–chứng minh.

Câu hiện tại "chung phần thưởng cuối lượt, nên phụ thuộc nhau" có hai vấn đề. Thứ nhất, ở xe đua phần thưởng cuối luôn là $-10$; một hằng số dùng chung không tạo ra phụ thuộc. Thứ hai, $\tfrac74$ và $-3$ là giá trị đã quan sát, không phải biến ngẫu nhiên. Trang là trang "So sánh", còn chỗ cho hai công thức hiển thị. Nên dùng chính lượt 1:

$$\tfrac74=G_0=2+\tfrac12\cdot1+\tfrac14\,G_2,\qquad G_2=-3$$

Câu đi kèm: "Lợi tức từ $t=0$ chứa lợi tức từ $t=2$, nên hai mẫu mọi lần ghé trong một lượt tương quan; mẫu lần ghé đầu của các lượt khác nhau thì độc lập." Đẳng thức này sinh viên kiểm được bằng số, và nó giải thích luôn hình "không độc lập" ở L05-2-16. Cùng lúc, giảm ký hiệu nội dòng: "Gọi $t_k$ là lần ghé thứ $k$ trong lượt" (bỏ $s$), và "mọi lần ghé (every visit) lấy lợi tức sau mỗi lần ghé" (bỏ $G_{t_k}$).

**4. L05-2-19: lời giải là cụm cụt và chưa đủ lý do.** Tiêu chí: Cân bằng trực giác–chứng minh.

"C: lượt ghé nhiều lần nặng hơn" không phải câu đủ nghĩa. Trọng số lớn hơn tự nó cũng chưa gây chệch. Nên dựa vào hai định lý sinh viên vừa đọc: "**Lời giải:** A. Chỉ A có định lý không chệch; C chỉ được bảo đảm hội tụ." Để vừa trần 40, chuyển "Tại Mát, từ bảng 0" lên tiêu đề, ví dụ "Câu hỏi: cấu hình không chệch tại Mát, từ bảng 0". Giữ công thức hiện dần của B. Sửa mục "Số đếm": mặt trang không có "có thể chệch" và cũng không nói về "số lượt".

**5. L05-2-16: thiếu đích hội tụ, thiếu chỗ đổi trong listing, lý do luật số lớn còn mơ hồ.** Tiêu chí: Hiểu trực quan thuật toán; Từ lý thuyết đến thuật toán.

- Tiêu đề: "Hội tụ: trung bình mẫu mọi lần ghé".
- Chữ: "**Định lý.** Giữ giả thiết trước, thêm: số lần ghé có kỳ vọng hữu hạn." Sau đó: "Ước lượng hội tụ hầu chắc chắn về $v_\pi(s)$." Bỏ "Khi đó" và "mọi lần ghé" vì tiêu đề đã nói.
- Hình: dưới hai ngoặc thêm dòng gộp theo lượt cho Mát, nhãn ngắn "lượt 1", "lượt 2": $\bigl[(\tfrac74-3)+(-\tfrac12-3)\bigr]/(2+2)=-\tfrac{19}{16}$. Dòng này là "một bước chạy tay" của biến thể.
- Câu cuối: "Luật mạnh số lớn áp cho tổng theo từng lượt, vì các lượt độc lập."
- Ở listing L05-2-10, thêm chú thích dòng 7 (chữ trong `<pre>` không tính): "▷ mọi lần ghé: bỏ phép thử này".

**6. L05-2-17: con số 1,29 không có đường tính.** Tiêu chí: Liên kết ví dụ–toán.

Đường tính rẻ nhất đọc thẳng từ thanh trọng số. Các mẫu độc lập, nên phương sai bằng $\sigma^2$ nhân tổng bình phương trọng số. Thay câu cuối bằng: "Mẫu độc lập: phương sai tiến tới $\sigma^2(\tfrac14+\tfrac1{16}+\cdots)=\tfrac{3{,}882}3\approx1{,}29$, không về 0." Câu này ngắn hơn câu cũ. Câu trước đó nên tách rõ hai tính chất: "Kỳ vọng vẫn tiến tới $v_\pi$, nhưng mẫu mới luôn giữ nửa trọng số nên bảng dao động mãi." Câu này cho một phân biệt giữa không chệch và hội tụ ngay trên ví dụ chung.

### 4.2. Ưu tiên tiếp theo: sinh viên tự chạy được thuật toán, khung khái niệm đủ

**7. L05-2-11 và L05-2-13: hai chiều duyệt mới chỉ viết bằng chữ, chưa có lý do cho pha xuôi.** Tiêu chí: Trực quan hóa; Hiểu trực quan thuật toán.

- **Hình đề xuất cho L05-2-11** (thay công thức dãy lợi tức và câu "Lợi tức tính ngược; lần ghé đầu xét xuôi"):
  - Một dải năm ô M, N, M, N, Q.
  - Phía trên là mũi tên phải sang trái, nhãn "tính lợi tức", ghi $-10,-3,-\tfrac12,\tfrac74$. Đây là lượt bấm 1, ứng với TÍNH-LỢI-TỨC.
  - Phía dưới là mũi tên trái sang phải, nhãn "chọn lần ghé đầu". Ô $t=0$, $t=1$ nền vàng; ô $t=2$, $t=3$ viền đứt.
  - Mỗi hàng bảng hiện ra thì ô tương ứng trên dải sáng lên.
- L05-2-12 dùng lại khuôn với dải M, M, N, Q.
- **L05-2-13:** thay mục 3 bằng "Đánh dấu trong lúc duyệt ngược sẽ lấy nhầm lần ghé cuối." Rút mục 4 thành "Sang lượt mới chỉ xóa tập đã ghé." (L05-2-12 đã nói bảng được giữ.) Rút mục 2 thành "Lợi tức tính ngược từ $G_T=0$." Tổng vẫn ≤ 40. Câu này nối với mục 1 của L05-2-05: biến cố lần ghé đầu chỉ cần quá khứ, còn lần ghé cuối thì cần biết tương lai.

**8. L05-2-10: listing chưa thực hiện việc bỏ lượt bị cắt.** Tiêu chí: Từ lý thuyết đến thuật toán.

Thêm một dòng: "nếu lượt bị cắt: sang lượt kế". Cột trái lên 11 dòng, vẫn ≤ 14. Ghi nghĩa của $N$ bằng chú thích dòng 1: "▷ N: số mẫu đã dùng". Chú thích này phân biệt $N$ với $N_e(s)$ ở L05-2-04, và khớp cột $N(S_t)=2$ giữ nguyên ở hàng tự chuyển của L05-2-12.

**9. L05-2-07, L05-2-08, L05-2-09: thứ tự và bối cảnh.** Tiêu chí: Mạch dẫn dắt.

- Đổi thứ tự thành L05-2-07 → L05-2-09 → L05-2-08 → L05-2-10. Không trang nào phải sửa nội dung.
  - Sinh viên lần lượt biết dạng chung, rồi đại lượng nào đứng chỗ mục tiêu, rồi bước học nào giữ đúng trung bình.
  - Trang cuối trước listing kết thúc bằng $\alpha_n=1/n$, khớp dòng "α ← 1/N(s)".
  - Nếu giữ thứ tự cũ, cần ghi lý do ở "Quyết định".
- L05-2-08: câu nối "Với $g_n(s)$ là mẫu lần ghé đầu thứ $n$, …"; đầu cột bảng "Sau lượt, từ bảng 0".
- L05-2-07: chú giải (3) đổi thành "mục tiêu cập nhật (update target), số tính từ lượt".
- L05-2-09: nhãn phi ví dụ trên hình ghi đường tính "$\tfrac12\cdot1+\tfrac12\cdot2=\tfrac32\ne\tfrac{24}{17}$". Phần thưởng chậm 1, nhanh 2 đã có ở L05-1-06.

**10. Cả mạch: khung khái niệm thiếu bước "liên hệ thực tế".** Tiêu chí: Ý đồ của mạch.

Lần ghé đầu, mục tiêu cập nhật, bước học đều có định nghĩa, ví dụ, phi ví dụ và tính chất. Không khái niệm nào có liên hệ thực tế. Chỗ có sẵn: L05-2-03 (61/80). Thêm một câu: "Mạng giá trị AlphaGo cũng lấy mỗi ván tự chơi một thế cờ, để các mẫu không tương quan." Nguồn đã có ở L05-1-09. Câu này chỉ liên hệ cách lấy mẫu, đúng phạm vi ghi chú §1.3. Đây là ví dụ khác nhưng chỉ một dòng, nên hợp TB25.

**11. L05-2-01, L05-2-04: hai chỗ chuyển còn thiếu lý do.** Tiêu chí: Mạch dẫn dắt.

- L05-2-01:
  - Gắn "**Nhắc lại:**" trước công thức, đúng ranh giới với Bài 02.
  - Trên hình, đặt ngoặc dưới $G_0=\tfrac74$ và $G_2=-3$ với nhãn "hai mẫu của Mát". Nhãn ≤ 5 âm tiết nên không tính.
  - Sinh viên tự thấy vì sao trang sau phải định nghĩa lần ghé.
- L05-2-04:
  - Trên hình, ghi "lần ghé thứ 2, $t=2$" và "lần ghé thứ 2, $t=1$" ở hai nút Mát. Hai nhãn này cho thấy cùng $k=2$ nhưng thời điểm ngẫu nhiên.
  - Dòng trực quan: "**Trực quan.** Với chính sách cố định, phần lượt sau Mát có cùng phân phối, bất kể ghé lúc nào." Khoảng 40 âm tiết.

### 4.3. Tinh chỉnh câu chữ và tuân thủ

- **L05-2-02:**
  - "Bước 2 của lượt 1…" chạm luật "Bước <số>".
  - Sửa thành "Ở lượt 1, lần ghé Mát tại $t=2$ không là lần ghé đầu, vì xe đã ở Mát từ đầu lượt." Câu này giữ ≤ 4 ký hiệu nội dòng.
- **L05-2-06:**
  - Câu thứ hai thiếu chủ thể. Sửa thành "Monte Carlo làm như đánh giá lặp của Bài 04, nhưng lấy trung bình trên lượt thay kỳ vọng theo $p$."
  - Nếu còn chỗ trên hình, ghi khoảng cách tới $v_\pi$: 0,34 sau lượt 1, 0,79 sau lượt 2. Thêm mẫu mà sai số của một lần chạy vẫn có thể tăng; đây là trực giác cho "không chệch không có nghĩa là luôn gần".
- **L05-2-12:** "Kết luận" thêm "so với 2,18 của mô hình đếm", khoảng 40 âm tiết. Câu này khép vòng với lý do mở mạch ở L05-2-01. Chỉ nêu số trên hai lượt, không khái quát.
- **L05-2-13:** viết "Bỏ lượt bị cắt có thể làm ước lượng nghiêng về lượt ngắn", đúng mức của Tình huống 05.2.
- **L05-2-18:** viết "389 lượt từ Mát dài trung bình khoảng 3 100 bước…".
- **L05-2-20:**
  - Viết "chính sách chọn đều" thay $\pi_{\mathrm{deu}}$, để còn bốn ký hiệu nội dòng.
  - Sửa "trần 40" thành "trần 80": trang bài tập không có lời giải.
  - Đáp án kiểm lại đúng: $(\tfrac{15}8;-\tfrac94)$.

**Kiểm số.** Tôi tính lại các số trên mặt trang: $\tfrac58$, $-\tfrac{21}4$, 0,79, 0,31, $\tfrac78$, $\tfrac3{16}$, $-\tfrac{41}8$, $\tfrac72$, 3,882, 388,2, $\tfrac{18}{17}$, 1,29, $\tfrac18$ cho $T=2$ và $T=3$. Tất cả đều đúng. Đẳng thức đề xuất ở điểm 3 cũng đúng: $2+\tfrac12-\tfrac34=\tfrac74$.

## 5. Những phần nên giữ

- L05-2-02: hình hai khung ví dụ và phi ví dụ.
- L05-2-04 và L05-2-05: mệnh đề có hình rồi ý tưởng chứng minh ba mắt xích.
- L05-2-07: trục số, bốn nhãn thành phần, thay số hai dòng.
- L05-2-08: biến đổi trung bình gia tăng; phi ví dụ $\alpha=2$.
- L05-2-10 đến L05-2-12: ba thủ tục có tên; chạy tay hiện từng hàng có cả hàng "giữ".
- L05-2-15: câu nối "số lượt bằng số mẫu".
- L05-2-18: hình phân phối độ dài lượt dùng làm giới hạn có số mở mạch 3.

## 6. Câu hỏi cho tác giả

Không điểm trừ nào ở trên buộc phải trái luật cố định mới sửa được. Mọi đề xuất giữ nguyên 21 trang và tổng 72 trang. Các phần thêm đặt vào tiêu đề, công thức hiển thị, nhãn ngắn trên hình, chú thích trong `<pre>`, hoặc đổi chỗ cho chữ cũ. Còn hai điểm cần tác giả xác nhận:

1. "Monte Carlo mọi lần ghé" và "bước học hằng" là thuật toán phụ (theo NT-RL-14 cần dòng đổi được tô, một bước chạy tay, đánh giá một dòng) hay chỉ là biến thể trong phần đánh giá? Tôi chấm theo cách hiểu biến thể. Vì vậy đề xuất ở điểm 5 chỉ dùng chú thích listing và dòng $-\tfrac{19}{16}$ trên hình, không thêm trang.
2. Luật "không ghi 'Bước <số>'" có áp cho chữ "bước" chỉ thời điểm $t$ trong lượt (L05-2-02, và cụm "bước cố định $t$" ở L05-2-01) hay không? Tôi đề xuất đổi ở L05-2-02 để tránh `deck_lint.py` báo lỗi, nhưng không tính đây là điểm trừ.

## 7. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | 8 (đã qua mốc 8, chưa tới 9): lý do và đích của mạch kể lại được từ L05-2-01, L05-2-12, L05-2-18; vẫn phải đoán vì sao cần định nghĩa lần ghé (L05-2-01→02) và vì sao cần mệnh đề cho thời điểm ngẫu nhiên (L05-2-04); cả mạch không có liên hệ thực tế. |
| Hiểu trực quan thuật toán | 8,5 | 8 (đã qua mốc 8, chưa tới 9): các bước và lý do lấy trung bình kể được, khớp listing và chạy tay; lý do của pha duyệt xuôi (L05-2-10, L05-2-13) và chỗ đổi của biến thể mọi lần ghé (L05-2-16) chưa có trên trang. |
| Mạch dẫn dắt | 8 | 8: mỗi trang đẩy câu hỏi thêm một bước, nhưng còn ba chỗ chuyển thiếu lý do: mục tiêu Monte Carlo định nghĩa sau trang dùng nó (L05-2-08, L05-2-09), định lý L05-2-14 không nêu phạm vi bước học, L05-2-16 và L05-2-17 không báo trục đang đổi. |
| Trực quan hóa | 8,5 | 8 (đã qua mốc 8, chưa tới 9): hình hai khung, hai lịch sử, trục cập nhật, thanh trọng số mang ý chính; quá trình hai chiều duyệt (L05-2-11) và cách độ lệch chuẩn giảm (L05-2-15) vẫn viết bằng chữ và công thức. |
| Liên kết ví dụ–toán | 8 | 8: công thức trung tâm có nhãn, có dòng thay số và trục số; $V^{(M)}$ (L05-2-14), $\tfrac{9688}{1649}$ (L05-2-15) và 1,29 (L05-2-17) chưa có nghĩa hay đường tính trên trang. |
| Cân bằng trực giác–chứng minh | 8 | 8: mệnh đề lần ghé thứ $k$ có cả hình và ý tưởng chứng minh; tính không chệch (L05-2-14), phương sai chia $n$ (L05-2-15) và hội tụ mọi lần ghé (L05-2-16) còn thiếu lý do; câu phụ thuộc ở L05-2-03 nêu sai nguyên nhân. |
| Từ lý thuyết đến thuật toán | 8,5 | 8 (đã qua mốc 8, chưa tới 9): tính ngược, tập đã ghé và bước $1/N(s)$ đều gắn với tính chất đã nêu; bước bỏ lượt bị cắt chỉ là chú thích, và pha xuôi chưa gắn với ý "biến cố chỉ phụ thuộc quá khứ" của L05-2-05. |
