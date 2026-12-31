# Nhận xét của Claude CLI (thay Codex): storyboard mạch 3 "Chính sách tham số hóa và định lý gradient chính sách", Bài 09 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-09/storyboard.md` tại `16a5b32` cộng thay đổi chưa commit; 16 trang (L09-3-00, L09-3-01, L09-3-02, L09-3-03, L09-3-04, L09-3-05, L09-3-06, L09-3-08, L09-3-07, L09-3-11, L09-3-09, L09-3-10, L09-3-13, L09-3-12, L09-3-14, L09-3-15).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 3 "Chính sách tham số hóa và định lý gradient chính sách", Bài 09: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L09-3-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo rà storyboard mạch 3, Bài 09: "Chính sách tham số hóa và định lý gradient chính sách"

Tôi đã đọc `storyboard-mach.md` (L09-3-00 đến L09-3-15), phần khung của `storyboard-chung.md` và các mục 1 và 3 của `ghi-chu.md`. Tôi cũng tính lại các số chính trên mặt trang, và tất cả đều khớp ghi chú:
- $J(0)=\tfrac{24}{17}$ và $J(0;-\ln3)=\tfrac{308}{135}$;
- $J(\Delta=-0{,}1)\approx1{,}552$, nên sai phân bằng $1{,}4023$;
- $G_0=\tfrac74$ trên lượt 1, tích các thừa số bằng $\tfrac1{128}$, tổng hàm điểm bằng $(-1;1)$;
- $w=(\tfrac{28}{17};\tfrac4{17})$ và $\nu=(\tfrac{14}{17};\tfrac2{17};\tfrac1{17})$;
- $q_\pi=(\tfrac{29}{17};\tfrac{19}{17};\tfrac2{17};-10)$;
- hai phần đóng góp $\tfrac{70}{289}$ và $\tfrac{344}{289}$, tổng $\tfrac{414}{289}$;
- bốn phương án của L09-3-14.

Báo cáo này không báo lỗi số học nào. Các vấn đề nằm ở cách trình bày, ở trình tự và ở việc giả thiết chưa đủ.

---

## 1. Kể lại như sinh viên

*Tôi đóng vai sinh viên học lần đầu và chỉ dùng mục "Mặt trang" cùng hình dự kiến.*

### 1.1 Ý đồ của mạch

Ở phần trước, chính sách tham lam theo $Q$ chọn hành động có giá trị lớn nhất. Nó "nhảy" khi $\Delta$ đổi dấu (L09-3-01), nên trên đặc trưng mức nóng chỉ có hai lựa chọn: luôn chậm ($J=2$) hoặc luôn nhanh ($J=-\tfrac23$). Mạch này thay nó bằng chính sách softmax, có xác suất đổi mượt theo $\theta$. Mạch đo chính sách bằng $J$ và thấy quanh đỉnh softmax đạt khoảng $2{,}29$, cao hơn mọi chính sách tham lam (hình L09-3-04). Sau đó mạch tìm cách tính $\nabla J$ để tăng $J$. Sai phân hữu hạn quá tốn kém (L09-3-05), nên mạch xây hàm điểm, xác suất quỹ đạo, rồi định lý gradient chính sách. Cuối cùng mạch kiểm định lý bằng ba cách tính, cùng cho $\tfrac{414}{289}$.

Chỗ sinh viên không kể được:
- **Vì sao định lý giải được bài toán 2.** Mặt trang không nói rằng mỗi số hạng của định lý chỉ cần dữ liệu của một lượt cùng công thức của $\pi_\theta$, không cần $p$. Mặt trang cũng không nói lượt phải do chính $\pi_\theta$ hiện tại sinh. Không rút ra được từ trang chiếu (L09-3-10, L09-3-13).
- **Mạch dẫn tới đâu.** Trang cuối của phần lõi (L09-3-13) dừng ở phép kiểm số. Không có câu nào cho thấy định lý cho một đại lượng tính được trên từng lượt, tức nhu cầu của thuật toán ở mạch sau. Không rút ra được từ trang chiếu (L09-3-13).
- **$\theta$ đổi vai.** Ở mạch 2, $\theta$ là tham số của mạng Q. Ở mạch 3, $\theta$ là tham số của chính sách. Mặt trang không báo việc đổi vai này. Không rút ra được từ trang chiếu (L09-3-01).

### 1.2 Từng phương pháp

