# Nhận xét của Claude CLI (thay Codex): storyboard mạch 5 "Tổng kết", Bài 05 (2026-12-30)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-05/storyboard.md` tại `db89d39` cộng thay đổi chưa commit; 11 trang (L05-4-13, L05-4-15, L05-5-00, L05-5-01, L05-5-02, L05-5-03, L05-5-04, L05-5-05, L05-5-06, L05-5-07, L05-1-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach5-2026-12-30-vong1.md`.
- Điểm: Ý đồ của mạch 8,0; Trả lời câu hỏi trung tâm 8,5; Mạch dẫn dắt 8,0; Bảng phương pháp và giới hạn 8,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 8,0; Câu hỏi tự kiểm tra 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,29).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem storyboard của mạch 5 "Tổng kết", Bài 05: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L05-5-00). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard mạch 5 "Tổng kết", Bài 05, bản sửa vòng 2

## 1. Kể lại như sinh viên

*Chỉ dựa trên mục "Mặt trang" và hình dự kiến của `L05-5-00`–`L05-5-07`.*

### 1.1. Ý đồ của phần này

Em không biết hàm động lực của môi trường. Em chỉ có các lượt sinh theo một chính sách cố định và cần ước lượng giá trị của chính sách đó (hộp ở `L05-5-04`, khối bài toán của `L05-5-01`). Bài đã cho ba cách làm. Phần tổng kết xếp chúng theo hai trục, là mục tiêu (lợi tức hay mục tiêu TD) và lúc ghi bảng, rồi nêu bảo đảm và giới hạn của từng cách. Cuối cùng phần này cho biết nên chọn cách nào theo loại dữ liệu đang có (`L05-5-00`, `L05-5-01`, `L05-5-04`).

So với vòng trước, em đã kể được ý đồ và lý do. Câu nối và dòng khóa nói rõ hai trục khác nhau.

### 1.2. Các phương pháp

**Monte Carlo lần ghé đầu tiên.**
- *Ý tưởng:* lấy lợi tức sau lần ghé đầu của mỗi trạng thái làm mục tiêu, rồi lấy trung bình.
- *Cách làm:* chờ lượt kết thúc. Với mỗi trạng thái, lấy lợi tức tính từ lần ghé đầu. Kéo giá trị trong bảng về mẫu đó với bước học 1/n, khi đó bảng thành trung bình mẫu. Dừng sau một số lượt.
- *Vì sao đúng:* lợi tức sau một lần ghé có kỳ vọng bằng $v_\pi(s)$ (`L05-5-02`, hàng 1). Vì vậy trung bình các mẫu không chệch, và phương sai giảm khi có thêm mẫu.
- *Khác phương pháp trước:* không đọc hàm động lực, chỉ dùng lợi tức quan sát được.
- **Không rút ra được từ trang chiếu:**
  - $\sigma^2$ là phương sai của đại lượng nào, $n$ đếm gì (`L05-5-01` lớp 1, `L05-5-02` hàng 2).
  - "$M$ lượt" là gì. Em còn dễ lẫn nó với trạng thái Mát $\mathrm M$ (`L05-5-03`).
  - Vì sao công thức (1) với bước $1/n$ cho đúng trung bình mẫu. Trang chỉ đặt "bước 1/n" cạnh "không chệch" (`L05-5-01`, `L05-5-03`).
  - Monte Carlo có hội tụ không: không trang nào ghi (`L05-5-02`, `L05-5-03`).

