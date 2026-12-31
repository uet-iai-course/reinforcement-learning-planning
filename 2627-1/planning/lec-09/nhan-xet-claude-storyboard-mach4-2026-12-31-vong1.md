# Nhận xét của Claude CLI (thay Codex): storyboard mạch 4 "Học trực tiếp chính sách: REINFORCE", Bài 09 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-09/storyboard.md` tại `16a5b32` cộng thay đổi chưa commit; 14 trang (L09-4-00, L09-4-01, L09-4-02, L09-4-03, L09-4-04, L09-4-05, L09-4-06, L09-4-07, L09-4-08, L09-4-09, L09-4-10, L09-4-11, L09-4-12, L09-4-13).
- Điểm: Ý đồ của mạch 7,5; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,5; Trực quan hóa 7,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 4 "Học trực tiếp chính sách: REINFORCE", Bài 09: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

Hãy phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14) cho bài này theo mười bước, theo các yêu cầu dưới đây.

Mạch mở đầu nêu:
- giới hạn mà Bài 08 để lại: mục tiêu DQN lấy cực đại trên giá trị ước lượng nên chệch lên; chính sách tham lam theo $Q$ đổi hành động đột ngột và chỉ chọn được chính sách tất định;
- hai bài toán: (1) một mục tiêu bootstrap không chệch lên khi giá trị ước lượng có sai số; (2) học trực tiếp một chính sách tham số hóa khả vi $\pi_\theta$ cực đại hóa $J(\theta)=\mathbb E_{\pi_\theta}[G_0]$ từ các lượt do chính nó sinh, không có mô hình;
- ví dụ chung là xe đua của Bài 08 (Mát, Nóng, Quá nhiệt; chậm, nhanh), $\gamma=\tfrac12$, quan sát là mức nóng, tiếp nối Ví dụ 08.11;
- ứng dụng thực tế có nguồn (DQN kép trên Atari, van Hasselt và cộng sự 2016; mạng chính sách của AlphaGo, Silver và cộng sự 2016).

Phần lõi:
- **Bài toán 1:** tính chất có số trên ví dụ: độ chệch của phép cực đại $\beta\ge0$ trên ước lượng không chệch, ước lượng kép không chệch lên. **Thuật toán chính** DQN kép đi vòng đầy đủ các bước 5–8: ý tưởng với một cập nhật tính tay → listing → chạy tay hiện dần → cài đặt → đánh giá (chi phí, kết quả Atari, phạm vi: không bảo đảm hết chệch lên). **Cải tiến** Q-learning kép đi vòng rút gọn.
- **Bài toán 2:** chính sách softmax theo sở thích tuyến tính, hàm mục tiêu $J$, hàm điểm, định lý gradient chính sách (giả thiết đúng như ghi chú) với kiểm số trên ví dụ. **Thuật toán chính** REINFORCE đi vòng đầy đủ: ý tưởng → listing → chạy tay hiện dần → cài đặt → đánh giá (không chệch, phương sai lớn, chi phí, hội tụ chỉ theo nghĩa tối ưu ngẫu nhiên tới điểm dừng).

Mỗi mạch nội dung có một "Câu hỏi:". Bài tập tổng hợp có "Lời giải:" và đặt ở cuối mạch nội dung cuối.

Yêu cầu chung của tác giả:
- bìa không có câu luận điểm;
- dòng khóa của trang tiêu đề mạch nêu kiến thức thu được sau mạch;
- mỗi khái niệm mới đi theo khung: định nghĩa → ví dụ → phi ví dụ (vi phạm đúng một thuộc tính của định nghĩa) → tính chất → liên hệ thực tế;
- nói rõ quan hệ tổng quát–riêng, dùng chữ "trường hợp riêng": mục tiêu DQN là trường hợp riêng của mục tiêu DQN kép khi $\theta^-=\theta$; softmax theo sở thích tuyến tính là trường hợp riêng của chính sách tham số hóa;
- mọi câu trên mặt trang đủ nghĩa và có bối cảnh, không có cụm cụt;
- không có mã nội bộ hay huy hiệu số;
- mọi tên được giải thích ở lần dùng đầu.

Ranh giới:
- Với Bài 08: chỉ nhắc lại DQN, bộ nhớ phát lại, mạng mục tiêu, Ví dụ 08.11; không định nghĩa lại.
- Với Bài 10: đường cơ sở, tác tử–phê bình, TRPO, PPO thuộc Bài 10; Bài 09 chỉ nêu phương sai lớn của REINFORCE như một giới hạn mở và gọi tên "đường cơ sở".
- Giả thiết phải đúng như ghi chú: DQN kép không có bảo đảm hội tụ tổng quát và không bảo đảm hết chệch lên vì $\theta^-$ là bản sao trễ của $\theta$; Mệnh đề về ước lượng kép cần hai bản độc lập; REINFORCE cần lượt do $\pi_\theta$ hiện tại sinh.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L09-4-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo rà storyboard mạch 4 "Học trực tiếp chính sách: REINFORCE" (Bài 09)