**(a) Chính sách softmax (L09-3-02, L09-3-03)**
- *Ý tưởng:* biến điểm sở thích của mỗi hành động thành xác suất dương, đổi mượt theo $\theta$.
- *Các bước:* tính sở thích của mỗi hành động từ đặc trưng; lấy mũ; chia cho tổng. Trên xe đua, xác suất chọn nhanh là hàm logistic của mức nóng nhân $\Delta$.
- *Vì sao giải được vấn đề:* xác suất không nhảy (hình L09-3-03), và lớp này chứa chính sách ngẫu nhiên có $J>2$ (L09-3-04).
- *Khác chính sách tham lam:* tham lam chọn hành động tốt nhất với xác suất 1; softmax chọn với xác suất nhỏ hơn 1.
- *Chỗ hổng:*
  - Không rút ra được vì sao softmax hai hành động thành $\Lambda(\Delta)$ và $\Lambda(2\Delta)$. Bước "hiệu hai sở thích bằng $o(s)\Delta$" và giá trị $o(\mathrm M)=1$, $o(\mathrm N)=2$ không có trên trang (L09-3-02).
  - Không rút ra được rằng sở thích $o(s)\theta_a$ chính là giá trị của mạng Q ở mạch trước. Đây là chỗ cho thấy "khác ở đâu" (L09-3-02, L09-3-03).
  - Chính sách Gaussian xuất hiện kèm công thức nhưng không được dùng ở đâu nữa. Hình của trang đó lại vẽ softmax, không vẽ Gaussian (L09-3-03).

**(b) Sai phân hữu hạn (L09-3-05)**
- *Ý tưởng:* ước lượng đạo hàm bằng cách đẩy nhẹ từng tham số rồi đo $J$ thay đổi bao nhiêu.
- *Các bước:* đẩy từng tọa độ một đoạn $\epsilon$; tính $J$ mới; trừ $J$ cũ; chia cho $\epsilon$.
- *Vì sao chưa đủ:* cần $d+1$ giá trị $J$, mỗi giá trị là trung bình nhiều lượt, và sai số bị nhân $\tfrac1\epsilon$.
- *Chỗ hổng:* sai số nào bị nhân, và với $\epsilon=0{,}1$ thì nhân bao nhiêu lần, không có trên trang. Trang là một cụm chữ cụt, không có hình.

**(c) Hàm điểm (L09-3-06 đến L09-3-08)**
- *Ý tưởng:* đạo hàm của log xác suất của hành động. Tác tử tính được nó vì biết công thức của chính sách.
- *Các bước (softmax):* lấy đặc trưng của hành động đã làm, trừ đặc trưng trung bình theo chính sách.
- *Vì sao:* đi một bước nhỏ theo hàm điểm làm tăng xác suất của hành động đó. Trung bình của hàm điểm bằng 0.
- *Chỗ hổng:* **không rút ra được vì sao cần log** (L09-3-06). Đẳng thức $\nabla\pi=\pi\,\psi$ có trên trang, nhưng ý nghĩa của nó thì không: gradient của một tổng có trọng số $\pi$ trở thành một trung bình theo $\pi$, nên ước lượng được bằng mẫu. Đây là bước then chốt của cả mạch, và hiện nó chỉ có công thức.

**(d) Xác suất quỹ đạo (L09-3-09)**
- *Ý tưởng:* viết $J$ là trung bình của lợi tức trên các quỹ đạo, rồi tách thừa số chính sách khỏi thừa số động lực.
- *Chỗ hổng:* không rút ra được vì sao cần $\nabla\log p_\theta(\zeta)$ (L09-3-09). Mẹo tỉ số khả năng, tức lý do của bổ đề, chỉ xuất hiện hai trang sau (L09-3-11). Ký hiệu $\psi_t$ chưa được định nghĩa trên trang. Hình không ghi trạng thái và hành động của từng bước, nên sinh viên không tự kiểm được hàng hàm điểm.

**(e) Định lý gradient chính sách (L09-3-10, L09-3-11)**
- *Ý tưởng:* gradient của $J$ là trung bình, trên các lượt, của tổng "chiết khấu × lợi tức từ bước $t$ × hàm điểm".
- *Các bước:* chạy một lượt; ở mỗi bước, tính lợi tức từ bước đó trở đi; nhân với chiết khấu và với hàm điểm của hành động đã làm; cộng lại.
- *Vì sao bỏ được phần thưởng quá khứ:* hình dòng thời gian cho thấy phần thưởng trước bước $t$ không phụ thuộc $A_t$.
- *Chỗ hổng:*
  - Không rút ra được vì sao $\mathbb E[\psi_t\mid H_t]=0$. Trang không nối với mệnh đề ở L09-3-08 (L09-3-11).
  - Không rút ra được số hạng $\gamma^tG_t\psi_t$ làm gì: tăng xác suất của $A_t$, tỉ lệ với lợi tức sau nó. Chú giải chỉ ghi tên (L09-3-10).

**(f) Dạng phân bố chiếm dụng (L09-3-12)**
- *Ý tưởng:* lấy trung bình theo các trạng thái, mỗi trạng thái có trọng số là số lần ghé đã chiết khấu, và thay lợi tức bằng $q_\pi$.
- *Chỗ hổng:* không rút ra được vì sao có thừa số $\tfrac1{1-\gamma}$, các số $\tfrac{14}{17}$, $\tfrac2{17}$, $\tfrac1{17}$ đến từ đâu, và $q_\pi$ bằng bao nhiêu ở Quá nhiệt (L09-3-12).

