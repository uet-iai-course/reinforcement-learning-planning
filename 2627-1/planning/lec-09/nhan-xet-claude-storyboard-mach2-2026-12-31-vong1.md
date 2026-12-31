# Nhận xét của Claude CLI (thay Codex): storyboard mạch 2 "Chệch dương của phép cực đại và DQN kép", Bài 09 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-09/storyboard.md` tại `16a5b32` cộng thay đổi chưa commit; 21 trang (L09-2-00, L09-2-01, L09-1-05, L09-2-02, L09-2-03, L09-2-04, L09-2-05, L09-2-06, L09-2-07, L09-2-08, L09-2-09, L09-2-18, L09-2-10, L09-2-11, L09-2-12, L09-2-13, L09-2-14, L09-2-15, L09-2-16, L09-2-17, L09-2-19).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 2 "Chệch dương của phép cực đại và DQN kép", Bài 09: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L09-1-05). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Rà storyboard mạch 2 "Chệch dương của phép cực đại và DQN kép" (Bài 09)

Phạm vi rà: `storyboard-mach.md` (L09-2-00 → L09-2-19). Tôi đối chiếu với `storyboard-chung.md`, gồm bảng ánh xạ NT-RL-14 ở mục 1.5 và bảng tên ở mục 1.8, và với `ghi-chu.md` §1.1–§2.5 cùng Tình huống 09.1. Tôi đã tính lại mọi con số trên mặt trang và đều khớp ghi chú: $\tfrac{61}{16}$, $\tfrac5{16}$, $\tfrac{53}{16}$, $-\tfrac3{16}$, $\tfrac{79}{32}$, $\tfrac{19}8$, $\tfrac{19}{16}$, $\delta=(\tfrac{281}{64};\tfrac{13}{16})$, $(\tfrac{61}{128};-\tfrac{751}{512})$, $(\tfrac{247}{512};-\tfrac{745}{512})$, $\tfrac{29}{32}$, $\tfrac{117}{128}$, $\tfrac{11}4$, $\tfrac{76}{64}$, $\tfrac{79}{64}$. Công thức $\max(0;\tfrac{2c-d}4)$ cũng đúng.

---

## Kể lại như sinh viên

*(Tôi chỉ dùng mục "Mặt trang" và mô tả hình.)*

### 1. Ý đồ của mạch

DQN tính mục tiêu bằng cách lấy giá trị lớn nhất trong các giá trị có sai số (L09-2-01). Mạch cho thấy: nếu các ước lượng không chệch, trung bình của giá trị lớn nhất vẫn cao hơn giá trị đúng lớn nhất. Ở Mát nó cao hơn $\tfrac5{16}$, và đưa vào mục tiêu của $\tau_1$ một độ chệch $\tfrac5{32}$. Sau đó mạch sửa bằng cách tách việc chọn hành động khỏi việc báo giá trị. Thứ tự là: ước lượng kép → DQN kép (chỉ đổi hàm tính mục tiêu) → Q-learning kép cho dạng bảng → các bảo đảm của hai thuật toán và những gì không được bảo đảm.

Có ba chỗ không rút ra được từ trang chiếu:
- **Vì sao một độ chệch nhỏ ở một trạng thái lại đáng sửa** (L09-2-01, L09-2-02). Qua bootstrap, độ chệch ở trạng thái kế đi vào mục tiêu của cặp trước, rồi lại vào phép cực đại của các mục tiêu khác. Ý này không có trên mặt trang. Bằng chứng duy nhất là câu Wizard of Wor ở L09-2-13, mãi gần cuối mạch.
- **Định nghĩa ứng với mục tiêu DQN thế nào** (L09-2-01). $\widehat Q_a$ đóng vai $Q_{\theta^-}(O',a)$, và $q_a$ đóng vai $q_*(O',a)$ tại một trạng thái cố định. Trang không nói, nên sinh viên không biết "Mát" trong hình là trạng thái kế $O'$ của mẫu nào.
- **Cái lợi trên chính ví dụ chung** (L09-2-07, L09-2-16). Mục tiêu DQN kép ($\tfrac{76}{32}$) xa mục tiêu đúng ($\tfrac{104}{32}$) hơn mục tiêu DQN. Q-learning kép cũng cho giá trị thấp hơn, tức xa $q_*$ hơn. Câu "DQN kép bỏ sai số do chọn" không giải thích được vì sao kết quả xa hơn lại tốt hơn.

### 2. Từng phương pháp