Tôi đã đọc mạch 4 trong `storyboard-mach.md`, phần chung trong `storyboard-chung.md`, và các mục §1, §3.1–3.4, §4, "Tình huống 09.2", "Bài tập 09.9–09.11", "Đọc thêm" của `ghi-chu.md`. Số trên trang khớp với ghi chú. Chỉ có một lỗi ký hiệu, ở L09-4-13.

---

## 1. Kể lại như sinh viên

*(Chỉ dựa vào mục "Mặt trang" và hình dự kiến của L09-4-00 đến L09-4-13.)*

### 1.1 Ý đồ của mạch

Mạch này biến định lý gradient chính sách thành một thuật toán, REINFORCE. Mỗi lượt chạy chính sách cho một ước lượng của gradient. Thuật toán đi một bước lên theo ước lượng đó, rồi xét ba điều: ước lượng có chệch không, phân tán bao nhiêu, và hội tụ về đâu. Mạch đi từ công thức $\widehat g$ (L09-4-01) tới kết luận: không chệch nhưng phương sai lớn, và bỏ $\gamma^t$ thì chệch.

- **Vì sao phải lấy mẫu thay vì tính thẳng kỳ vọng:** không rút ra được từ trang chiếu (L09-4-01). Câu "Lấy mẫu kỳ vọng của định lý bằng một lượt" không nói kỳ vọng ấy không tính được vì không biết $p$. Nó cũng không nhắc giới hạn của sai phân hữu hạn, là cần $d+1$ giá trị $J$, mỗi giá trị tốn nhiều lượt.
- **REINFORCE giải bài toán 2 tới đâu:** không rút ra được từ trang chiếu (L09-4-09, L09-4-13). Mạch 1 nói chính sách tham lam chỉ đạt $J\le2$. Mạch 4 có $J$ lên $2{,}24$ sau $1\,000$ lượt nhưng không đặt con số này cạnh $2$ và $2{,}29$. Vì vậy sinh viên không thấy câu trả lời cho bài toán 2.
- **"Không cần mô hình":** không rút ra được từ trang chiếu (L09-4-01). Mạch 4 không có câu nào nói $\widehat g$ chỉ cần dữ liệu của lượt và công thức của $\pi_\theta$.

### 1.2 Thuật toán REINFORCE

- **Ý tưởng trong một câu:** chạy hết một lượt bằng chính sách hiện tại, cộng các số hạng "lợi tức chiết khấu nhân hàm điểm" thành $\widehat g$, rồi đi một bước $\theta\leftarrow\theta+\alpha\widehat g$.
- **Các bước kể bằng lời** (theo L09-4-03, L09-4-04):
  1. Chạy một lượt, mỗi bước rút hành động ngẫu nhiên theo chính sách.
  2. Hết lượt, tính lợi tức ngược từ cuối lượt về đầu.
  3. Ở mỗi bước, nhân lợi tức chiết khấu với hàm điểm của hành động đã làm, rồi cộng lại. Mọi hàm điểm tính tại cùng một tham số.
  4. Cộng $\alpha$ lần tổng đó vào tham số. Lặp lại cho lượt sau.
- **Vì sao từng bước làm được việc của nó:**
  - Bước 1 phải rút ngẫu nhiên, không lấy `argmax`. Lý do: không rút ra được từ trang chiếu (L09-4-05). Trang ghi "không `argmax`" mà không nói rằng lấy cực đại làm lượt không còn do $\pi_\theta$ sinh, và khi đó mất tính không chệch.
  - Tham số phải giữ nguyên trong lượt. Lý do: không rút ra được từ trang chiếu (L09-4-05). Trang chỉ ghi "$\theta$ giữ nguyên trong lượt".
  - Bước 3 tăng xác suất của hành động có lợi tức dương. Ý này không rút ra được từ trang chiếu (L09-4-01, L09-4-02):
    - chú giải chỉ gọi $\psi_\theta$ là "hàm điểm", không nói đó là hướng tăng xác suất của $A_t$;
    - dòng "Trực quan." chỉ có nửa "lợi tức âm giảm xác suất".
  - Ở lượt 2, mọi lợi tức đều âm mà $J$ vẫn tăng. Sinh viên sẽ hỏi: mọi hành động đều bị giảm xác suất thì chính sách đổi theo hướng nào? Trang không trả lời (L09-4-02). Câu trả lời là chiều của $\Delta$: hai tọa độ luôn đối nhau, và chỉ hiệu $\Delta$ quyết định chính sách.
  - Ước lượng đúng về trung bình: rút ra được từ L09-4-06, có dòng "vì $\widehat g$ là đại lượng trong kỳ vọng của định lý".
- **Khớp listing và chạy tay:** bảng L09-4-04 có các cột $G_t$, $\psi_t$ nhưng không ghi cột nào ứng với hàm con nào. Phần đó nằm ở ghi chú diễn giả. Sinh viên chỉ đoán được rằng cột $G_t$ là kết quả của TÍNH-LỢI-TỨC.
- **Khác phương pháp trước ở đâu:**
  - So với "Monte Carlo gradient" (L09-4-01): trang nêu chỗ khác (hướng $\psi_\theta$, chiều tăng $J$) nhưng không nêu chỗ giống, và không nhắc Monte Carlo gradient là gì. Không rút ra được từ trang chiếu.
  - So với DQN kép: L09-4-13(d) nêu "không bootstrap ↔ bootstrap", rút ra được.
  - So với bộ nhớ phát lại: L09-4-06 có phi ví dụ "lượt của $\theta$ cũ" nhưng không nói vì sao phải bỏ lượt cũ và bỏ thì được gì. Không rút ra được từ trang chiếu.