**(g) Ba cách tính (L09-3-13)**
- Không rút ra được $\tfrac{280}{289}$, $\tfrac{688}{289}$, $\tfrac14$, $\tfrac12$ ở hàng 1. Không rút ra được hai khoảng chênh $\tfrac{172}{17}$, $\tfrac{10}{17}$ của dòng "Trực quan.", vì giá trị $q_\pi$ không có trên trang.
- Không rút ra được ý nghĩa của dấu: $\partial J/\partial\theta_{\mathrm{ch}}>0$ nghĩa là gradient đẩy về phía chậm, khớp với đỉnh tại $\Delta\approx-1{,}27$ của hình J ở L09-3-04.

### 1.3 Từng công thức chính

| Công thức (trang) | Kể lại bằng lời | Chỗ hổng |
|---|---|---|
| Softmax $\pi_\theta=e^{h}/\sum e^{h}$, $h=\theta^\top x$ (3-02) | Sở thích lớn thì xác suất lớn; mẫu số làm tổng xác suất bằng 1 | Chưa có bước hai hành động → logistic |
| $p_{\mathrm M}=\Lambda(\Delta)$, $p_{\mathrm N}=\Lambda(2\Delta)$ (3-02) | Xác suất chọn nhanh ở Mát và ở Nóng; Nóng nhạy gấp đôi | Thiếu $o(\mathrm N)=2$ |
| Hệ $v(\mathrm M)$, $v(\mathrm N)$ (3-04) | Giá trị của từng trạng thái = xác suất mỗi hành động × (thưởng + $\gamma$ × giá trị kế tiếp) | Trang không gọi tên "hệ Bellman kỳ vọng"; không nói $\tfrac14=\gamma\cdot\tfrac12$ |
| Sai phân hữu hạn (3-05) | Hiệu hai giá trị $J$ chia cho bước đẩy | Đủ |
| $\psi=\nabla\log\pi$, $\nabla\pi=\pi\psi$ (3-06) | Mỗi tọa độ là tốc độ tăng của log xác suất | Vế thứ hai dùng để làm gì: không rút ra được |
| $\psi=x(s,a)-\sum_b\pi x(s,b)$ (3-07) | (1) đặc trưng của hành động đã làm; (2) đặc trưng trung bình; hiệu là hướng tăng xác suất của hành động đó | Thiếu bước log tách thành hai hạng |
| $\sum_a\pi\psi=\nabla 1=0$ (3-08) | Đủ, có số ở Mát | Không nói kết quả này dùng ở đâu |
| $p_\theta(\zeta)$, $J=\sum G_0\,p_\theta$ (3-09) | Xác suất của một lượt = tích các thừa số chính sách và động lực | Vì sao lấy log: chưa có |
| $\nabla J=\mathbb E[\sum\gamma^tG_t\psi_t]$ (3-10) | Tên ba hạng có trên trang | Vai trò của từng hạng và tích của chúng: không rút ra được |
| $G_0=G_{<t}+\gamma^tG_t$, $\mathbb E[G_{<t}\psi_t]=0$ (3-11) | Lợi tức đến trước $A_t$ và sau $A_t$ | $G_{<t}$ chưa có định nghĩa bằng chữ; bước "= 0" chưa nối với Mệnh đề 09.16 |
| $\nu^\pi_\gamma$ và dạng $q_\pi\psi$ (3-12) | Tỉ lệ ghé trạng thái đã chiết khấu | $\tfrac1{1-\gamma}$, các số của $\nu$, $q_\pi$: không rút ra được |

---

## 2. Kiểm trình tự NT-RL-14 cho bài toán 2

| Bước | Trang | Nhận xét |
|---|---|---|
| 1. Bài toán | L09-1-08, L09-1-12 | Ngoài mạch này. L09-3-01 chỉ nhắc lại một giới hạn ("nhảy"), không nhắc giới hạn "chỉ có chính sách tất định" và không nhắc đầu vào "lượt do chính $\pi_\theta$ sinh, không mô hình" |
| 2. Ví dụ | L09-1-09 | Ngoài mạch |
| 3. Ứng dụng có nguồn | L09-1-10 (AlphaGo) | Ngoài mạch. Mạch 3 không nối lại: mạng chính sách của AlphaGo là một $\pi_\theta$ (ghi chú §3.1) nhưng không có trên mặt trang |
| 4. Tính chất | L09-3-01 đến L09-3-13 | Thứ tự đúng ghi chú. Hai lệch nhỏ: (i) bổ đề quỹ đạo (3-09) đứng trước lý do cần nó (mẹo tỉ số khả năng, 3-11); (ii) dạng chiếm dụng (3-12) chen giữa định lý và phép kiểm. Lệch (ii) có lý do, đã ghi ở mục 7 của storyboard chung |
| 5–9. Ý tưởng, listing, chạy tay, cài đặt, đánh giá | Mạch 4 (theo storyboard chung §1.5) | Không kiểm được ở đây. **Lệch bố cục:** NT-RL-14 ghép "tính chất + thuật toán chính" vào một mạch; ở bài toán 2, phần tính chất (mạch 3) và REINFORCE (mạch 4) bị tách. Hệ quả là mạch 3 kết thúc mà không có cầu nối sang thuật toán |
| 10. Cải tiến | Không có | Đúng ranh giới: đường cơ sở thuộc Bài 10 |
| Câu hỏi, bài tập | L09-3-14, L09-3-15 | Câu hỏi kiểm L09-3-07 (hàm điểm), không kiểm ý chính cuối của mạch (định lý). Bài tập cũng về hàm điểm, nên hai trang trùng mục tiêu |