**TD(0).**
- *Ý tưởng:* sửa bảng ngay sau mỗi chuyển, không chờ hết lượt.
- *Cách làm:* quan sát một chuyển, lập "mục tiêu TD", kéo giá trị của trạng thái vừa rời về mục tiêu đó theo (1), rồi xử lý chuyển kế tiếp.
- *Vì sao đúng:* trung bình của mục tiêu TD là "một cập nhật Bellman". Khi mỗi trạng thái được cập nhật vô hạn lần với bước Robbins–Monro, bảng hội tụ về $v_\pi$ (`L05-5-02`).
- *Khác Monte Carlo:* không phải chờ hết lượt.
- **Không rút ra được từ trang chiếu:**
  - Mục tiêu TD gồm những gì. Hàng TD(0) ở `L05-5-03` chỉ ghi "(1), mỗi chuyển", không có $Y$. Hình `L05-5-01` lớp 2 chỉ có chữ. Em phải nhớ lại mạch 3 mới biết mục tiêu là phần thưởng cộng giá trị chiết khấu của trạng thái kế (`L05-5-01`, `L05-5-03`).
  - Mục tiêu TD có chệch khi bảng còn sai không, và vì sao vẫn hội tụ dù chệch (`L05-5-02`, `L05-5-03`).
  - Giới hạn "bước hằng" nghĩa là gì (`L05-5-03`).

**Cập nhật theo lô.**
- *Ý tưởng:* trên một tập lượt cố định, cộng mọi sai lệch rồi mới ghi bảng một lần, và quét lại nhiều lần.
- *Cách làm:* với mỗi trạng thái, cộng các hiệu "mục tiêu trừ giá trị đang ghi" theo (2). Ghi bảng một lần, rồi quét lại tới khi bảng "đổi ít" hoặc tới "$K$".
- *Vì sao đúng:* sửa được giới hạn "phụ thuộc thứ tự" của TD(0) (`L05-5-01`). Kết quả là "trung bình mẫu" hoặc "giá trị mô hình đếm".
- **Không rút ra được từ trang chiếu:**
  - Trong lượt quét, các $Y_i$ đọc bảng nào. Vì sao làm như vậy thì mất sự phụ thuộc thứ tự (`L05-5-03`; câu nối chỉ nói "tổng sai lệch").
  - Mục tiêu nào cho nghiệm nào. Em đoán được bằng cách loại trừ, nhưng `L05-5-01` lớp 3, ô bảo đảm ở `L05-5-03` và câu 3 ở `L05-5-04` đều không ghép cặp.
  - $K$, $n(s)$ và "cần $\alpha n(s)$ nhỏ" (`L05-5-03`).
  - Vì sao nghiệm nào gần giá trị thật hơn "phụ thuộc dữ liệu" (`L05-5-01`): trang nêu kết luận mà không nêu lý do.

Băn khoăn của vòng trước ("vì sao theo lô là phương pháp thứ ba mà dùng được cả hai mục tiêu") đã được gỡ một nửa. Câu nối ở `L05-5-01` cho em hiểu theo lô thay *lúc ghi bảng*, không thay mục tiêu. Hình chưa vẽ ra điều đó.

### 1.3. Các công thức chính

- **(1) $V(s)\leftarrow V(s)+\alpha[Y-V(s)]$** (`L05-5-03`):
  - $V(s)$ là giá trị đang ghi, $Y$ là mục tiêu, hiệu $Y-V(s)$ là sai lệch, $\alpha$ là phần sai lệch được sửa.
  - Với Monte Carlo, $Y=G_t$.
  - Với TD, $Y$ là gì: **không rút ra được từ trang chiếu** `L05-5-03`.
- **(2) $V(s)\leftarrow V(s)+\alpha\Delta(s)$, $\Delta(s)=\sum[Y_i-V(s)]$** (`L05-5-03`):
  - $\Delta(s)$ là tổng sai lệch, ghi một lần.
  - Tổng chạy trên những mẫu nào, $V(s)$ trong tổng là bảng của lúc nào: **không rút ra được từ trang chiếu** `L05-5-03`.