- **Hàm mất mát thay thế (L09-4-05):** trang không nói vì sao có dấu trừ (thư viện hạ gradient), vì sao $G_t$ là hằng, và rằng giá trị $L$ không đo chất lượng chính sách. Không rút ra được từ trang chiếu.
- **Biến thể bỏ $\gamma^t$ (L09-4-08):**
  - Nó làm gì: rút ra được.
  - Vì sao nó chệch: không rút ra được từ trang chiếu. Bỏ $\gamma^t$ thì mọi lần ghé được đếm như nhau, nên Nóng nặng hơn Mát so với trọng số đúng.
  - Hệ quả là nó dừng sai chỗ, ở $\Delta\approx-1{,}71$ thay cho đỉnh $-1{,}27$: không rút ra được từ trang chiếu.

### 1.3 Công thức chính

| Công thức | Thành phần, đo gì, làm gì | Chỗ không kể lại được |
|---|---|---|
| $\theta\leftarrow\theta+\alpha\widehat g$, $\widehat g=\sum_t\gamma^tG_t\psi_\theta(S_t,A_t)$ (L09-4-01, thay số ở L09-4-02) | $G_t$: lợi tức từ bước $t$. Dấu của nó quyết định tăng hay giảm xác suất của $A_t$ (chỉ có nửa "âm thì giảm"). $\alpha$: bước học. Dòng thay số $(3;-3)\to(\tfrac34;-\tfrac34)$ đủ. | Vì sao nhân $\gamma^t$: không rút ra được từ trang chiếu (L09-4-01; trang chỉ ghi "trọng số bước $t$"). $\psi_\theta$ đo gì: không rút ra được (L09-4-01). Giá trị $\psi_t$ ở bảng L09-4-02 lấy từ mạch 3, trang không nhắc lại. $J$: $1{,}41\to2{,}28$ không có đường tính (L09-4-02). |
| $\mathbb E[\widehat g]=\nabla J(\theta)$ (L09-4-06) | Trung bình của $\widehat g$ trên mọi lượt của chính sách hiện tại bằng gradient. | Số $\tfrac{414}{289}$ không có nguồn trên trang (đã tính ở Ví dụ 09.10, mạch 3). |
| Độ lệch chuẩn $2{,}355$, $27\%$ (L09-4-07) | Độ phân tán của $\widehat g$, và tỉ lệ lượt đẩy ngược gradient. | Trang không cho biết hai số này tính chính xác trên toàn bộ phân phối lượt hay bằng mô phỏng. "$\pi_0$" chưa giải thích. Trang không đặt $2{,}355$ cạnh $1{,}43$. "Lượt ngắn" trên hình chưa nêu là lượt nào. |
| $\sum_tG_t\psi_t$, kỳ vọng $(11;-11)$, $(8{,}86;-8{,}86)$ (L09-4-08) | Ước lượng khi bỏ $\gamma^t$, và hai giá trị kỳ vọng của nó. | Vì sao chệch, và chệch thì dừng ở đâu: không rút ra được từ trang chiếu. |
| $\sum_k\alpha_k=\infty$, $\sum_k\alpha_k^2<\infty$ (L09-4-09) | Điều kiện của bước học. | Mỗi vế làm gì: không rút ra được từ trang chiếu (L09-4-09). Vế đầu cho đi đủ xa, vế sau làm nhiễu tắt dần. Listing L09-4-03 dùng $\alpha$ cố định, trang hội tụ đòi $\alpha_k$ giảm dần, và không có câu nào nối hai chỗ. "Điểm dừng" chưa giải thích là $\nabla J=0$, và vị trí của nó trên xe đua chưa nêu. |
| $L=-\sum_t\gamma^tG_t\log\pi_\theta$ (L09-4-05) | Hàm mất mát mà thư viện hạ. | Dấu trừ, vì sao $G_t$ hằng, và việc $-\nabla L=\widehat g$: không rút ra được từ trang chiếu. |
| $O(Td)$ (L09-4-09) | Chi phí của một lượt. | Trang không nói $T$ là số bước, $d$ là số tham số. Câu "dùng một lần" không có lý do. |

---

## 2. Kiểm trình tự NT-RL-14 (mười bước) cho REINFORCE