**Ước lượng kép (L09-2-05, L09-2-06)**
- *Ý tưởng:* một bản ước lượng chọn hành động, một bản khác độc lập báo giá trị của hành động đó.
- *Các bước:* nhìn bản A để tìm hành động có giá trị lớn nhất, rồi đọc giá trị của chính hành động đó ở bản B.
- *Vì sao giải được:* nhiễu của bản A chỉ quyết định đọc cột nào. Giá trị đọc ở bản B trung bình bằng giá trị đúng của cột ấy, nên không vượt giá trị đúng lớn nhất. Ở Mát kết quả là $-\tfrac3{16}$, thay cho $+\tfrac5{16}$.
- *Khác phép cực đại:* phép cực đại dùng cùng một bản cho cả hai việc. Đó là trường hợp riêng $B=A$ (L09-2-06).
- *Không rút ra được:*
  - Vai của giả thiết độc lập trong bước then chốt (L09-2-06). Dòng "vì" chỉ nói "biết $\widehat Q^A$ thì $a^*$ cố định". Câu đó chưa đủ: nếu $B=A$, $a^*$ vẫn cố định mà kết luận sai.
  - Hình L09-2-05 chỉ ghi "kỳ vọng 7/2". Nó không cho thấy bản B có hai giá trị $\tfrac52$ và $\tfrac92$ không phụ thuộc vào hàng của bản A, nên sinh viên phải tin.

**DQN kép (L09-2-07 → L09-2-13, L09-2-17)**
- *Ý tưởng:* mạng trực tuyến chọn hành động ở $O'$, mạng mục tiêu báo giá trị của hành động đó.
- *Các bước bằng lời:*
  - Khởi tạo hai mạng giống nhau và một bộ nhớ rỗng.
  - Mỗi bước môi trường: chọn hành động ε-tham lam theo mạng trực tuyến, thực hiện, lưu mẫu, bắt đầu lượt mới nếu lượt kết thúc.
  - Khi đủ mẫu và đúng chu kỳ: rút một lô và tính mục tiêu từng mẫu. Mẫu kết thúc thì mục tiêu chỉ là phần thưởng. Mẫu không kết thúc thì mạng trực tuyến chọn hành động ở $O'$ và mạng mục tiêu báo giá trị.
  - Đi một bước gradient, đếm bước tối ưu, đồng bộ theo chu kỳ.
- *Vì sao giải được:* thuật toán làm đúng như ước lượng kép. Nhưng hai mạng không độc lập, vì $\theta^-$ là bản chép trễ, nên chỉ được hướng giảm chệch, không được con số (L09-2-17).
- *Khác DQN:* chỉ khác hàm tính mục tiêu (dòng tô ở L09-2-10). Ngay sau đồng bộ, hai thuật toán trùng nhau (L09-2-09).
- *Không rút ra được:*
  - Trước đây DQN dùng mạng nào cho cả hai vai (L09-2-07). Trang chỉ nói "hai mạng của DQN nhận hai vai", không nói mạng nào làm bản A, mạng nào làm bản B.
  - Vì sao ở Nóng mạng trực tuyến báo nhanh $=-\tfrac{129}{32}$ còn mạng mục tiêu báo $\tfrac{15}{16}$. Lý do là mạng trực tuyến vừa học từ $\tau_3$ (L09-2-07, L09-2-11).
  - Nghĩa của $N$, $N_{\mathrm{start}}$, $F$, $C$, $U$ trong listing (L09-2-10).
  - Mẫu $\tau'_0$ vào lô bằng cách nào: nó ghi đè $\tau_0$ trong bộ nhớ (L09-2-11).
  - Giá trị $q$ ở hàng 4 lấy từ đâu, và vì sao mỗi mẫu chỉ đổi một thành phần của $\theta$ ở hàng 5 (L09-2-11).
  - Ba lần tính xuôi là ba lần nào (L09-2-12).

**Q-learning kép (L09-2-14 → L09-2-17)**
- *Ý tưởng:* giữ hai bảng, một đồng xu chọn bảng được cập nhật, và bảng kia báo giá trị.
- *Các bước bằng lời:* chọn hành động ε-tham lam theo tổng hai bảng, rồi tung đồng xu. Bảng được chọn tìm hành động tốt nhất ở trạng thái kế theo chính nó, đọc giá trị của hành động đó ở bảng kia, rồi kéo giá trị của cặp vừa đi về phía mục tiêu với bước $\alpha$.
- *Vì sao giải được:* cùng nguyên tắc ước lượng kép.
- *Không rút ra được:*
  - Ai chọn $a^*$. Câu ý tưởng ở L09-2-14 chỉ nói "bảng kia đánh giá"; việc bảng được cập nhật tự chọn chỉ thấy trong hàm con ở L09-2-15.
  - Vì sao cần đồng xu, và vì sao chọn hành động theo $Q_1+Q_2$ (L09-2-14, L09-2-15).
  - Khác DQN kép ở đâu (L09-2-14): bản thứ hai là một bảng học riêng, không phải bản chép trễ.
  - "Giá trị nhỏ hơn" ở L09-2-16 là tốt hay xấu.