- **$\operatorname{Var}=\sigma^2/n$** (`L05-5-01`, `L05-5-02`): em hiểu "phương sai giảm theo số mẫu". Nghĩa của $\sigma^2$ và $n$: **không rút ra được từ trang chiếu**.
- **"Kỳ vọng mục tiêu TD = một cập nhật Bellman"** (`L05-5-02`): trung bình mục tiêu TD bằng một lần áp phép cập nhật Bellman lên bảng đang giữ cố định. Em kể được nhờ Bài 04.
- **$\alpha n(s)$** (`L05-5-03`): **không rút ra được từ trang chiếu**.

---

## 2. Đề xuất vòng trước đã thực hiện tới đâu

| Đề xuất của vòng trước | Trang | Trạng thái | Đánh giá |
|---|---|---|---|
| Dòng khóa gọi đúng đối tượng hội tụ, nêu hai mục tiêu và hai thời điểm ghi | `L05-5-00` | Đã làm | Tốt. Khóa một còn nêu tên cả hai mục tiêu. |
| Khối bài toán vẽ được: lượt đi vào bảng trống, hàm động lực bị che | `L05-5-01` | Đã làm (H25) | Tốt. |
| Đặt giới hạn trên mũi tên sang khối sau | `L05-5-01` | Đã làm | Tốt cho MC → TD → theo lô. Khối cuối chưa có mũi tên ra (mục 3.2). |
| Thu hẹp bảo đảm: "lần ghé đầu, bước $1/n$", "giá trị mô hình đếm" | `L05-5-01` | Đã làm | Tốt. `L05-5-03` lại viết "mô hình đếm", nên lỗi cũ quay lại ở trang khác. |
| Rút gọn câu nối | `L05-5-01` | Đã làm | Tốt. |
| Vẽ nội dung trong từng khối (lượt có đuôi lợi tức, một chuyển, bảng giữ nguyên và bảng gia số) | `L05-5-01` | **Chưa làm** | Đây là chỗ cần nhất để sinh viên kể lại được TD và theo lô. |
| Câu "Nghiệm nào gần giá trị thật hơn còn phụ thuộc dữ liệu." | `L05-5-01` | Đã làm (hiện dần) | Đúng ý. Trang kết luận `L05-5-04` vẫn chưa có câu này. |
| Một dòng "Giả thiết:" chung | `L05-5-02` | Đã làm | Tốt. |
| Xác suất ghé dương; nghĩa của $n(s)$ | `L05-5-02` | **Đưa xuống ghi chú diễn giả** | Không tính là đã sửa, vì người chấm và sinh viên không đọc ghi chú diễn giả. |
| Hàng phương sai mục tiêu TD có điều kiện "bảng đúng" | `L05-5-02` | Đã làm | Tốt, chặn đúng hiểu nhầm của `L05-3-15`. |
| "Mỗi trạng thái" vô hạn lần | `L05-5-02` | Đã làm | Tốt. |
| Chú giải "trung bình các mục tiêu TD cho một cập nhật Bellman" | `L05-5-02` | Đã làm, thành ô bảng | Tốt. |
| Chú giải "phương sai một mẫu giảm theo số mẫu" | `L05-5-02` | Chưa làm | $\sigma^2$ vẫn chưa có nghĩa. |
| Câu "với bước $1/n$, cập nhật cho đúng trung bình mẫu" (quan hệ tổng quát–riêng) | `L05-5-02`/`03` | Chưa làm | Xem mục 3.4. |
| Giảm ký hiệu nội dòng xuống ≤ 4 | `L05-5-02`, `L05-5-03` | Một phần | Từ 12 xuống khoảng 7 ở `L05-5-02`, khoảng 5 ở `L05-5-03`. Vẫn vượt trần. |
| Đưa cột "Bảo đảm" trở lại bảng phương pháp | `L05-5-03` | Đã làm | Tốt. Bảng đã đủ bốn trục của TB32. |
| Hai dòng công thức (1), (2) | `L05-5-03` | Đã làm | Tốt. Thiếu chú giải "giữ bảng suốt lượt quét". |
| Điều kiện dừng có ngân sách lượt quét | `L05-5-03` | Một phần | Ô "đổi ít, $K$" là cụm cụt, $K$ chưa có nghĩa. |
| Tách điều kiện chọn phương pháp khỏi điều kiện của bảo đảm | `L05-5-04` | Đã làm | Tốt. Ba câu dạng "Nếu …, …". |
| Nêu nghiệm theo lô nào ứng với mục tiêu nào | `L05-5-04` | **Chưa làm** | Mục "Quyết định" ghi là đã làm, nhưng mặt trang không có. |
| Câu 2 hỏi "điều kiện đủ" | `L05-5-05` | Đã làm | Tốt. |
| Nguồn bài tập lên tiêu đề cột | `L05-5-06` | Đã làm | Tốt. |