| Bước | Trang | Kết quả |
|---|---|---|
| 1. Bài toán | L09-1-08, L09-1-12 | Có ở mạch 1. Mạch 4 không nhắc lại bài toán 2 ở chỗ mở hay chỗ đóng mạch. |
| 2. Ví dụ | L09-1-09 | Có. |
| 3. Ứng dụng có nguồn | L09-1-10 (AlphaGo) | Có ở mạch 1. Mạch 4 không có dòng liên hệ thực tế nào cho REINFORCE. |
| 4. Tính chất | L09-3-01 đến L09-3-13 | Có ở mạch 3. Giới hạn có số của công cụ trước (sai phân hữu hạn, L09-3-05) không được nhắc ở L09-4-01. **Lệch:** chỗ chuyển sang ý tưởng thiếu lý do. |
| 5. Ý tưởng và một cập nhật tính tay | L09-4-01, L09-4-02 | Có. Thiếu lý do lấy mẫu, nghĩa của $\psi_\theta$, và chỗ giống Monte Carlo gradient. |
| 6. Listing, rồi chạy tay hiện dần ngay sau | L09-4-03, L09-4-04 | Có, đúng thứ tự. Các bước của listing chưa gắn với giả thiết. |
| 7. Cài đặt (không mã) | L09-4-05 | Có. Mỗi điểm thiếu "vì sao". Thiếu điểm "không dùng lại lượt cũ" của Nhận xét 09.24. |
| 8. Đánh giá: điểm bất động, điều kiện hội tụ, chệch–phương sai, chi phí | L09-4-06 đến L09-4-09 | Chệch, phương sai, chi phí và điều kiện hội tụ có đủ. **Lệch:** (a) trang chưa nêu điểm dừng trên ví dụ ($\Delta\approx-1{,}27$, $J\approx2{,}29$); hình L09-4-07 chỉ ghi "vượt đỉnh". (b) Nói về độ chệch bị tách đôi: L09-4-06 không chệch, rồi L09-4-07 phương sai, rồi L09-4-08 lại quay về độ chệch. |
| 9. Cải tiến | — | Không có. Theo ranh giới của tác giả, đường cơ sở thuộc Bài 10, nên không trừ điểm. Giới hạn mở (phương sai lớn buộc bước học nhỏ) mới chỉ ngầm ở L09-4-09. |
| 10. Câu hỏi, bài tập | L09-4-10, L09-4-11, bài tổng hợp L09-4-12 và L09-4-13 | Đủ. Bài tổng hợp ở cuối mạch nội dung cuối. Tiêu đề hai trang cần chỉnh (mục 4). |

---

## 3. Kiểm các yêu cầu chung của tác giả

- **Dòng khóa L09-4-00:** cả bốn cụm là kiến thức thu được. Thiếu giả thiết then chốt "chỉ dùng lượt do chính sách hiện tại sinh" và kết quả "hội tụ tới điểm dừng khi bước học giảm dần". Đề xuất dùng năm cụm:
  1. "một lượt của chính sách hiện tại cho một ước lượng không chệch của gradient"
  2. "mỗi lượt một bước tăng gradient, không phép cực đại, không mô hình"
  3. "phương sai đến từ lợi tức, độ dài lượt và hàm điểm"
  4. "bỏ trọng số chiết khấu hay dùng lượt cũ làm ước lượng chệch"
  5. "bước học giảm dần đưa tham số tới điểm dừng của hàm mục tiêu"
- **Khung khái niệm cho $\widehat g$:**
  - Định nghĩa ở L09-4-01, ví dụ ở L09-4-02.
  - Phi ví dụ: bỏ $\gamma^t$ (L09-4-08) và lượt cũ (L09-4-06). Lượt cũ chưa có số, dù Tình huống 09.2 có sẵn số.
  - Tính chất ở L09-4-06 và L09-4-07.
  - **Liên hệ thực tế: thiếu trong mạch 4.** Một dòng về mạng chính sách của AlphaGo, cải thiện bằng bước gradient chính sách qua ván tự chơi, là đủ.
- **Trường hợp riêng:** HÀM-ĐIỂM ở L09-4-03 chỉ trả công thức softmax. Sinh viên đọc dễ tưởng REINFORCE chỉ dành cho softmax. Nên để HÀM-ĐIỂM trả $\nabla_\theta\log\pi_\theta(a\mid s)$ và ghi chú thích "softmax tuyến tính là trường hợp riêng: $x(s,a)-\sum_b\pi_\theta(b\mid s)x(s,b)$".
- **Câu cụt:**
  - L09-4-02: "Lượt 2, $\theta=0$, …; lợi tức tính ngược."
  - L09-4-04: "Lượt 1 bốn bước, …" và "… kém lượt 2."
  - L09-4-06: "Hai lượt, hai ước lượng: …"
  - L09-4-07: "Nguồn: lợi tức, độ dài lượt, dấu của hàm điểm." Câu này cụt, và "Nguồn:" không có trong danh sách nhãn được phép.
  - L09-4-09: "Xe đua, $1\,000$ lượt: …" và "Mỗi lượt $O(Td)$ phép tính, dùng một lần."
  - L09-4-04: dấu "$\cdot$" thay cho tọa độ thứ hai.
- **Tên chưa giải thích ở lần dùng đầu trên mặt trang:**
  - "Monte Carlo gradient" (L09-4-01)
  - "$\pi_0$" và "lượt ngắn" (L09-4-07)
  - "điểm dừng" (L09-4-09)
  - "đơn vị Bernoulli–logistic" (L09-4-11)