### 3. Các công thức chính

| Công thức (trang) | Kể lại từ mặt trang | Chỗ thiếu |
|---|---|---|
| $\beta$ (L09-2-01) | (1) trung bình của giá trị lớn nhất mà các ước lượng báo; (2) giá trị đúng lớn nhất; hiệu dương nghĩa là chệch lên. Nhân $\gamma$ thì vào mục tiêu của $\tau_1$ (L09-2-02). | $\mathcal A$ chưa được giải thích. Thiếu câu ánh xạ sang $Q_{\theta^-}(O',a)$ (L09-2-01). |
| Chứng minh Mệnh đề 09.2 (L09-2-04) | Ở mọi lần rút, giá trị lớn nhất không nhỏ hơn ước lượng của hành động tốt nhất. Trung bình của ước lượng ấy là giá trị đúng lớn nhất. | Thiếu một dòng nối với Mát và Nóng. Sinh viên phải tự thấy Nóng là trường hợp dấu bằng. |
| $\beta=\max(0;\tfrac{2c-d}4)$ (L09-2-03) | $c$ là biên độ nhiễu, $d$ là khoảng cách giữa hai giá trị đúng. | **Không rút ra được** công thức đến từ đâu, và vì sao chia 4 (L09-2-03). |
| Chuỗi đẳng thức Mệnh đề 09.4 (L09-2-06) | Trung bình theo bản B khi đã biết bản A, bằng $q_{a^*}$, rồi lấy trung bình theo bản A. | Thiếu giả thiết độc lập ở dòng "vì" (L09-2-06). |
| Mục tiêu DQN kép (L09-2-08) | (1) phần thưởng; (2) mặt nạ kết thúc; (3) mạng mục tiêu đánh giá hành động mạng trực tuyến chọn. Thay số trên $\tau_0$ cho $\tfrac{19}8$. | $y$ dùng vào đâu ($\delta=y-q$, rồi bước gradient) chỉ thấy ở hàng 4–5 của L09-2-11. Việc "$y$ là hằng số khi lấy gradient" chỉ ngầm có qua `torch.no_grad()` ở L09-2-12. Trang không đặt cạnh mục tiêu DQN để chỉ ra số hạng nào đổi. |
| Hệ quả 09.7 (L09-2-09) | Giá trị mạng mục tiêu báo cho một hành động không vượt giá trị lớn nhất nó báo. | Thiếu điều kiện "cùng $\theta$, $\theta^-$". Câu "trường hợp riêng" bị cụt. |
| CẬP-NHẬT-KÉP (L09-2-15) | $Q_u$ chọn $a^*$, $Q_e$ báo giá trị, rồi $Q_u(s,a)$ dịch về $y$ với bước $\alpha$. | Không thiếu. |

---

## Kiểm trình tự NT-RL-14 (mười bước)

| Bước | Bài toán 1 (mạch 2) | Đánh giá | Bài toán 2 (theo bảng 1.5 của phần chung) | Đánh giá |
|---|---|---|---|---|
| 1. Bài toán | L09-1-05, L09-1-12 | đạt | L09-1-08, L09-1-12 | đạt |
| 2. Ví dụ | L09-1-06 (CartPole, một dòng kết quả); xe đua đã ở L09-1-05 | đạt theo TB25 | L09-1-09 | đạt |
| 3. Ứng dụng có nguồn | L09-1-07 (Atari) | đạt; theo bảng 1.5, nguồn chỉ ở ghi chú diễn giả, cần kiểm có trên mặt trang không | L09-1-10 (AlphaGo) | **cần kiểm:** ghi chú dẫn AlphaGo qua Sutton và Barto (2018, tr. 444–446). Tài liệu tham khảo không có Silver và cộng sự 2016, nên chưa đáp ứng yêu cầu của tác giả |
| 4. Tính chất | L09-2-01 → L09-2-06 | đạt | L09-3-01 → L09-3-13 | đạt |
| 5. Ý tưởng + cập nhật tính tay | L09-2-07, L09-2-08 | đạt, nhưng $\tfrac{19}8$ lặp lại ở hai trang | L09-4-01, L09-4-02 | đạt |
| 5→6 | **L09-2-09 (trang "Tính đúng") chen giữa ý tưởng và listing** | **lệch** | — | — |
| 6. Listing → chạy tay | L09-2-10 → L09-2-11 | đạt; chạy tay bỏ qua các dòng 2.1–2.3 | L09-4-03 → L09-4-04 | đạt |
| 7. Cài đặt | L09-2-12 | đạt | L09-4-05 | đạt |
| 8. Đánh giá | L09-2-13 (chi phí, Atari); **phạm vi của DQN kép nằm ở L09-2-17, sau phần cải tiến** | **lệch:** giới hạn của DQN kép xuất hiện sau thuật toán nó lẽ ra phải dẫn tới | L09-4-06 → L09-4-09 | đạt |
| 9. Cải tiến | L09-2-14 → L09-2-16, vòng rút gọn | **lệch về lý do:** trang mở dựa trên giới hạn của Q-learning một bảng, không dựa trên giới hạn của DQN kép. Cải tiến cũng gộp vào cùng mạch thay vì có mạch riêng | không có; đường cơ sở để dành cho bài sau | đúng ranh giới. Cần kiểm L09-5-06 không ghi "Bài 10" trên mặt trang |
| 10. Câu hỏi, bài tập | L09-2-18, L09-2-19 | đạt; câu hỏi chỉ hỏi nhắc lại Hệ quả 09.7 | L09-3-14/15, L09-4-10/11; bài tổng hợp L09-4-12/13 ở cuối mạch nội dung cuối | đạt |

Ngoài phạm vi chấm: bài toán 2 tách "tính chất" (mạch 3) khỏi "thuật toán chính" (mạch 4), trong khi NT-RL-14 ghi một mạch "tính chất + thuật toán chính". Tôi chuyển điểm này thành câu hỏi cho tác giả.

Ba chỗ lệch tính vào "Mạch dẫn dắt":
- (a) L09-2-09 đứng giữa bước 5 và bước 6.
- (b) Giới hạn của DQN kép (bản chép trễ) đến sau Q-learning kép, nên L09-2-13 → L09-2-14 chuyển đột ngột.
- (c) Q-learning kép là cải tiến nhưng không có mạch riêng, và cũng không phải cải tiến *của* DQN kép theo lý do nêu trên mặt trang.

---

## Góp ý theo trang (xếp theo thứ tự nên sửa)

### A. Cần sửa trước để sinh viên tự kể lại được

**L09-2-01 (Ý đồ, Liên kết ví dụ–toán)**
- Đổi dòng đầu thành "Mục tiêu DQN lấy cực đại trên giá trị mạng mục tiêu báo ở quan sát kế."
- Chú giải (1) thêm "tại một trạng thái".
- Bỏ "$\in\mathcal A$" khỏi công thức hiển thị. $\mathcal A$ lần đầu xuất hiện ở "Giả thiết:" của L09-2-04, kèm chữ "tập hành động". Bảng tên ở mục 1.8 của phần chung ghi $\mathcal A$ mới được giới thiệu ở L09-3-01, nhưng mạch 2 đã dùng nó.
- Để giữ trần 40, rút "(1) trung bình cực đại ước lượng" thành "(1) trung bình cực đại".

**L09-2-02 (Trực quan hóa, Ý đồ)**
- Dòng đầu: "Nhiễu $\pm1$ độc lập, đồng xác suất: bốn hàng, mỗi hàng $\tfrac14$." Hiện thông tin xác suất chỉ nằm trong alt. Nếu tách nhãn khỏi hình, sinh viên mất dữ kiện để tính $\tfrac{61}{16}$.
- **Hình:** trong khung Mát, thêm một cột "cực đại trừ $\tfrac72$" vẽ thành thanh ngang quanh vạch 0. Bốn thanh lần lượt là $-1$, $+1$, $+\tfrac14$, $+1$. Ở hàng $(\tfrac{15}4;\tfrac52)$, vẽ mờ thanh $-1$ của nhanh và mũi tên "chậm thắng, thay $-1$ bằng $+\tfrac14$". Dưới cột ghi "trung bình $\tfrac5{16}$". Khung Nóng có bốn thanh $-1$, $-1$, $+1$, $+1$, trung bình 0. Hình như vậy cho thấy phép cực đại *cắt phần âm* của nhiễu, và đó là cơ chế của độ chệch.
- Đổi câu $\tau_1$ thành "Qua bootstrap, độ chệch ở Mát vào mục tiêu của $\tau_1$: $\tB\gamma\beta=\tfrac5{32}$." Câu này chính là phần liên hệ thực tế trong khung khái niệm.
- Câu Nóng đổi thành câu so sánh: "Ở Mát, hai giá trị đúng cách nhau $\tfrac34<2$: nhiễu đổi được hành động thắng; ở Nóng cách $\tfrac{25}2$ thì không."

**L09-2-06 (Hiểu trực quan thuật toán, Cân bằng)**
- Dòng "vì" sửa thành "vì biết $\widehat Q^A$ thì $a^*$ cố định, và $\widehat Q^B$ độc lập với $\widehat Q^A$ nên trung bình vẫn bằng $q_{a^*}$." Đây là giả thiết sẽ bị DQN kép vi phạm, nên phải nằm đúng ở bước then chốt.
- Hình L09-2-05: ở cột bản B, ghi "$\tfrac52$ hay $\tfrac92$, trung bình $\tfrac72$". Có thể thêm "chệch của $\tau_1$: $-\tfrac3{32}$" để nối với $+\tfrac5{32}$ ở trang trước.

**L09-2-07 (Ý đồ, Hiểu trực quan thuật toán)**
- Dòng đầu: "DQN: mạng mục tiêu vừa chọn vừa đánh giá, tức phép cực đại."
- Câu hai: "DQN kép: mạng trực tuyến làm bản $A$ (chọn), mạng mục tiêu làm bản $B$ (đánh giá)."
- Trên hình, thêm nhãn ngắn cạnh hàng mạng trực tuyến: "đã học từ $\tau_3$".
- Thay câu cuối bằng "DQN kép bỏ phần $\tfrac{15}{16}-\tfrac34$ do chọn nhanh; phần thiếu so với $\tD{v_*(\mathrm N)}$ là sai số chung, vẫn còn." Sinh viên khi đó hiểu vì sao kết quả xa hơn mà vẫn đúng hướng.

**L09-2-11 (Hiểu trực quan thuật toán, Liên kết ví dụ–toán)**
- Thêm hàng 0 ứng với dòng 2.1–2.2: "$\tau'_0$ vào bộ nhớ, ghi đè $\tau_0$; RÚT-LÔ cho $\{\tau_2,\tau'_0\}$."
- Thêm cột "Dòng" (2.4.1 → 2.4.4) để mỗi hàng khớp một dòng của listing.
- Hàng 3 ghi rõ $\tD{Q_{\theta^-}(1,\mathrm{ch})}=\tfrac38$. Trùng số với $\theta_{\mathrm{ch}}$ dễ làm sinh viên nhầm mạng.
- Hàng 4 ghi $\tD q=(\tD{Q_\theta(\mathrm M,\mathrm{nh})};\tD{Q_\theta(\mathrm M,\mathrm{ch})})=(-\tfrac{129}{64};\tfrac38)$.
- Hàng 5 thêm: "$\tau_2$ làm nhanh nên chỉ đổi $\theta_{\mathrm{nh}}$; $\tau'_0$ làm chậm nên chỉ đổi $\theta_{\mathrm{ch}}$; $o(\mathrm M)=1$."

**L09-2-14 (Mạch dẫn dắt, Hiểu trực quan thuật toán)**
- Dòng đầu: "Bản đánh giá của DQN kép là bản chép trễ."
- Câu ý tưởng viết đủ: "Q-learning kép (Double Q-learning) giữ hai bảng học riêng; đồng xu chọn bảng cập nhật, bảng đó chọn $a^*$, bảng kia báo giá trị."
- Câu về giới hạn đổi thành "Một bảng vừa chọn nhanh vừa báo $\tfrac12$ nó vừa ghi: đó là phép cực đại."
- **Hình:** hai lưới $2\times2$ (Mát/Nóng × chậm/nhanh) tên $Q_1$, $Q_2$, có một đồng xu ở giữa. Mũi tên "chọn $a^*$ ở $S'$" đi ra từ bảng được cập nhật, mũi tên "báo giá trị" đi ra từ bảng kia. Ở góc là hình nhỏ "một bảng" với mũi tên vòng về chính nó. Có thể bỏ khối `aligned` hai dòng để giữ trần 40.

**L09-2-16 (Liên kết ví dụ–toán)**
- Tách cột "Một bảng" thành hai cột "$\tC y$ một bảng" và "giá trị mới một bảng". Dạng "$\tC y=\tfrac54$: $\tfrac5{16}$" hiện là cụm cụt.
- Fragment 5 viết "$\tfrac{29}{32}=\tfrac{116}{128}<\tfrac{117}{128}$".
- Thêm câu "Cả hai thấp hơn $\tD{q_*(\mathrm M,\mathrm{nh})}=\tfrac72$: thấp hơn ở đây là xa hơn; ước lượng kép có thể chệch xuống."

### B. Trình tự

- **L09-2-09:** chuyển trang này sau L09-2-12, làm trang đánh giá đầu tiên ("so với DQN"). Bảng chạy tay L09-2-11 cho thấy hai thuật toán trùng nhau tới $t=4$ và tách ở $t=5$; Hệ quả 09.7 giải thích điều đó ngay sau. Trình tự khi ấy đúng NT-RL-14: listing → chạy tay → cài đặt → đánh giá.
- **L09-2-08:** bỏ dòng thay số trùng với L09-2-07. Ở vị trí công thức hiển thị thứ hai, đặt **mục tiêu DQN** thẳng hàng dưới mục tiêu DQN kép, số hạng (3) của mỗi công thức tô nền #FFE9A8. "Một chỗ đổi" khi đó hiện ra trong hình. Con số trên $\tau_0$ chuyển vào chú giải (3): "ở $\tau_0$: $\tfrac34$ thay cho $\tfrac{15}{16}$". Số trang không đổi.
- **Cải tiến:** nếu tác giả muốn đúng chữ của NT-RL-14 (mạch "cải tiến" riêng), xem câu hỏi 2 ở mục cuối.

### C. Trực quan hóa các trang còn viết bằng chữ

- **L09-2-12:** vẽ ba làn tính xuôi.
  - $O_i\to\theta\to q_i$, ghi "có gradient".
  - $O'_i\to\theta\to$ `argmax` $\to a^*_i$, ghi "không gradient".
  - $O'_i\to\theta^-\to$ `gather` (lấy giá trị theo chỉ số $a^*_i$) $\to\tC{y_i}$, ghi "không gradient".

  Một mũi tên đỏ gạch chéo "đọc giá trị từ $\theta$ trên $O'_i$" mang nhãn "cho lại ước lượng đơn". Đây là lỗi cài đặt quan trọng nhất trong Nhận xét 09.8 mà trang đang thiếu. Mục danh sách 3 ("Hàm: …") là cụm cụt; sửa thành "Ghi chú cài đặt bằng `double_dqn_target`; notebook bật `double=True` trong `dqn_loss`."
- **L09-2-13:** đổi bảng thành biểu đồ cột ghép, ba nhóm (trung vị, trung bình, trung vị khi lượt bắt đầu từ trạng thái người chơi tạo), mỗi nhóm hai cột DQN và DQN kép, có vạch ngang 100 % "bằng người chơi". Nếu ghi chú bổ sung định nghĩa, thêm câu "100 % là điểm người chơi, 0 % là chính sách ngẫu nhiên"; hiện sinh viên không đọc được ý nghĩa của "114,7 %".
- **L09-2-17:** thay bảng "Có/Không có bảo đảm" bằng hình bốn ô "bản chọn → bản đánh giá":
  - ước lượng đơn: "cùng một bản";
  - ước lượng kép: "độc lập";
  - DQN kép: "bản chép trễ";
  - Q-learning kép: "bảng học riêng, phụ thuộc qua mục tiêu".

  Dưới mỗi ô ghi bảo đảm tương ứng. Hình gom cả mạch về một cấu trúc và cho thấy vì sao từng bảo đảm yếu dần.

### D. Độ chính xác so với ghi chú và giả thiết

- **L09-2-17, dòng đầu:** "chỉ thỏa gần đúng giả thiết độc lập" nói nhẹ hơn ghi chú. Ghi chú nói hai bản *không* độc lập. Sửa thành "Cả hai thuật toán vi phạm giả thiết độc lập của ước lượng kép."
- **L09-2-17, ô "Có bảo đảm" của DQN kép:** "hướng giảm chệch" là một định hướng, không phải bảo đảm (ghi chú: "cho hướng giảm độ chệch, không cho số"). Bảo đảm thật là Hệ quả 09.7: trên cùng mẫu và cùng $\theta$, $\theta^-$, mục tiêu DQN kép không vượt mục tiêu DQN. Có thể thêm một dòng kết quả có sẵn trong ghi chú (Tình huống 09.1): "Trên CartPole, $Q_0$ trung bình của DQN kép vẫn là $109{,}5>100$." Dòng này nối với ví dụ $108{,}5>100$ của mạch 1 và cho con số cụ thể cho "không bảo đảm hết chệch lên".
- **L09-2-17, Q-learning kép:** "hội tụ tới $q_*$ dạng bảng" thiếu điều kiện. Thêm "khi cả hai bảng cập nhật mọi cặp vô hạn lần và bước học thỏa Robbins–Monro", cùng chi phí "gấp đôi bộ nhớ, không thêm tính toán". Bảng ánh xạ 1.5 hứa trang này nêu bộ nhớ, nhưng mặt trang chưa có. Trang đang 79/80; dòng $\tau'_0$ chuyển vào ô kết quả hàng 6 của L09-2-11 để lấy chỗ.
- **"Bộ ba bất ổn":** giải thích ở lần dùng đầu trong bài, tức là "(xấp xỉ hàm, bootstrap, học khác chính sách)".
- **L09-2-09:** Kết luận thêm "cùng $\theta$, $\theta^-$". Câu cuối viết đủ: "Khi $\tC{\theta^-}=\theta$, mục tiêu DQN là trường hợp riêng của mục tiêu DQN kép."

### E. Mật độ, nhãn và yêu cầu chung

- **L09-2-03:** trang có 5 ký hiệu nội dòng ($\beta$, $\widehat Q_a$, $q_a$, $c$, $d$) và 2 phần tử mới (phi ví dụ và công thức theo $c$, $d$). Công thức $c$, $d$ không có đường tính. Nên chuyển dòng "Độ lớn" sang ghi chú diễn giả và Bài tập 09.2; trực giác của nó đã có trong câu so sánh Mát/Nóng ở L09-2-02. "Bỏ giả thiết không chệch" nên đổi thành "Bỏ điều kiện $\mathbb E[\xi_a]=0$", vì giả thiết chỉ xuất hiện ở trang sau. Bảng chung 1.8 ghi $c$, $d$ được giới thiệu ở L09-2-04, không khớp với vị trí thật.
- **Nhãn không có trong danh sách được phép:**
  - "Phi ví dụ:" ở L09-2-03: xem câu hỏi 1.
  - "Kết luận và chứng minh" ở L09-2-06: tách thành "Kết luận:" và "Chứng minh.".
  - "Chứng minh:" ở L09-2-09: đổi thành "Chứng minh.".
- **L09-2-10, tên chưa giải thích:** $N$, $N_{\mathrm{start}}$, $F$, $C$, $U$ xuất hiện ở đây trước dòng "Nhắc lại:" của L09-2-11. Đặt một khối chú thích `▷` ở cột phải, dưới hàm con (chữ trong `<pre>` không tính âm tiết; cột phải mới có 4/14 dòng), ví dụ "N sức chứa D; Nstart số mẫu tối thiểu; F số bước môi trường giữa hai lần tối ưu; C số bước tối ưu giữa hai lần đồng bộ; U cờ cắt ngắn". Thêm chú thích dòng DQN cũ "▷ DQN: trả r + γ maxa′ [qθ⁻(o′)]a′". Câu chữ dưới listing đổi thành "Dòng 2 là bản A, dòng 3 là bản B của ước lượng kép."
- **L09-2-15:** chữ "M" trong `Q-LEARNING-KÉP(M)` trùng với Mát. Đổi thành tên môi trường có giải thích. Listing nhảy từ "2" sang "2.2" mà không có 2.1, và vòng theo bước bị gộp vào vòng theo lượt. Dòng khởi tạo hai bảng cũng là dòng đổi nhưng chưa tô. Cần kiểm "(Thuật toán 06.22, …)" không lên mặt trang.
- **L09-2-18:** câu hỏi chỉ nhắc lại Hệ quả 09.7. Nên thay bằng câu tự kiểm tra 2 của ghi chú, một câu vận dụng: "Với $C=1$, DQN kép và DQN có cho cùng $\theta$ sau $t=5$ không?" Phương án nhiễu nên theo các hiểu nhầm đã ghi ở bảng 1.9. Lời giải cần nói vì sao từng phương án sai; hiện chỉ có phương án D.
- **L09-2-00:** khóa 4 bị cụt, sửa thành "mục tiêu DQN là trường hợp riêng của mục tiêu DQN kép khi hai mạng trùng nhau". Khóa 5 nên nêu kiến thức thật sự: "Q-learning kép: bảng được cập nhật chọn, bảng kia đánh giá". Thiếu khóa về giới hạn; có thể gộp khóa 3 và 4, rồi thêm "DQN kép không bảo đảm hết chệch lên vì mạng mục tiêu là bản chép trễ".
- **L09-2-12:** "tính xuôi" (forward pass) và `gather` cần giải thích ở lần dùng đầu.
- **Ranh giới:** đạt. Mạch chỉ nhắc lại DQN và Ví dụ 08.11, không định nghĩa lại, và không có nội dung của Bài 10.

---

## Câu hỏi cho tác giả

*(Các điểm dưới đây chỉ sửa được bằng cách trái một luật cố định, hoặc cần tác giả quyết. Tôi không trừ điểm cho chúng.)*

1. **Nhãn "Phi ví dụ:"** (L09-2-03). Khung khái niệm của tác giả bắt buộc có phi ví dụ, nhưng nhãn này không có trong danh sách nhãn được phép. Tác giả cho thêm nhãn "Phi ví dụ." vào danh sách, hay viết thành câu không nhãn?
2. **Mạch "cải tiến" riêng cho Q-learning kép.** NT-RL-14 ghi "tiếp theo một mạch 'cải tiến'". Tách L09-2-14 → L09-2-17 thành mạch riêng thì thêm một trang tiêu đề. Nếu deck đã ở trần 72 trang, cần bỏ một trang khác; tôi không thấy trang nào bỏ được mà không mất một bước bắt buộc. Tác giả chấp nhận gộp cải tiến vào mạch 2 không?
3. **Bài toán 2 tách tính chất (mạch 3) và thuật toán chính (mạch 4)**, khác chữ của NT-RL-14. Cách tách này đã được duyệt chưa?
4. **"Liên hệ thực tế" trong khung khái niệm.** Các trang ước lượng kép và mục tiêu DQN kép đã sát trần 40–50. Cho liên hệ thực tế nằm ở một trang khác (L09-2-13, Atari) có được tính là đủ không?
5. **Định nghĩa "điểm chuẩn hóa theo người chơi"** và **nguồn Silver và cộng sự 2016 cho AlphaGo** chưa có trong ghi chú, mà ghi chú là nguồn nội dung duy nhất. Có bổ sung ghi chú trước khi đưa lên trang không?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy vì sao cần nhờ $\tfrac5{32}$ trên $\tau_1$ và Atari, nhưng thiếu cơ chế lan qua bootstrap và câu ánh xạ $\widehat Q_a\leftrightarrow Q_{\theta^-}(O',a)$ (L09-2-01, L09-2-02); ở L09-2-07, mục tiêu DQN kép xa mục tiêu đúng hơn mà không có lời giải thích. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: nói được vì sao DQN kép giải được bài toán, nhưng các bước then chốt của lượt chạy tay (nguồn của $q$, vì sao chỉ đổi một thành phần, L09-2-11) chỉ có công thức; với Q-learning kép, ai chọn $a^*$ và vì sao cần đồng xu chỉ thấy ở listing (L09-2-14, L09-2-15). |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: các trang đúng, nhưng L09-2-09 chen giữa ý tưởng và listing, giới hạn của DQN kép đến sau cải tiến nên L09-2-13 → L09-2-14 chuyển đột ngột, và $\tfrac{19}8$ lặp ở L09-2-07 và L09-2-08. |
| Trực quan hóa | 8 | Mốc 8: ba hình mang ý chính (L09-2-02, L09-2-05, L09-2-07), nhưng ba lần tính xuôi (L09-2-12), kết quả Atari (L09-2-13) và cấu trúc hai bảng (L09-2-14) vẫn viết bằng chữ, và hình Mát chưa cho thấy phép cực đại cắt phần âm của nhiễu. |
| Liên kết ví dụ–toán | 8 | Mốc 8: mỗi công thức chính có dòng thay số đúng, còn số hạng chưa có nghĩa trên trang ($\mathcal A$ và vai của $\widehat Q_a$ ở L09-2-01; nguồn của $q$ ở hàng 4 L09-2-11; công thức $c$, $d$ không có đường tính ở L09-2-03). |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: Mệnh đề 09.2, Mệnh đề 09.4 và Hệ quả 09.7 có chứng minh và ví dụ, nhưng dòng "vì" của Mệnh đề 09.4 thiếu giả thiết độc lập (L09-2-06) và bảo đảm hội tụ của Q-learning kép thiếu điều kiện (L09-2-17). |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: dòng đổi của DQN kép gắn với ước lượng kép, nhưng listing không ghi "dòng 2 là bản A, dòng 3 là bản B" (L09-2-10), và các dòng $Q_1+Q_2$, đồng xu của Q-learning kép chưa gắn với tính chất nào (L09-2-15). |