**Khung khái niệm (định nghĩa → ví dụ → phi ví dụ → tính chất → liên hệ thực tế):**

| Khái niệm | Định nghĩa | Ví dụ | Phi ví dụ | Tính chất | Liên hệ thực tế |
|---|---|---|---|---|---|
| Chính sách tham số hóa | 3-01 | 3-02 | 3-03 (ε-tham lam: chỉ vi phạm tính khả vi; đúng yêu cầu) | 3-02: chưa nêu "softmax hai hành động là logistic của hiệu" | **Thiếu** (mạng chính sách AlphaGo) |
| Softmax theo sở thích tuyến tính | 3-02 | 3-02 (bảng) | Thiếu ("luôn chậm" là giới hạn của lớp, không thuộc lớp; có sẵn trong ghi chú) | Có (Λ) | Thiếu |
| Hàm mục tiêu | 3-04 | 3-04 | **Thiếu.** Ghi chú có sẵn: mục tiêu hồi quy $y_i$ của DQN không phải hàm mục tiêu. Sinh viên rất dễ lẫn "mục tiêu DQN kép" của mạch 2 với "hàm mục tiêu" của mạch này | Hình $J$ | — |
| Hàm điểm | 3-06 | 3-07 | 3-08 (chính sách tất định) | 3-08 | **Thiếu** (`log_softmax` cùng lan truyền ngược, ghi chú §3.3) |

---

## 3. Kiểm yêu cầu chung và luật

1. **Trường hợp riêng (L09-3-02).** Trang ghi "Softmax tuyến tính là trường hợp riêng…", nhưng "softmax tuyến tính" là tên chưa được định nghĩa. Nên viết: "Chính sách softmax với sở thích tuyến tính là trường hợp riêng của chính sách tham số hóa: mọi xác suất dương, cộng bằng 1, khả vi theo $\theta$." Vế sau chính là lý do. Trang L09-3-10 dùng cùng tên đó.
2. **Giả thiết chưa đúng ghi chú.**
   - *L09-3-10:* thiếu "trạng thái Markov" (G1) và "đặc trưng bị chặn" (G4).
   - *L09-3-13:* thiếu câu "lượt xe đua không bị chặn độ dài; với MDP hữu hạn và $\gamma<1$, kết luận vẫn đúng (Sutton và cộng sự 2000)". **Đây là lỗi có thể làm sinh viên hiểu sai:** trang áp dụng định lý cho một ví dụ vi phạm giả thiết đã ghi.
   - *L09-3-12:* thiếu quy ước trạng thái hấp thụ với $q_\pi=0$.
   - *L09-3-08:* thiếu "$\mathcal A$ hữu hạn", hoặc hàm trội khi $\mathcal A=\mathbb R$.
   - *L09-3-01:* hiển thị $\sum_a\pi=1$ không đúng cho Gaussian, vốn được trang 3-03 xếp vào lớp này.
   - *L09-3-10, L09-3-13:* chưa ghi "lượt do $\pi_\theta$ hiện tại sinh", trong khi ghi chú yêu cầu điều kiện này cho REINFORCE.
3. **Câu cụt.**
   - 3-01: "Chính sách tham lam nhảy khi…" (cái gì nhảy?); "Điều khiển: … Học: chỉnh $\theta$."
   - 3-02: "Xe đua, $x(s,a)=\dots$; xác suất chọn nhanh:"
   - 3-03: "Một chính sách khác thuộc lớp, một chính sách quen không thuộc."
   - 3-05: "Không có mô hình: $d+1$ trung bình…, sai số bị nhân…"
   - 3-06: "Tọa độ $k$: …"
   - 3-07: "vì $\nabla\log\dots$ bằng hạng (2)."
   - 3-10: "Gradient thành kỳ vọng trên lượt."
   - 3-12: "Thêm giả thiết: … Xe đua:"
   - Ngoài ra, câu ở 3-01 khác câu mà storyboard chung §1.5 đã chốt ("Tham lam theo $Q$ đổi hành động đột ngột khi $\Delta$ đổi dấu").
4. **Nhãn ngoài danh sách cho phép.**
   - "Phi ví dụ:" (3-03, 3-08): viết thành câu, ví dụ "Chính sách ε-tham lam theo $Q_\theta$ không là chính sách tham số hóa: …".
   - "Thêm giả thiết:" (3-12): đổi thành "Giả thiết:".
   - "Điều khiển:", "Học:" (3-01), "Tọa độ $k$:" (3-06).
   - Trang 3-12 hợp với nhãn "Dạng khác:".