- **Ranh giới với Bài 08 và Bài 10:** đúng. Mạch 4 không định nghĩa lại DQN và không nhắc đường cơ sở hay actor–critic.
- **Giả thiết:**
  - L09-4-06 đúng như ghi chú: lượt do $\pi_\theta$ sinh, $\theta$ cố định.
  - L09-4-09 đúng như Nhận xét 09.25, nhưng nên thêm "cùng giả thiết của Hệ quả 09.23" để sinh viên không nghĩ chỉ cần điều kiện bước học.
- **Mật độ (cần đo lại bằng `deck_lint.py`):**
  - L09-4-04 (hiện dần 6), L09-4-05 và L09-4-06 có thể vượt trần 4 ký hiệu nội dòng.
  - Tiêu đề L09-4-09 "Hội tụ và chi phí của REINFORCE" không có dạng "Hội tụ: …", nên có thể bị chấm trần 40 thay cho 50, trong khi trang đã ≈45.
  - Tiêu đề L09-4-12 "Bài tập tổng hợp trên xe đua" không có dạng "Bài tập: …", nên có thể bị chấm trần 40 thay cho 80, trong khi trang đã ≈60.

---

## 4. Góp ý theo trang (ưu tiên từ trên xuống)

Deck dự kiến khoảng 71 trang, sát trần 72. Mọi đề xuất dưới đây sửa trong các trang có sẵn, không thêm trang.

### L09-4-01 Ý tưởng REINFORCE: nói vì sao, và $\psi$ làm gì
- Dòng đầu: "Không biết $p$, kỳ vọng của định lý gradient chính sách không tính được; một lượt cho một mẫu của nó."
- Chú giải: "(1) lợi tức chiết khấu từ bước $t$ · (2) hàm điểm, hướng tăng xác suất của $A_t$ · $\alpha$: bước học".
- Câu so sánh nêu cả hai phía: "Giống Monte Carlo gradient ở chỗ chờ hết lượt và dùng $G_t$ thực tế; khác ở hướng $\psi_\theta$ và ở chiều tăng $J$."
- Nếu vượt trần 40, chuyển câu so sánh xuống dưới listing ở L09-4-03. Trang đó mới ≈8 âm tiết.

### L09-4-02 và L09-4-04: đọc cập nhật theo $\Delta$, dựng dần hình $J$
- **Thêm cột "đóng góp vào $\Delta$"** vào hai bảng chạy tay. Cột này bằng hiệu hai tọa độ của $\gamma^tG_t\psi_t$. Số trong ô bảng không tính âm tiết.
  - Lượt 2: $+\tfrac12,\,-\tfrac32,\,-5$, tổng $-6$, nhân $\alpha=\tfrac14$ được $\Delta=-\tfrac32$.
  - Lượt 1: $+\tfrac74,\,+\tfrac12,\,-\tfrac34,\,-\tfrac52$, tổng $-1$, nhân $\alpha$ được $\Delta=-\tfrac14$.
  - Một số vô hướng cho sinh viên thấy ngay chính sách bị đẩy về chậm hay về nhanh. Nó cũng gỡ thắc mắc "lượt 2 lợi tức đều âm mà $J$ vẫn tăng".
- **Thêm dòng "Nhắc lại:"** cho các hàm điểm cần dùng: "tại $\theta=0$: $\psi(s,\mathrm{ch})=o(s)(\tfrac12;-\tfrac12)$, $\psi(s,\mathrm{nh})=o(s)(-\tfrac12;\tfrac12)$".
- **Ghi rõ đầu cột** "$G_t$ (TÍNH-LỢI-TỨC)" và "$\psi_t$ (HÀM-ĐIỂM)" ở L09-4-04, như bảng của Ví dụ 09.12. Thêm hàng cuối hiện dần "CẬP-NHẬT-CHÍNH-SÁCH: $\theta=(\tfrac18;-\tfrac18)$" để bảng khớp từng dòng của listing.
- **Dòng "Trực quan." đầy đủ** ở L09-4-02: "Lợi tức dương tăng, lợi tức âm giảm xác suất của hành động đã làm; bước cuối, nhanh ở Nóng với $-10$, đẩy mạnh nhất."
- **Thêm dòng "Trực quan." ở L09-4-04.** Trang này mới ≈14 âm tiết. "Ở $t=1$, chậm ở Nóng là hành động tối ưu nhưng bị giảm xác suất, vì sau đó lượt vào Quá nhiệt." Đây là ví dụ tại chỗ cho nguồn phương sai mà L09-4-07 sẽ nêu.
- **Hình H1, "Đường $J$ theo $\Delta$, dựng dần".** Dùng lại `reinforce-three-steps.svg` theo từng lớp, đặt nhỏ bên phải bảng:
  - L09-4-02: một mũi tên "lượt 2", từ $\Delta=0$, $J=\tfrac{24}{17}$ tới $\Delta=-\tfrac32$, $J\approx2{,}28$. Mũi tên này là đường tính cho con số $2{,}28$.
  - L09-4-04, ở hiện dần 6: thêm mũi tên "lượt 1" tới $\Delta=-\tfrac14$, $J\approx1{,}75$.
  - Viết lại câu cuối của L09-4-04: "$J$ tăng từ $1{,}41$ lên $1{,}75$, ít hơn bước trên lượt 2."