**Tóm lại:** phần câu chữ và khung bảng đã sửa tốt. Phần *làm cho thấy được* (hình bên trong từng khối, nghĩa của ký hiệu) phần lớn còn nằm ở ghi chú diễn giả hoặc chưa làm. Đây là lý do mục 1 còn những chỗ không kể lại được.

---

## 3. Góp ý từng trang

### 3.1. `L05-5-00`: tinh chỉnh

*Tiêu chí: Ý đồ của mạch.*

Ba dòng khóa đạt NT-RL-18. Còn một chỗ: khóa một nói "hai thời điểm ghi bảng". Sinh viên đọc giới hạn "chờ hết lượt" của Monte Carlo ở `L05-5-01` dễ đếm thành ba thời điểm (cuối lượt, sau mỗi chuyển, cuối lượt quét). Nên viết "ghi sau từng mẫu hay sau cả lượt quét" để khớp với hai dòng (1), (2) của `L05-5-03`.

### 3.2. `L05-5-01`: trang còn nhiều chỗ trống, nên dùng để giải nghĩa

*Tiêu chí: Ý đồ của mạch; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Bảng phương pháp và giới hạn.*

Trang này đo 24 âm tiết trên trần 80. Đây là trang duy nhất của mạch còn chỗ. `L05-5-02`, `L05-5-03`, `L05-5-04` đều đã ở 77–80. Vì vậy phần lớn những chỗ "không rút ra được" ở mục 1 nên sửa bằng hình ở trang này, không nhồi thêm vào hai bảng.

**Hình đề xuất** (giữ `figure.trace-stack`, 820 px, nền và ba lớp; không dùng số của xe đua):

- **Nền, khối bài toán:** giữ như H25.
- **Lớp 1, Monte Carlo:**
  - Trong khối, vẽ một lượt dạng chuỗi ô tròn, kết thúc ở ô vuông. Tô nền vàng #FFE9A8 cho ô ghé đầu, có ngoặc trên phần đuôi ghi "lợi tức sau lần ghé đầu".
  - Viền liền ghi "bước 1/n: trung bình mẫu, không chệch, hội tụ".
  - Thay "phương sai $\sigma^2/n$" bằng "phương sai một mẫu $\sigma^2$, chia cho số mẫu $n$". Sau đó ký hiệu ở `L05-5-02` mới có nghĩa.
  - Mũi tên nét đứt sang TD ghi "chờ hết lượt" (giữ nguyên).
- **Lớp 2, TD(0):**
  - Vẽ một chuyển $s\to s'$ có phần thưởng trên cạnh và ô giá trị của $s'$. Nhãn tím: "mục tiêu: thưởng + $\gamma$ · giá trị nơi đến".
  - Viền liền ghi "chệch khi bảng sai, vẫn hội tụ về $v_\pi$ với bước Robbins–Monro". Câu này nối độ chệch của *mục tiêu* với sự hội tụ của *dãy bảng*, là chỗ nối mà vòng trước đã nêu là còn thiếu.
  - Mũi tên nét đứt sang theo lô ghi "kết quả phụ thuộc thứ tự lượt".