5. **Số hiệu khối.** L09-3-15(b) viết "Suy ra Mệnh đề 09.15", nhưng L09-3-07 không ghi số mệnh đề trên mặt trang. Hoặc thêm "Mệnh đề 09.15." vào 3-07, hoặc viết lại 3-15(b) thành "Suy ra hàm điểm của softmax với sở thích tuyến tính".
6. **Tên chưa giải thích.**
   - "Hành lang ngắn" (3-15).
   - $\psi_t$ (3-09).
   - $G_{<t}$ (3-11: chỉ có trong hình).
   - $\alpha$ (3-05: chưa nói là bước học).
   - Ký hiệu $\varepsilon$ (3-03) và $\epsilon$ (3-05) gần như trùng hình; $\mu_0$ và $\mu_\theta(s)$ trùng chữ.
7. **≤ 4 ký hiệu nội dòng mỗi trang.** Nếu tính mỗi công thức nội dòng là một ký hiệu, các trang sau vượt: 3-06 (khoảng 9), 3-08 (khoảng 8), 3-03 (khoảng 7), 3-01 (khoảng 6), 3-05, 3-09, 3-12 (khoảng 5). Storyboard chưa đếm tiêu chí này. Cách sửa: chuyển vào công thức hiển thị (còn chỗ ở 3-05, 3-06, 3-09, 3-12), hoặc viết bằng chữ (ví dụ "mỗi tọa độ đo…").
8. **Mật độ.** Bốn trang có hình (3-04, 3-09, 3-11 và 3-03 ở trần 80) chỉ dưới trần "sau khi tách nhãn". Cần bảo đảm việc tách nhãn không lấy mất thông tin của hình, nhất là hàng thừa số và hàng hàm điểm của `trajectory-factors.svg`. L09-3-10 đã ở đúng trần 40, nên mọi bổ sung giả thiết phải đi kèm phương án ở mục 4.
9. **Ranh giới.** Bài 08 chỉ được nhắc lại (ε-tham lam, lượt 1): đạt. Không nhắc đường cơ sở hay Bài 10: đạt.

---

## 4. Đề xuất theo trang (ưu tiên trước)

**L09-3-06: nói vì sao cần log (ưu tiên 1).**
- Dòng đầu: "$J$ phụ thuộc $\theta$ qua $\pi_\theta$ và qua động lực $p$; tác tử chỉ biết công thức của $\pi_\theta$."
- Thay dòng "Tọa độ $k$" bằng: "Ý nghĩa: gradient của xác suất bằng xác suất nhân hàm điểm, nên một tổng có trọng số $\pi_\theta$ vẫn là trung bình theo $\pi_\theta$, ước lượng được bằng mẫu."
- Ước lượng khoảng 40 âm tiết; đo lại bằng `deck_lint.py`.

**L09-3-10: vai trò của số hạng và giả thiết đủ (ưu tiên 1).**
- Đổi chú giải thành: "(1) chiết khấu của bước $t$ · (2) lợi tức sau $A_t$ · (3) hướng tăng xác suất của $A_t$".
- Thay dòng đầu bằng: "Mỗi bước tăng xác suất của $A_t$ theo lợi tức sau nó."
- Giả thiết: "$\mu_0$, $p$ không chứa $\theta$, trạng thái Markov; $\pi_\theta$ softmax với sở thích tuyến tính, đặc trưng bị chặn; phần thưởng và độ dài lượt bị chặn."
- Trang sẽ vượt 40. Phương án không thêm trang:
  - gộp L09-3-12 vào L09-3-13: trang so sánh có trần 80 và đang ở 50. Công thức hệ quả là hiển thị thứ nhất (nhãn "Dạng khác:"), định nghĩa $\nu$ là hiển thị thứ hai, còn các số $w$ và $q_\pi$ đặt vào bảng;
  - dùng ô trống đó để tách L09-3-10 thành hai trang. Trang thứ nhất gồm giả thiết đủ, công thức và chú giải vai trò. Trang thứ hai, "Ví dụ.", gồm số hạng $t=0$ tính tay và một hình bốn trọng số có dấu $\gamma^tG_t$ trên lượt 1 ($\tfrac74$, $-\tfrac14$, $-\tfrac34$, $-\tfrac54$), cùng dòng "Trực quan.": lợi tức sau hành động dương thì tăng xác suất của nó, âm thì giảm. Hình chỉ vẽ dấu và độ lớn, không cộng thành bước cập nhật, để không lấn sang phần chạy tay của mạch sau.