- **Ghi $\Delta$ và xác suất** ở L09-4-02: "$\Delta=-\tfrac32$: $p_{\mathrm M}\approx0{,}18$, $p_{\mathrm N}\approx0{,}05$, nhanh ít được chọn hơn ở cả hai trạng thái."
- Thay "$\cdot$" ở L09-4-04 bằng "tọa độ sau đối dấu".

### L09-4-03 Thuật toán: gắn mỗi dòng với một tính chất
Chữ trong `<pre>` không tính âm tiết, nên chú thích trong listing gần như không tốn gì.
- Dòng 2.1: "▷ lượt phải do $\pi_\theta$ hiện tại sinh"
- Dòng 2.2: "▷ cần cả lượt; không bootstrap, không cực đại"
- Dòng 2.3: "▷ một mẫu của $\nabla J$; mọi $\psi$ tại cùng $\theta$"
- Dòng 2.4: "▷ đi lên: cực đại hóa $J$"
- HÀM-ĐIỂM: viết dạng tổng quát, softmax là trường hợp riêng (mục 3).

### L09-4-05 Cài đặt: mỗi điểm một lý do
Viết lại ba mục, thêm một mục thứ tư (≤ 4 mục):
1. "Rút $A_t$ theo $\pi_\theta$ (`sample_action`). Lấy `argmax` thì lượt không còn do $\pi_\theta$ sinh."
2. "Tham số giữ nguyên trong lượt; $\widehat g$ cộng dồn sau khi hết lượt (`compute_returns`)."
3. "Thư viện hạ gradient, nên dùng hàm mất mát thay thế (surrogate loss) $L$ với $-\nabla L=\widehat g$; giá trị $L$ không đo chất lượng chính sách (`reinforce_loss`)." Công thức của $L$ chuyển thành công thức hiển thị, không tính âm tiết.
4. "Không dùng lại lượt cũ như bộ nhớ phát lại của DQN: sau mỗi bước, tham số đã đổi."

### L09-4-06 và L09-4-08: gom độ chệch, cho phi ví dụ con số
- **Đổi thứ tự:** L09-4-06 → L09-4-08 → L09-4-07 → L09-4-09. Đi hết độ chệch (khi nào không chệch, khi nào chệch) rồi mới tới phương sai. Phương sai lại dẫn thẳng sang chuyện bước học nhỏ ở L09-4-09 và câu hỏi L09-4-10.
- **L09-4-06:** câu đầu viết "Hai lượt trên cho $(\tfrac12;-\tfrac12)$ và $(3;-3)$; trung bình trên mọi lượt là gradient." Trong công thức hiển thị thêm "$\approx(1{,}43;-1{,}43)$, gradient đúng của Ví dụ 09.10". Giả thiết viết bằng chữ ("lượt do chính sách hiện tại sinh, tham số cố định trong lượt") để giảm ký hiệu nội dòng. Chuyển phi ví dụ sang L09-4-08.
- **L09-4-08**, đổi tiêu đề thành "Hai ước lượng chệch: bỏ $\gamma^t$, dùng lượt cũ". Bảng ghi tọa độ đầu, kèm câu "tọa độ sau đối dấu":

  | Ước lượng | Kỳ vọng tại $\theta=0$ | Kỳ vọng tại $\theta=(\tfrac34;-\tfrac34)$ |
  |---|---|---|
  | $\widehat g$ đúng ($=\nabla J$) | $1{,}43$ | $-0{,}094$ |
  | bỏ $\gamma^t$ | $11$ | $8{,}86$ (ngược chiều) |
  | lượt cũ của $\theta=0$ | $1{,}43$ | $1{,}75$ (ngược chiều) |

  Mỗi hàng vi phạm đúng một thuộc tính: trọng số $\gamma^t$, hoặc phân phối sinh lượt. Số lấy từ Ví dụ 09.14, phần Đọc thêm và Tình huống 09.2. Thêm dòng "vì": "Bỏ $\gamma^t$ thì mọi lần ghé được đếm như nhau; tại $\theta=0$, tỉ trọng Nóng so với Mát tăng từ $\tfrac17$ lên $\tfrac13$."
- **Hình H4**, thay công thức hiển thị $\tfrac{81}8$. Con số $\tfrac{81}8$ chỉ cần một dòng ("gấp 20 lần $(\tfrac12;-\tfrac12)$"). Hình là trục $\Delta$ từ $-3$ đến $0$, có:
  - một vạch "đỉnh" tại $-1{,}27$ ($J\approx2{,}291$);
  - một vạch "dừng khi bỏ $\gamma^t$" tại $-1{,}71$ ($J\approx2{,}254$);
  - hai hàng mũi tên chỉ chiều của hai trường kỳ vọng, đặt tại $\Delta=0$ và $\Delta=-\tfrac32$.

  Hình cho thấy ước lượng chệch hội tụ tới sai chỗ. Đó cũng là "điểm bất động" mà bước 8 đòi.