- **Lớp 3, cập nhật theo lô:**
  - Vẽ bảng $V$ có biểu tượng khóa, ghi "giữ nguyên cả lượt quét". Nhiều mũi tên nhỏ từ các mẫu đi vào một ô $\Delta$, rồi một mũi tên "ghi một lần" sang bảng mới.
  - Hai làn đầu ra: "mục tiêu lợi tức → trung bình mẫu" và "mục tiêu TD → giá trị mô hình đếm".
  - Hai đường mảnh nối ngược từ hai làn về khối Monte Carlo và khối TD, ghi "cùng mục tiêu". Sinh viên thấy ngay theo lô đổi *lúc ghi bảng*, không đổi mục tiêu.
  - Giới hạn "lưu dữ liệu" giữ nét đứt.
  - Thêm một mũi tên nét đứt đi ra mép phải, không có khối đích, ghi "chỉ đánh giá một chính sách cố định". Luật cho phép nêu giới hạn này vì không có tên hay số bài sau. `storyboard-chung.md`, liên kết 4 → 5, đã ghi ý này ở "mặt trang `L05-5-01`, bảng `L05-5-03`", nhưng hai mặt trang đó hiện không có.
- **Câu hiện dần cuối:** giữ "Nghiệm nào gần giá trị thật hơn còn phụ thuộc dữ liệu."

Ước lượng thêm khoảng 35 âm tiết nhãn, tổng khoảng 60, dưới trần 80. Trang không có phần tử mới.

### 3.3. `L05-5-02`: bảng kết quả

*Tiêu chí: Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Mạch dẫn dắt.*

1. **Thiếu cập nhật theo lô.** Mặt trang có năm hàng trong hai nhóm (Monte Carlo, TD(0)). Mục "Số đếm" và "Quyết định" lại ghi "hai miền bước học theo lô ở hai hàng riêng", "ba nhóm hiện dần". Kết quả là điều kiện bước học của theo lô, một trong ba giả thiết mà đề bài yêu cầu giữ đúng, không còn ở bảng kết quả. Nó chỉ còn ô "cần $\alpha n(s)$ nhỏ" ở cột *Giới hạn* của `L05-5-03`, mà đó là một điều kiện, không phải giới hạn. Cách sửa không tốn chỗ ở trang này: viết điều kiện bằng lời trong ô bảo đảm ở `L05-5-03` ("hội tụ khi bước đủ nhỏ") và trên nhãn lớp 3 của `L05-5-01`. Rồi sửa mục "Quyết định" cho khớp.
2. **Hàng 1 thiếu điều kiện xác suất ghé dương và còn hai ký hiệu $k$.** Đổi "Mẫu sau lần ghé thứ $k$ | có lần ghé thứ $k$" thành "Lợi tức sau một lần ghé | lần ghé có xác suất dương". Số âm tiết tăng khoảng 1, bớt 2 ký hiệu nội dòng, và đưa điều kiện của Mệnh đề 05.4 trở lại mặt trang.
3. **Độ chệch của mục tiêu TD không được nói ra.** Dòng khóa hai hứa "độ chệch … của các phương pháp". Bảng chỉ có độ chệch của Monte Carlo. Nếu `L05-5-01` lớp 2 mang câu "chệch khi bảng sai" như mục 3.2, trang này không cần thêm chữ.
4. **Ký hiệu nội dòng.** Sau hai sửa trên còn khoảng 5 ký hiệu: $\gamma<1$, $v_\pi(s)$, $\alpha_n=1/n$, $\sigma^2/n$, $v_\pi$. Viết "$\gamma<1$" ở dòng Giả thiết thành "chiết khấu nhỏ hơn 1" (thay ký hiệu bằng chữ, không trái luật) thì về đúng 4.

### 3.4. `L05-5-03`: bảng phương pháp