**L09-3-13: cầu nối sang mạch sau và lỗi giả thiết (ưu tiên 1).**
- Thêm cột "Cần biết": hệ Bellman cần mô hình $p$; dạng chiếm dụng cần $p$ và $q_\pi$; sai phân hữu hạn cần $d+1$ giá trị $J$, mỗi giá trị trung bình nhiều lượt.
- Câu kết: "Dạng quỹ đạo của định lý chỉ cần một lượt do $\pi_\theta$ hiện tại sinh và công thức của $\pi_\theta$."
- Thêm dòng "Lưu ý:" về độ dài lượt không bị chặn (mục 3, ý 2).
- Thêm câu về dấu: "$\partial J/\partial\theta_{\mathrm{ch}}>0$: gradient đẩy về phía chậm, tức $\Delta$ giảm, hướng tới đỉnh trên hình $J$."
- Ở hàng 1, ghi nguồn số: "$\partial J/\partial p_{\mathrm M}=-\tfrac{280}{289}$, $dp_{\mathrm M}/d\Delta=\tfrac14$".
- **Hình mới, `gop-theo-trang-thai.svg`**, thay câu "Trực quan." dài:
  - hai hàng, Mát và Nóng; mỗi hàng là bốn ô thừa số nhân nhau: trọng số ghé $w$ ($\tfrac{28}{17}$; $\tfrac4{17}$), tích $\pi(\mathrm{ch})\pi(\mathrm{nh})$ ($\tfrac14$; $\tfrac14$), mức nóng $o$ (1; 2), chênh $q_\pi$ giữa chậm và nhanh ($\tfrac{10}{17}$; $\tfrac{172}{17}$);
  - ô kết quả $\tfrac{70}{289}$ và $\tfrac{344}{289}$, cộng lại thành $\tfrac{414}{289}$;
  - chú thích: "Nóng ít ghé nhưng chênh giá trị lớn".
  - Tôi đã kiểm cả hai tích. Đẳng thức phân rã $o(s)\,\pi(\mathrm{ch})\pi(\mathrm{nh})(q_{\mathrm{ch}}-q_{\mathrm{nh}})$ không có trong ghi chú, nên cần ghi vào mục "số mới chờ kiểm" của storyboard.

**L09-3-09: lý do trước bổ đề.**
- Dòng đầu: "Tác tử không biết $p$, nên cần tách phần chứa $\theta$ khỏi phần động lực."
- Thêm "$\psi_t=\psi_\theta(S_t,A_t)$" và dòng "Lấy log biến tích thành tổng; các hạng động lực không chứa $\theta$, nên mất khi lấy gradient."
- Trên hình `trajectory-factors.svg`, ghi bộ ba của từng bước: (Mát, nhanh, 2) → (Nóng, chậm, 1) → (Mát, nhanh, 2) → (Nóng, nhanh, −10) → Quá nhiệt. Tô mờ hàng thừa số động lực, kèm mũi tên "log rồi gradient: bằng 0".

**L09-3-11.** Thêm "$G_{<t}$: lợi tức đã nhận trước bước $t$" và "Mệnh đề 09.16 tại $s=S_t$ cho $\mathbb E[\psi_t\mid H_t]=0$". Thêm một vế "$G_0(\zeta)$ không chứa $\theta$" cho đẳng thức đầu. Trang đang ở khoảng 21 âm tiết, còn chỗ.

**L09-3-03: sửa sự lệch giữa tiêu đề và hình.**
- Đổi tiêu đề thành "So sánh: chính sách softmax và chính sách tham lam theo $Q$".
- Rút Gaussian còn một dòng, không có công thức hiển thị: "Chính sách Gaussian, với hành động thực và trung bình $\theta^\top x(s)$, cũng là chính sách tham số hóa."
- Thêm câu nối với mạch 2: "Sở thích $o(s)\theta_a$ trùng $Q_\theta$ của mạng Q: tham lam chọn sở thích lớn nhất với xác suất 1, softmax với xác suất $\Lambda(o(s)\lvert\Delta\rvert)<1$."
- Sửa hình `softmax-vs-greedy.svg`:
  - trục $\Delta$ mở rộng tới $-2{,}5$;
  - đánh dấu ba điểm $\Delta$ của Ví dụ 08.11 là $0$, $\tfrac3{32}$, $-\tfrac{153}{64}$; trên đường softmax chúng ứng với $0{,}5$, $0{,}547$, $0{,}008$, còn trên đường tham lam là đồng hạng, $0{,}9$, $0{,}1$;
  - nhãn "các bước của lượt 1".
- Như vậy giới hạn "đổi đột ngột" hiện lên bằng chính ví dụ chung, và trang giảm từ khoảng 60 xuống khoảng 40 âm tiết.

**L09-3-04.**
- Gọi tên hệ ("Hệ Bellman kỳ vọng, lượt bắt đầu ở Mát, $\gamma=\tfrac12$:") và thêm "$J$ chỉ phụ thuộc $\theta$ qua $\Delta$".
- Thêm phi ví dụ một dòng: "Mục tiêu DQN $y_i$ là nhãn của một mẫu chuyển, không phải hàm mục tiêu."
- Trên hình $J$: ghi "luôn chậm: giới hạn khi $\Delta\to-\infty$, không thuộc lớp softmax"; thêm tiếp tuyến tại $\Delta=0$ với hệ số góc $-\tfrac{414}{289}\approx-1{,}43$ (hiện dần), để dùng lại ở 3-05 và 3-13.

**L09-3-05.** Viết thành câu đủ nghĩa: "Trên xe đua, $d=2$: cần ba giá trị $J$, mỗi giá trị là trung bình lợi tức của nhiều lượt; với $\epsilon=0{,}1$, sai số của hiệu hai trung bình bị nhân 10." Thêm hình phóng to đường $J$ quanh $\Delta=0$: ba ước lượng có thanh sai số, và dải hệ số góc cát tuyến rộng hơn nhiều so với tiếp tuyến.