### L09-4-07 Phương sai: mỗi nguồn gắn với một chỗ trên ví dụ
- Câu số liệu: "Dưới chính sách đều $\theta=0$, độ lệch chuẩn mỗi tọa độ là $2{,}355$, gấp $1{,}6$ lần độ lớn $1{,}43$ của gradient (tính trên mọi lượt, không mô phỏng)."
- Thay câu "Nguồn: …" bằng: "Phương sai có ba nguồn: lợi tức ngẫu nhiên, độ dài lượt ngẫu nhiên, và hàm điểm đổi dấu theo hành động."
- **Hình H1 lớp đầy đủ:** thêm mũi tên "lượt ngắn, $\tfrac18$", mũi tên nét đứt "bước kỳ vọng", vạch "đỉnh" tại $-1{,}27$, và vạch ngang "tham lam tốt nhất" tại $J=2$. Ghi xác suất dưới $\theta=0$ cạnh mỗi mũi tên: lượt 1 là $\tfrac1{128}$, lượt 2 là $\tfrac1{16}$, lượt ngắn là $\tfrac18$. Như vậy sinh viên thấy lượt hay gặp nhất lại vượt đỉnh. Giữ mỗi nhãn ≤ 5 âm tiết.

### L09-4-09 Hội tụ: điểm dừng trên ví dụ, và trả lời bài toán 2
- Đổi tiêu đề thành "Hội tụ: REINFORCE tới điểm dừng của $J$" để được trần 50.
- Bỏ câu "Hội tụ cần bước học giảm dần" vì trùng dòng Giả thiết. Thêm dòng: "Listing dùng $\alpha$ cố định; bảo đảm hội tụ cần $\alpha_k$ giảm dần, đủ để đi xa ($\sum\alpha_k=\infty$) và để nhiễu tắt dần ($\sum\alpha_k^2<\infty$)."
- Kết luận: "tới một điểm dừng ($\nabla J=0$); trên xe đua là đỉnh $\Delta\approx-1{,}27$, $J\approx2{,}29$."
- Kết quả chạy viết thành câu có điều kiện: "Với $\alpha=\tfrac1{32}$, sau $1\,000$ lượt, trung bình sáu hạt giống đạt $J\approx2{,}24$: hơn $2$ của mọi chính sách tham lam, dưới cực đại $2{,}29$ của lớp." Câu này đóng bài toán 2, và nói được giới hạn "phương sai buộc bước học nhỏ" mà không nêu tên Bài 10.
- **Hình H5 (tùy chọn):** đường học $J$ theo số lượt cho sáu hạt giống, cùng hai vạch ngang $2$ và $2{,}29$. Dữ liệu chạy từ `train_reinforce`. Thêm hình thì trần trang thành 40, nên phải bỏ các dòng chữ trùng với hình.

### L09-4-10 Câu hỏi
- Lời giải phân biệt các phương án: "C. Tại $\theta=0$, $27\%$ số lượt cho $\widehat g$ ngược gradient; khi đó mọi bước nhỏ đều làm $J$ giảm." Câu này bác cả A và B. Đo lại trần 40.

### L09-4-11, L09-4-12, L09-4-13 Bài tập
- L09-4-11: giải thích tên ở lần đầu, "đơn vị Bernoulli–logistic (một nơ-ron ngẫu nhiên cho đầu ra 0 hoặc 1)".
- L09-4-12: đổi tiêu đề thành "Bài tập: tổng hợp trên xe đua".
- **L09-4-13, lỗi ký hiệu:** ô "$\pm(0{,}1824;\,0{,}8176;\,1{,}9051)$" đọc như một vector ba tọa độ, vì deck dùng "$(a;b)$" cho vector. Viết thành "$\psi(\mathrm M,\mathrm{ch})\approx0{,}1824(1;-1)$, $\psi(\mathrm M,\mathrm{nh})\approx0{,}8176(-1;1)$, $\psi(\mathrm N,\mathrm{nh})\approx1{,}9051(-1;1)$".
- Hàng (c) ghi lý do $J$ giảm: "$\theta$ đã qua đỉnh $\Delta\approx-1{,}27$; lượt này đẩy tiếp cùng chiều." Dùng lớp cuối của H1: mũi tên từ $\Delta=-\tfrac32$ tới $-4{,}45$, $J$ đi xuống từ $2{,}28$ còn $2{,}02$.

### Liên hệ thực tế (mục 3)
- Thêm vào L09-4-09, hoặc vào L09-4-01 nếu còn chỗ: "Mạng chính sách của AlphaGo được cải thiện bằng bước gradient chính sách này qua các ván tự chơi."

---

## 5. Điểm trừ theo tiêu chí

- **Ý đồ của mạch:**
  - L09-4-01 không nêu vì sao phải lấy mẫu (không biết $p$, sai phân hữu hạn tốn kém).
  - L09-4-09 và L09-4-13 không đóng bài toán 2 ($2{,}24>2$).
- **Hiểu trực quan thuật toán:**
  - L09-4-01: $\psi_\theta$ chỉ có tên, không có nghĩa.
  - L09-4-02: dòng "Trực quan." chỉ có một nửa, không đọc theo $\Delta$.
  - L09-4-05: lấy mẫu, $\theta$ cố định và mất mát thay thế đều thiếu lý do.
  - L09-4-04: cột của bảng không gắn với hàm con.