*Tiêu chí: Bảng phương pháp và giới hạn; Liên kết ví dụ–toán.*

Bảng đã có đủ quy tắc, dữ liệu, bảo đảm và giới hạn. Còn năm chỗ cần sửa:

- **Hàng TD(0) thiếu mục tiêu.** "(1), mỗi chuyển" không cho biết $Y$. Vì vậy "hai loại mục tiêu" của dòng khóa một chỉ hiện ra một loại. Thay bằng "(1), $\tC Y=\tA{R_{t+1}}+\tB\gamma\,\tD{V(S_{t+1})}$". Cột dữ liệu đã có "từng chuyển", nên chữ "mỗi chuyển" thừa.
- **Quan hệ tổng quát–riêng.** Hàng Monte Carlo nên ghi "(1), $\tC Y=G_t$, $\alpha_n=1/n$". Sinh viên thấy trung bình mẫu là trường hợp riêng của (1), và bảo đảm "không chệch" gắn với đúng bước học đó, khớp câu hỏi `L05-2-19`.
- **Cụm cụt và ký hiệu chưa có nghĩa.**
  - "$M$ lượt" (in nghiêng, dễ lẫn với Mát $\mathrm M$ in đứng) đổi thành "đủ số lượt".
  - "đổi ít, $K$" đổi thành "bảng đổi ít hoặc hết lượt quét".
  - "thứ tự; bước hằng" đổi thành "kết quả phụ thuộc thứ tự lượt". "Bước hằng" không dẫn tới cải tiến kế tiếp, vì cập nhật theo lô cũng dùng bước hằng. Ý này đã có ở mạch 3.
  - "mô hình đếm" ở ô bảo đảm đổi thành "nghiệm tùy mục tiêu" (cặp ghép mục tiêu với nghiệm nằm ở `L05-5-01` lớp 3) hoặc "giá trị mô hình đếm", cho khớp `L05-5-00` và `L05-5-01`.
- **Giới hạn của hàng cuối.** Đổi "lưu dữ liệu; cần $\alpha n(s)$ nhỏ" thành "chỉ đánh giá một chính sách cố định". Đây là giới hạn mở bước kế tiếp. "Lưu dữ liệu" vẫn còn trên hình `L05-5-01`.
- **Câu nối.** Đổi "Mỗi lần ghi, bảng sửa một sai lệch hoặc tổng sai lệch:" thành "(1) ghi sau từng mẫu; (2) giữ bảng suốt lượt quét:" (khoảng 10 chữ). Câu mới nói ra điều làm mất sự phụ thuộc thứ tự.

Sau các sửa trên, ký hiệu nội dòng còn khoảng 3 ($G_t$, $\alpha_n$, mục tiêu TD). Số âm tiết gần như không đổi so với 77 vì bỏ $M$, $K$, $n(s)$. Cần đo lại. Nếu vượt 80, rút "hội tụ" ở ô Monte Carlo, vì ý này đã có ở `L05-5-01`.

Mục "Số đếm" của trang còn hai câu cũ: 'Ô mục tiêu … thêm "cộng dồn"' và 'Cột bảo đảm nằm ở bảng trước'. Mục "Quyết định" ghi 'Ô "bước hằng lệch"' trong khi mặt trang ghi "bước hằng". Nên dọn để người dựng trang không làm theo bản cũ.

### 3.5. `L05-5-04`: trả lời câu hỏi trung tâm

*Tiêu chí: Trả lời câu hỏi trung tâm.*

Hộp khớp câu hỏi ở `L05-1-10`. Ba câu đều định tính, có điều kiện và không dùng số của ví dụ. Còn ba chỗ thiếu:

- **Tính Markov** là giả thiết tách Monte Carlo với TD, nhưng không có trên trang kết luận. Nó chỉ nằm ở dòng Giả thiết của `L05-5-02`.
- **Lượt bị cắt** là điều kiện chọn TD mạnh nhất, và câu 3 của `L05-5-05` kiểm đúng điều này. Câu 2 hiện chỉ nói "cần cập nhật sau mỗi chuyển".
- Mục "Quyết định" ghi có "câu cuối chặn cách đọc cải tiến sau luôn chính xác hơn" và "nhánh theo lô nêu nghiệm nào ứng với mục tiêu nào". Mặt trang không có cả hai.

Đề xuất câu 2, khoảng 19 âm tiết thay cho 15: "Nếu trạng thái Markov và lượt bị cắt hay cần cập nhật ngay, TD(0) hội tụ với bước Robbins–Monro." Để bù khoảng 4 âm tiết, rút câu 3 thành "Nếu chỉ có tập lượt cố định, quét theo lô; nghiệm tùy mục tiêu." Cặp ghép mục tiêu với nghiệm đã được vẽ ở `L05-5-01`. Cách khác: giữ câu 3 và bỏ "hay cần cập nhật ngay". Ý cập nhật sau mỗi chuyển đã có ở cột dữ liệu của `L05-5-03`. Sau đó sửa mục "Quyết định" cho khớp mặt trang.

### 3.6. `L05-5-05`: câu hỏi tự kiểm tra

*Tiêu chí: Câu hỏi tự kiểm tra.*

Ba câu chia việc tốt: câu 1 kiểm tính Markov, câu 2 kiểm độ chệch của mục tiêu TD với "điều kiện đủ", câu 3 là câu vận dụng cho lượt bị cắt. Còn hai tinh chỉnh:

- Câu 3 "Mọi lượt bị cắt: dùng cách nào, giả thiết gì?" hơi cụt. Trang ở 40/40, nên viết "Mọi lượt bị cắt. Chọn cách nào, cần giả thiết gì?", số âm tiết gần như không đổi.
- Không câu nào kiểm hai nghiệm theo lô (mục tiêu học tập 5). Câu ôn 2 của ghi chú ("TD theo lô luôn gần $v_\pi$ hơn …?") kiểm đúng điều kiện ranh giới "không khẳng định TD tốt hơn MC". Nếu muốn, có thể dùng câu này thay câu 2, vì câu 2 trùng phần với hàng 3–4 của `L05-5-02`. Không bắt buộc, vì `L05-4-12` đã kiểm theo lô.

### 3.7. `L05-5-06`, `L05-5-07`

Đạt yêu cầu. Ô trống "Bài trong tệp bài tập" ở hàng 4 là đúng thực tế (xem câu hỏi cho tác giả).

---

## 4. Trình tự NT-RL-14 và ranh giới

**Mười bước.** Bản đồ ở `storyboard-chung.md` mục 1.5 không đổi so với vòng trước, và vẫn đúng thứ tự:

- bài toán `L05-1-05` → ví dụ xe đua với chính sách chọn đều, $\gamma=\tfrac12$, `L05-1-06`–`08` → ứng dụng có nguồn `L05-1-09`;
- tính chất `L05-2-01`–`05` → ý tưởng có tính tay `L05-2-06` → listing `L05-2-10` → chạy tay `L05-2-11`, `12` → cài đặt `L05-2-13` → đánh giá `L05-2-14`–`18`;
- cải tiến TD(0): giới hạn có số `L05-3-01`, chạy tay `L05-3-08`, `09`, đánh giá riêng `L05-3-11`–`14`;
- cải tiến theo lô: giới hạn có số $1{,}36$ ở `L05-4-01`;
- câu hỏi `L05-2-19`, `L05-3-15`, `L05-4-12`; bài tổng hợp có lời giải ở `L05-4-13`–`15`, cuối mạch nội dung cuối.

Mạch 5 đi đúng thứ tự TB32: sơ đồ neo → bảng → trả lời → câu hỏi → bài tập → tài liệu. Trang không có số của ví dụ, không có mã nội bộ hay "Bước k".