**L09-3-02.**
- Thêm "$o(\mathrm M)=1$, $o(\mathrm N)=2$" và "hai hành động: xác suất chọn nhanh là logistic của hiệu hai sở thích, $o(s)\Delta$".
- Ghi cạnh dòng $\theta=(0;-\ln3)$ của bảng: "chính sách $J>2$ của phần mở đầu".
- Thêm liên hệ thực tế một dòng: "Mạng chính sách của AlphaGo là một $\pi_\theta$: $s$ là thế cờ, $a$ là nước đi."

**L09-3-01.** "Tham lam theo $Q$ đổi hành động đột ngột khi $\Delta$ đổi dấu và chỉ cho chính sách tất định." Định nghĩa ghi "$\theta\in\mathbb R^d$: tham số của chính sách". Thêm "(mật độ khi $\mathcal A=\mathbb R$)". Dòng cuối: "Tác tử lấy mẫu $A_t\sim\pi_\theta(\cdot\mid S_t)$ để chọn hành động và chỉnh $\theta$ để học."

**L09-3-07.**
- Thêm công thức hiển thị thứ hai: $\log\pi_\theta(a\mid s)=\theta^\top x(s,a)-\log\sum_be^{\theta^\top x(s,b)}$. Nó thay dòng "vì…" và không tính vào mật độ.
- "Trực quan.": "Bước theo $\psi_\theta(s,a)$ tăng xác suất của $a$, giảm xác suất của hành động còn lại."
- Thêm liên hệ thực tế: "Thư viện tính $\psi$ bằng `log_softmax` và lan truyền ngược."
- Có thể thêm hình nhỏ trên mặt phẳng $\theta$: bốn vector $\psi_0$ cùng phương $(1;-1)$, vuông góc với các đường $\Delta$ không đổi, độ dài ở Nóng gấp đôi ở Mát.

**L09-3-14.** Câu hỏi nên kiểm ý cuối của mạch. Đề xuất dùng câu 2 trong phần tự kiểm tra của ghi chú: "Trung bình của hàm điểm theo $\pi_\theta$ bằng 0 ở mọi trạng thái. Vì sao vế phải của định lý nói chung khác 0?"
- A. Vì $G_t$ phụ thuộc $A_t$, không phải hằng số $c$ (đúng).
- B. Vì $\gamma^t\ne0$.
- C. Vì mệnh đề chỉ đúng tại $\theta=0$.
- D. Vì phần thưởng trước $t$ không bị bỏ.
- Lời giải có số: ở Mát, $\theta=0$, $\tfrac12\cdot\tfrac{29}{17}(\tfrac12;-\tfrac12)+\tfrac12\cdot\tfrac{19}{17}(-\tfrac12;\tfrac12)=\tfrac5{34}(1;-1)\ne0$.
- Phép tính $\psi$ tại $(0;-\ln3)$ đã có trong bài tập 3-15(c). Nếu giữ câu hỏi hiện tại, lời giải cần nêu ý của tiêu đề: "hành động ít được chọn có hàm điểm dài hơn, $(-\tfrac34;\tfrac34)$ so với $(\tfrac14;-\tfrac14)$".

**L09-3-15.** Câu (c) chính là trạng thái Mát của xe đua ($x=(1;0)$ và $(0;1)$). Nên đặt bối cảnh là "Ở Mát của xe đua" thay cho "Hành lang ngắn" (chưa giải thích), hoặc giải thích tên này trên trang.

---

## 5. Điểm trừ theo tiêu chí

- **Ý đồ của mạch.** Ở L09-3-10 và L09-3-13 không thấy định lý giải bài toán 2 thế nào: không cần mô hình, dùng lượt của $\pi_\theta$ hiện tại. L09-3-01 không báo $\theta$ đổi vai. Sửa theo mục 4 (3-13, 3-01).
- **Hiểu trực quan thuật toán.** Hai bước then chốt chỉ có công thức: vì sao lấy log (3-06) và vì sao lấy log xác suất quỹ đạo (3-09). Vai trò của $\gamma^tG_t\psi_t$ chưa có (3-10). Bước $\mathbb E[\psi_t\mid H_t]=0$ chưa nối với Mệnh đề 09.16 (3-11).
- **Mạch dẫn dắt.**
  - Chuyển trang thiếu lý do ở 3-05→3-06 và 3-08→3-09; bổ đề đứng trước lý do cần nó (3-09/3-11).
  - Tiêu đề và hình của 3-03 lệch nhau; Gaussian không được dùng tiếp.
  - Mạch không có câu nối sang mạch thuật toán (3-13).
  - Câu hỏi 3-14 không kiểm ý cuối và trùng mục tiêu với 3-15.
  - Khung khái niệm thiếu liên hệ thực tế (3-02, 3-07) và thiếu phi ví dụ của hàm mục tiêu (3-04).
  - Bố cục tách "tính chất" khỏi "thuật toán chính" của bài toán 2 lệch khuôn NT-RL-14 (lệch nhẹ; xem câu hỏi 1 cho tác giả).