- **Mạch dẫn dắt:**
  - Chỗ chuyển từ mạch 3 vào L09-4-01 thiếu lý do.
  - Độ chệch bị tách đôi bởi L09-4-07 nằm giữa L09-4-06 và L09-4-08.
  - L09-4-09 thiếu điểm dừng trên ví dụ, tức thiếu một phần của bước 8.
  - Thiếu trạm dừng đóng bài toán 2.
- **Trực quan hóa:**
  - Mười ba trang nội dung chỉ có một hình (L09-4-07).
  - Quá trình cộng các đóng góp (L09-4-02, L09-4-04), cách độ chệch đổi điểm dừng (L09-4-08) và quá trình hội tụ (L09-4-09) đều viết bằng chữ hoặc bảng vector.
- **Liên kết ví dụ–toán:**
  - $J$ ở L09-4-02 và L09-4-04 không có đường tính.
  - $\psi_t$ ở L09-4-02 không được nhắc lại.
  - $\tfrac{414}{289}$ ở L09-4-06 không có nguồn.
  - "$\pi_0$" và "lượt ngắn" ở L09-4-07 chưa giải thích.
  - Ký hiệu "$\pm(\cdot;\cdot;\cdot)$" ở L09-4-13 dễ đọc sai.
- **Cân bằng trực giác–chứng minh:**
  - L09-4-08: độ chệch khi bỏ $\gamma^t$ không có lý do.
  - L09-4-09: điều kiện Robbins–Monro không có trực giác.
  - L09-4-07: số phương sai không ghi cách tính.
- **Từ lý thuyết đến thuật toán:**
  - L09-4-03: dòng 2.1 (lấy mẫu) và 2.4 (dấu cộng) chưa gắn với giả thiết hay mục tiêu.
  - HÀM-ĐIỂM chỉ có dạng softmax.
  - $\alpha$ cố định ở listing chưa nối với $\alpha_k$ ở trang hội tụ.
- **Ngoài thang điểm (cách ghi theo luật):**
  - Nhãn "Nguồn:" ở L09-4-07 và "Phi ví dụ:" ở L09-4-06 không có trong danh sách nhãn được phép. Sửa bằng cách viết thành câu, ví dụ "Lượt do tham số cũ sinh là một phi ví dụ: …".
  - Tiêu đề L09-4-09 và L09-4-12 cần đúng dạng "Hội tụ: …" và "Bài tập: …" để được trần đúng.

---

## 6. Câu hỏi cho tác giả

1. **Nhãn "Phi ví dụ".** Khung khái niệm của tác giả đòi phi ví dụ ở mỗi khái niệm mới, nhưng danh sách nhãn được phép không có "Phi ví dụ:". Có thêm nhãn này vào danh sách không? Đề xuất ở trên đã né bằng cách viết thành câu, nên điểm này không tính vào điểm.
2. **Trần 72 trang.** Hình H5 (đường học của REINFORCE) đặt trên L09-4-09 buộc trang đó xuống trần 40. Nếu muốn có một trang riêng cho hình, cách duy nhất còn lại là gộp trang "Bài tập: …" của mạch (L09-4-11) với bài tổng hợp (L09-4-12). Cách đó trái luật "mỗi mạch thuật toán có một trang Bài tập cuối mạch, cộng bài tổng hợp". Tác giả có cho phép bài tổng hợp đóng luôn vai bài tập của mạch cuối không?

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 7,5 | Giữa mốc 7 và 8: thấy việc của mạch, nhưng lý do phải lấy mẫu (L09-4-01) và việc REINFORCE giải bài toán 2 (L09-4-09) không có trên trang mạch 4. |
| Hiểu trực quan thuật toán | 7,5 | Giữa mốc 7 và 8: kể được các bước và tính không chệch, nhưng $\psi_\theta$ chỉ có tên (L09-4-01) và lý do của lấy mẫu, $\theta$ cố định chỉ có dạng mệnh lệnh (L09-4-05). |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: thứ tự mười bước đúng, nhưng chỗ chuyển vào L09-4-01 thiếu lý do, độ chệch bị tách đôi (L09-4-06, L09-4-08), và thiếu điểm dừng trên ví dụ (L09-4-09). |
| Trực quan hóa | 7,5 | Giữa mốc 7 và 8: hình L09-4-07 mang ý phương sai, nhưng quá trình cộng đóng góp, độ chệch đổi điểm dừng và hội tụ vẫn viết bằng chữ (L09-4-02, L09-4-04, L09-4-08, L09-4-09). |
| Liên kết ví dụ–toán | 8 | Mốc 8: có dòng thay số và chạy tay đầy đủ, nhưng $\psi_\theta$ chưa có nghĩa, $J$ không có đường tính (L09-4-02), và ký hiệu ở L09-4-13 dễ đọc sai. |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa mốc 7 và 8: tính không chệch có dòng "vì" và số, nhưng độ chệch khi bỏ $\gamma^t$ (L09-4-08) và điều kiện hội tụ (L09-4-09) thiếu cả lý do lẫn trực giác. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: dòng 2.3 gắn với định lý và giả thiết "cùng $\theta$", nhưng dòng lấy mẫu, dòng cập nhật và $\alpha$ cố định chưa gắn với giả thiết hay điều kiện hội tụ (L09-4-03). |