**Điểm trừ "Mạch dẫn dắt" trong mạch 5:**

- `L05-5-02` → `L05-5-03`: theo lô vắng mặt ở bảng kết quả, rồi xuất hiện ở bảng phương pháp mà không có giả thiết. Đây là bước nhảy.
- Mục "Số đếm"/"Quyết định" của `L05-5-02`, `L05-5-03`, `L05-5-04` và liên kết 4 → 5 ở `storyboard-chung.md` mô tả những thứ không có trên mặt trang. Đây là rủi ro khi dựng trang.

**Ranh giới với Bài 02–04:**

- Mạch không định nghĩa lại $T_\pi$, phương trình Bellman hay tính co. "Một cập nhật Bellman" là nhắc lại đúng mức.
- Không có câu "TD tốt hơn MC". Điều kiện "phụ thuộc dữ liệu" có ở `L05-5-01`.
- Giả thiết lượt kết thúc và điều kiện Robbins–Monro có trên mặt trang. Điều kiện bước học theo lô và tính Markov trên trang kết luận còn thiếu (mục 3.3, 3.5).

---

## 5. Câu hỏi cho tác giả

Không điểm trừ nào chỉ sửa được bằng cách trái luật cố định. Các sửa ở mục 3 giữ nguyên tám trang và 13 phút. Chúng chuyển phần giải nghĩa sang `L05-5-01`, trang còn chỗ, và không thêm số liệu ví dụ.

Có một câu hỏi không tính điểm: tệp bài tập chưa có bài nào cho cập nhật theo lô (ô trống ở `L05-5-06`). Tác giả có muốn thêm một bài như 05.16 vào `exercises.md` không? Thêm bài vào tệp không cần thêm trang deck.

---

## 6. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: `L05-5-00`, `L05-5-01` cho thấy mục đích và hai trục khác nhau, nhưng kể lại mục tiêu TD và cách ghi bảng theo lô còn phải dựa vào kiến thức ngoài trang (`L05-5-01`, `L05-5-03`). |
| Trả lời câu hỏi trung tâm | 8,5 | Giữa mốc 8 và 9: `L05-5-04` trả lời định tính, có điều kiện, khớp hộp ở `L05-1-10`, nhưng thiếu tính Markov và tình huống lượt bị cắt, và chưa ghép mục tiêu với nghiệm theo lô. |
| Mạch dẫn dắt | 8 | Mốc 8: thứ tự NT-RL-14 và TB32 đúng, còn bước nhảy `L05-5-02` → `L05-5-03` vì theo lô không có hàng kết quả, và mục "Quyết định" lệch mặt trang ở ba trang. |
| Bảng phương pháp và giới hạn | 8 | Mốc 8: `L05-5-03` đủ bốn trục và ba phương pháp, nhưng hàng TD(0) thiếu mục tiêu, và giới hạn của hàng cuối ("cần $\alpha n(s)$ nhỏ") không mở bước kế tiếp. |
| Liên kết ví dụ–toán | 7,5 | Giữa mốc 7 và 8: (1), $Y=G_t$, "một cập nhật Bellman" đã có nghĩa, nhưng $\sigma^2$, $n$, $M$, $K$, $n(s)$ và tổng trong $\Delta(s)$ chưa có nghĩa trên trang (`L05-5-01`–`L05-5-03`). |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: Monte Carlo và TD có chuỗi lý do qua các hàng của `L05-5-02`, còn hai nghiệm theo lô và "phụ thuộc dữ liệu" chỉ nêu kết luận, không có lý do. |
| Câu hỏi tự kiểm tra | 9 | Mốc 9: `L05-5-05` có câu khái niệm (Markov, điều kiện đủ để không chệch) và câu vận dụng (lượt bị cắt), mỗi câu kiểm một giả thiết; chỉ còn tinh chỉnh câu chữ. |