- **Trực quan hóa.**
  - 3-05 (một quá trình), 3-12 và 3-13 (so sánh, phân rã) chỉ viết bằng chữ và bảng.
  - Hình 3-09 thiếu trạng thái và hành động nên không đọc riêng được.
  - Hình 3-03 không minh họa nửa Gaussian của trang.
- **Liên kết ví dụ–toán.**
  - Có số không có đường tính: $\nu$ (3-12), $\tfrac{280}{289}$ và $\tfrac{688}{289}$ (3-13), các khoảng chênh $q$ (3-13).
  - Công thức Gaussian không có số (3-03).
  - Chú giải của định lý chỉ ghi tên số hạng (3-10).
- **Cân bằng trực giác–chứng minh.**
  - Hệ quả 09.21 không có lý do cho $\tfrac1{1-\gamma}$ (3-12).
  - Trực giác của định lý chỉ ở mức "Nóng góp nhiều hơn Mát", chưa có "hành động có lợi tức sau cao thì được tăng xác suất" (3-10, 3-13).
  - Phép áp dụng lên xe đua không ghi giả thiết bị vi phạm (3-13).
- **Từ lý thuyết đến thuật toán.** Bước sinh lượt của thuật toán sau chưa gắn với tính chất nào trên mặt trang: kỳ vọng lấy trên lượt của $\pi_\theta$ hiện tại (3-10, 3-13).
- **Kiểm luật (ảnh hưởng tới Trực quan hóa).** Vượt 4 ký hiệu nội dòng ở 3-01, 3-03, 3-05, 3-06, 3-08, 3-09, 3-12. Nhãn ngoài danh sách cho phép ở 3-01, 3-03, 3-06, 3-08, 3-12. Câu cụt ở 3-01, 3-02, 3-03, 3-05, 3-06, 3-07, 3-10, 3-12. Mọi mục này sửa được trong luật (mục 3).

---

## 6. Câu hỏi cho tác giả

1. Ở bài toán 2, phần tính chất (mạch 3) và REINFORCE (mạch 4) là hai mạch riêng, trong khi NT-RL-14 ghép "tính chất + thuật toán chính" vào một mạch. Nếu đây là quyết định đã chốt ở dàn ý, điểm trừ nhẹ ở "Mạch dẫn dắt" sẽ được bỏ; những đề xuất về câu nối ở L09-3-13 vẫn giữ.
2. Yêu cầu chung đòi có "phi ví dụ", nhưng danh sách nhãn không có "Phi ví dụ.". Có nên thêm nhãn này vào danh sách không? Trong lúc chờ, báo cáo đề xuất viết thành câu.
3. Ký hiệu $\varepsilon$ (ε-tham lam) và $\epsilon$ (bước sai phân), cũng như $\mu_0$ và $\mu_\theta(s)$, lấy đúng theo ghi chú (P1). Tác giả có cho phép đổi một trong hai ký hiệu ở cả ghi chú và deck không?
4. Bài tập 09.13(c) gọi bối cảnh là "hành lang ngắn" (đề của `exercises.md`). Có được đổi bối cảnh trên mặt trang thành "Mát của xe đua" mà giữ nguyên phép tính không? Tác giả có muốn dùng 09.14 (định lý có chiết khấu), sát ý cuối của mạch hơn, cho trang bài tập không?

---

## 7. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: nhu cầu thấy được qua 3-01 và hình $J$ ở 3-04, nhưng lý do định lý giải bài toán 2 (không mô hình, lượt của $\pi_\theta$ hiện tại) phải lấy từ ngoài trang (3-10, 3-13). |
| Hiểu trực quan thuật toán | 7,5 | Giữa mốc 7 và 8: kể được các bước tính, nhưng vì sao lấy log (3-06, 3-09) và số hạng $\gamma^tG_t\psi_t$ làm gì (3-10) chỉ có công thức. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: có chỗ chuyển thiếu lý do (3-05→3-06, 3-09 trước 3-11), 3-03 lệch tiêu đề và hình, mạch không có câu nối sang thuật toán, câu hỏi 3-14 không kiểm ý cuối. |
| Trực quan hóa | 8 | Mốc 8: bốn hình mang ý chính (3-03, 3-04, 3-09, 3-11), nhưng 3-05, 3-12, 3-13 là quá trình hoặc phân rã viết bằng chữ, và hình 3-09 thiếu nhãn trạng thái, hành động. |
| Liên kết ví dụ–toán | 8 | Mốc 8: mọi công thức có số xe đua, nhưng $\nu$, $\tfrac{280}{289}$, các khoảng chênh $q$ chưa có đường tính, và vai trò số hạng của định lý chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: hầu hết kết quả có dòng "vì" hoặc ý tưởng chứng minh, nhưng Hệ quả 09.21 thiếu lý do, định lý thiếu trực giác về cơ chế, và 3-13 không ghi giả thiết bị vi phạm. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: hàm điểm, lợi tức và tăng gradient đã sẵn cho các bước của thuật toán sau, nhưng bước sinh lượt chưa gắn với tính chất "lượt do $\pi_\theta$ hiện tại sinh". |
