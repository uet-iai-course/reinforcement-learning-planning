# Nhận xét của Claude CLI (thay Codex): storyboard mạch 2 "Chệch dương của phép cực đại và DQN kép", Bài 09 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-09/storyboard.md` tại `16a5b32` cộng thay đổi chưa commit; 23 trang (L09-2-00, L09-2-01, L09-1-05, L09-2-02, L09-2-03, L09-2-04, L09-2-05, L09-2-06, L09-2-07, L09-2-08, L09-2-09, L09-2-19, L09-2-10, L09-2-11, L09-2-12, L09-2-13, L09-2-14, L09-1-07, L09-2-15, L09-2-16, L09-2-17, L09-2-18, L09-2-20).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach2-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,29).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 2 "Chệch dương của phép cực đại và DQN kép", Bài 09: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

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
# Rà storyboard mạch 2 (v2) "Chệch dương của phép cực đại và DQN kép", Bài 09

Tôi đã đọc `storyboard-mach.md` (L09-2-00 → L09-2-20) và đối chiếu với `nhan-xet-truoc.md`, `storyboard-chung.md` (mục 1.4–1.11, 2) và `ghi-chu.md` §1–§2.5 cùng Tình huống 09.1. Tôi đã tính lại mọi con số trên mặt trang và đều khớp ghi chú:
- Mát và Nóng: $\tfrac{61}{16}$, $\tfrac5{16}$, $\tfrac5{32}$, $\tfrac3{16}$, $\tfrac{53}{16}$.
- Mục tiêu trên $\tau_0$: $\tfrac{79}{32}$, $\tfrac{76}{32}$, $\tfrac{104}{32}$.
- Bước $t=5$: $\tfrac{19}8$, $\tfrac{19}{16}$, $\delta=(\tfrac{281}{64};\tfrac{13}{16})$, $(\tfrac{61}{128};-\tfrac{751}{512})$; nhánh DQN $(\tfrac{79}{32};\tfrac{79}{64})$, $(\tfrac{287}{64};\tfrac{55}{64})$, $(\tfrac{247}{512};-\tfrac{745}{512})$.
- Q-learning kép: $\tfrac54$, $\tfrac5{16}$, $\tfrac{17}8$, $\tfrac{29}{32}$, $\tfrac{69}{32}$, $\tfrac{117}{128}$, $-\tfrac52$.
- Phạm vi: $\tfrac{11}4$, $\tfrac{79}{64}$, $\tfrac{76}{64}$.

Bản v2 đổi số trang so với bản được nhận xét lần trước. Trang chạy tay cũ L09-2-11 tách thành 2-11 và 2-12, nên các trang cũ 2-12 … 2-19 nay là 2-13 … 2-20. Báo cáo dùng số trang của v2.

---

## Kể lại như sinh viên

*(Tôi chỉ dùng mục "Mặt trang" và mô tả hình.)*

### 1. Ý đồ của phần này

Mục tiêu DQN lấy cực đại trên các giá trị có nhiễu. Mạch cho thấy, kể cả khi nhiễu có trung bình 0, trung bình của cực đại vẫn vượt giá trị đúng lớn nhất. Ở Mát độ vượt là $\tfrac5{16}$, và nó đi vào mục tiêu của $\tau_1$ thành $\tfrac5{32}$. Mạch chứng minh điều này đúng tổng quát, rồi sửa bằng cách cho một bản chọn hành động và một bản độc lập báo giá trị. Cách sửa này được ghép vào hai mạng có sẵn của DQN thành DQN kép (chỉ đổi hàm tính mục tiêu), chạy tay, đánh giá trên Atari, đưa về dạng bảng (Q-learning kép), rồi khép lại bằng phạm vi bảo đảm của hai thuật toán.

**Không rút ra được từ trang chiếu:**
- **L09-2-07: vì sao "kép" tốt hơn khi nó xa đúng hơn.** Bảng trên trang cho DQN $\tfrac{79}{32}$, DQN kép $\tfrac{76}{32}$ và giá trị đúng $\tfrac{104}{32}$, tức DQN kép xa giá trị đúng hơn. Trang không giải thích. Lời giải thích chỉ đến ở L09-2-18, mười một trang sau, và lại trên một mẫu khác ($\tau'_0$). Dòng "đúng" mới thêm vào bảng làm câu hỏi này lộ rõ hơn bản trước.
- **L09-2-01: định nghĩa ứng với mục tiêu DQN thế nào.** Dòng đầu "Mục tiêu DQN chứa cực đại." không nói $\widehat Q_a$ là giá trị mạng mục tiêu báo tại một trạng thái kế. Ở L09-2-02, sinh viên phải tự đọc $\tau_1=(\mathrm N,\mathrm{ch},1,\mathrm M)$ để thấy vì sao độ chệch của Mát đi vào mục tiêu của $\tau_1$.

### 2. Từng phương pháp

**Phép cực đại, tức ước lượng đơn (L09-2-01 → L09-2-04)**
- *Ý tưởng:* lấy giá trị lớn nhất trong các ước lượng làm ước lượng của giá trị lớn nhất.
- *Cách làm:* ở mỗi lần rút nhiễu, xem hành động nào có ước lượng lớn nhất và báo chính ước lượng đó.
- *Vì sao chệch lên:* giá trị báo về luôn không nhỏ hơn ước lượng của hành động tốt nhất, mà ước lượng này trung bình bằng giá trị đúng lớn nhất (L09-2-04).
- *Không rút ra được:* độ chệch đến từ đâu trong bốn hàng của hình L09-2-02. Hình chỉ tô ô cực đại. Nó không cho thấy toàn bộ $\tfrac5{16}$ đến từ đúng một hàng, hàng mà nhiễu đổi hành động thắng (xem đề xuất C1).

**Ước lượng kép (L09-2-05, L09-2-06)**
- *Ý tưởng:* bản $A$ chọn hành động, bản $B$ báo giá trị của hành động đó.
- *Cách làm:* tìm hành động lớn nhất theo bản $A$, rồi đọc ô của hành động ấy ở bản $B$.
- *Vì sao giải được:* nhiễu của $A$ chỉ quyết định đọc cột nào. Bản $B$ không chệch, nên giá trị đọc được trung bình bằng giá trị đúng của cột đó, và không vượt giá trị đúng lớn nhất.
- *Khác phép cực đại:* phép cực đại là trường hợp riêng $B=A$, cho lại $\tfrac{61}{16}$ (L09-2-06).
- *Không rút ra được:*
  - Hình L09-2-05 chỉ ghi "kỳ vọng 7/2, 7/2, 11/4, 7/2" ở cột bản $B$. Trang không có chữ "độc lập", nên sinh viên không thấy vì sao kỳ vọng ở cột $B$ không đổi theo hàng của $A$.
  - Dòng "vì" ở L09-2-06 ("vì độc lập: biết $\widehat Q^A$ thì $a^*$ là hằng") gán sai vai. $a^*$ cố định khi biết $\widehat Q^A$ vì nó là hàm của $\widehat Q^A$. Giả thiết độc lập cần cho một bước khác: $\widehat Q^B$ vẫn có trung bình $q_a$ khi đã biết $\widehat Q^A$.

**DQN kép (L09-2-07 → L09-2-14)**
- *Ý tưởng:* mạng trực tuyến làm bản $A$ (chọn ở $O'$), mạng mục tiêu làm bản $B$ (đánh giá).
- *Các bước bằng lời (L09-2-10, kể được nhờ chú thích `▷`):*
  - Khởi tạo hai mạng giống nhau và một bộ nhớ rỗng.
  - Mỗi bước môi trường: chọn hành động ε-tham lam theo mạng trực tuyến, thực hiện, lưu mẫu, sang lượt mới nếu lượt kết thúc hoặc bị cắt.
  - Khi đủ mẫu và đến chu kỳ: rút một lô. Với mỗi mẫu, nếu kết thúc thì mục tiêu là phần thưởng; nếu không thì mạng trực tuyến chọn hành động ở quan sát kế và mạng mục tiêu báo giá trị.
  - Đi một bước gradient, tăng bộ đếm, cứ $C$ lần tối ưu thì chép mạng trực tuyến sang mạng mục tiêu.
- *Lượt chạy tay (L09-2-11, L09-2-12):* đọc được từng dòng: mẫu mới ghi đè $\tau_0$, mục tiêu $\tfrac{19}8$ và $\tfrac{19}{16}$, mỗi mẫu đổi một tọa độ, đồng bộ, rồi so với DQN.
- *Vì sao giải được:* thuật toán làm đúng như ước lượng kép. Nhưng mạng mục tiêu là bản chép trễ, nên hai bản không độc lập, và Mệnh đề 09.4 chỉ cho hướng chứ không cho bảo đảm (L09-2-14, L09-2-18).
- *Khác DQN:* chỉ dòng 2.4.2 đổi. Khi hai mạng trùng nhau, mục tiêu trùng mục tiêu DQN (L09-2-09).
- *Không rút ra được:*
  - L09-2-07: vì sao ở Nóng mạng trực tuyến báo nhanh $-\tfrac{129}{32}$ còn mạng mục tiêu báo $\tfrac{15}{16}$. Lý do là mạng trực tuyến đã học từ $\tau_3$.
  - L09-2-08: mục tiêu DQN cũ không có trên trang, nên câu "Chỉ số hạng bootstrap đổi" không kiểm được bằng mắt.
  - L09-2-11:
    - Trang không nhắc $\mathbf q_\theta(o)=o\,\theta$, nên $(\tfrac34;-\tfrac{129}{32})=2\theta$ phải đoán.
    - Ở hàng 5, số $\tfrac38$ vừa là $\theta_{\mathrm{ch}}$ vừa là $Q_{\theta^-}(1,\mathrm{ch})$, nên dễ nhầm mạng.
    - Nhãn "con 2", "con 3" không được giải thích trên mặt trang.
  - L09-2-13: ba lần tính xuôi là ba lần nào. "Tính xuôi" và `gather` chưa được giải thích. Câu "Đọc giá trị ở mạng trực tuyến lại thành cực đại." không nói rõ ai đọc, cực đại của mạng nào, và vì sao đó là lỗi.
  - L09-2-14: "điểm chuẩn hóa theo người chơi" nghĩa là gì, nên $114{,}7\%$ không đọc được.

**Q-learning kép dạng bảng (L09-2-15 → L09-2-17)**
- *Ý tưởng:* hai bảng học riêng; đồng xu chọn bảng được cập nhật; bảng đó chọn $a^*$ ở trạng thái kế, bảng kia báo giá trị.
- *Cách làm:* chọn hành động ε-tham lam theo tổng hai bảng, tung đồng xu, tính mục tiêu bằng cách chọn ở bảng này và đánh giá ở bảng kia, rồi kéo ô vừa đi về phía mục tiêu với bước $\alpha$.
- *Vì sao giải được:* cùng nguyên tắc ước lượng kép. Một bảng của Q-learning thường lấy lại ngay giá trị nó vừa ghi ($\tfrac12$ vào mục tiêu $\tfrac54$, L09-2-15).
- *Khác DQN kép:* bản thứ hai là bảng học riêng, không phải bản chép trễ (L09-2-15). Hình hai nhánh của đồng xu làm rõ ai chọn, ai đánh giá; đây là chỗ v2 tiến bộ nhất.
- *Không rút ra được:*
  - Vì sao chọn hành động theo $Q_1+Q_2$ và vì sao cần đồng xu (L09-2-15, L09-2-16).
  - Ở L09-2-17, "giá trị nhỏ hơn" là tốt hay xấu. Mọi giá trị ở đó đều còn dưới $q_*$.

### 3. Các công thức chính

| Công thức (trang) | Kể lại từ mặt trang | Chỗ thiếu |
|---|---|---|
| $\beta$ (L09-2-01) | (1) trung bình của cực đại các ước lượng; (2) cực đại của giá trị đúng; hiệu dương là chệch lên. Thay số ở hình L09-2-02: $\tfrac{61}{16}-\tfrac72$. | Thiếu "tại một trạng thái" và vai $\widehat Q_a\leftrightarrow Q_{\theta^-}(O',a)$. "Không chệch" chưa được gọi tên ở chỗ $\mathbb E[\xi_a]=0$, dù L09-2-03 dùng chữ này. |
| Bảng ví dụ/phi ví dụ (L09-2-03) | Thêm chệch $-b$ vào cùng nhiễu cho $\beta=\tfrac5{16}-b$. Ước lượng tất định cho $-1$. | Đủ. Phi ví dụ tất định đổi hai thứ (độ chệch và bỏ nhiễu); xem E1. |
| Chuỗi chứng minh Mệnh đề 09.2 (L09-2-04) | Ở mọi hiện thực, cực đại không nhỏ hơn ước lượng của hành động tốt nhất; lấy kỳ vọng. | Không có dòng nối với Nóng (dấu bằng) và Mát (dấu lớn). |
| $\mathbb E[\widehat Q^B_{a^*}]$ (L09-2-05) | $\tfrac34$ số hàng chọn nhanh (giá trị $\tfrac72$), $\tfrac14$ chọn chậm ($\tfrac{11}4$). | Vì sao bản $B$ cho đúng giá trị đúng: thiếu chữ "độc lập" trên trang và trên hình. |
| Chuỗi tháp Mệnh đề 09.4 (L09-2-06) | Lấy trung bình theo $B$ khi đã biết $A$ được $q_{a^*}$, rồi lấy trung bình theo $A$. | Dòng "vì" gán độc lập cho bước "a* là hằng"; xem A3. |
| $y_i$ DQN kép (L09-2-08) | (1) phần thưởng; (2) mặt nạ kết thúc; (3) mạng mục tiêu đánh giá $a^*_i$, do mạng trực tuyến chọn. Thay số trên $\tau_0$: $\tfrac{19}8$. | Thiếu mục tiêu DQN đặt cạnh để thấy số hạng (3) đổi. Dòng thay số trùng L09-2-07. |
| Hệ quả 09.7 (L09-2-09) | Giá trị mạng mục tiêu báo cho một hành động không vượt cực đại của nó; nhân $\gamma$, cộng $R_i$. | $\theta$, $\theta^-$ ở $t=4$ không có trên trang. Câu "nhân, cộng" đứng trước bất đẳng thức mà nó áp vào. |
| Cập nhật ở L09-2-12 | $\delta=y-q$; mỗi mẫu cộng $\tfrac18\delta$ vào tọa độ của hành động. | Nguồn của $q$ ($-\tfrac{129}{64}=Q_\theta(\mathrm M,\mathrm{nh})$) bị che vì viết "$+\tfrac{129}{64}$". Không có dòng rút ý (DQN kép cho cả hai tọa độ thấp hơn DQN). |
| CẬP-NHẬT-KÉP (L09-2-16, L09-2-17) | $Q_u$ chọn $a^*$, $Q_e$ báo giá trị, $Q_u(s,a)$ dịch về $y$. | Chú giải "$Q_u$: bảng cập nhật" nên thêm "và chọn". |

---

## Đề xuất lần trước: đã thực hiện đến đâu

| Đề xuất lần trước | Trang (v2) | Trạng thái | Nhận xét |
|---|---|---|---|
| Giải thích $\mathcal A$, gọi tên nhiễu | 2-01 | **Đã làm, tốt** | "a thuộc tập hành động $\mathcal A$", "giá trị đúng cộng nhiễu". Thêm dòng "Trực quan." |
| Dòng đầu ánh xạ sang $Q_{\theta^-}(O',a)$, "tại một trạng thái" | 2-01 | Chưa | Xem A1. |
| Công thức $c$, $d$ ra khỏi mặt trang; trang ví dụ/phi ví dụ | 2-03 | **Đã làm, tốt** | Bảng ba hàng rõ: không chệch / chệch xuống nhỏ / tất định. |
| Xác suất $\tfrac14$ mỗi hàng | 2-02 | Một phần | Có trong hình (alt), không trên chữ. Đủ nếu nhãn hình giữ đúng. |
| Hình cho thấy phép cực đại "cắt phần âm" | 2-02 | Chưa | Xem C1. Tôi đề xuất một cách vẽ gọn hơn. |
| Câu $\tau_1$ "qua bootstrap" | 2-02 | Một phần | Có $\gamma\beta=\tfrac5{32}$ nhưng không nói $\tau_1$ tới Mát. |
| Câu Nóng thành câu so với Mát | 2-02 | Một phần | Chỉ có $\tfrac{25}2$, thiếu $\tfrac34<2$ ở Mát. |
| Dòng "vì" của Mệnh đề 09.4 nêu độc lập | 2-06 | Một phần, **logic còn lệch** | Đã có chữ "độc lập" nhưng gắn vào bước sai; xem A3. |
| Cột bản $B$: "5/2 hay 9/2, TB 7/2" | 2-05 | Chưa | Xem C2. |
| Nói rõ vai bản $A$, $B$ của hai mạng | 2-07 | **Đã làm** | Câu hai của trang. |
| Nhãn "đã học từ $\tau_3$"; giải thích vì sao xa đúng hơn | 2-07 | Chưa; **nặng hơn** | Dòng "đúng $\tfrac{104}{32}$" mới thêm vào làm lộ câu hỏi mà không trả lời; xem A2. |
| Chạy tay đủ dòng 2.1 → 2.4.4, cột "Dòng" | 2-11, 2-12 | **Đã làm, tốt** | Tách hai trang hợp lý. "Nhắc lại:" quy tắc từng tọa độ giải được câu "vì sao chỉ đổi một thành phần". |
| Ghi rõ $Q_{\theta^-}(1,\mathrm{ch})=\tfrac38$, nguồn của $q$ | 2-11, 2-12 | Chưa | Xem A4. |
| Q-learning kép: ai chọn $a^*$, khác DQN kép, hình hai bảng | 2-15 | **Đã làm, tốt** | Hình đồng xu hai nhánh trả lời đúng chỗ thiếu. |
| Tách cột "một bảng" | 2-17 | **Đã làm** | |
| $\tfrac{29}{32}=\tfrac{116}{128}$; "thấp hơn là xa hơn" | 2-17 | Chưa | Xem A6. |
| Đặt mục tiêu DQN cạnh mục tiêu DQN kép, bỏ thay số trùng | 2-08 | Chưa | Xem A5. |
| Chuyển 2-09 ra sau chạy tay | 2-09 | Giữ nguyên, có lý do | Chấp nhận được: 2-07 → 2-09 là cụm khái niệm "mục tiêu DQN kép", và 2-09 làm trang tính chất cùng phi ví dụ. 2-11 cũng cần kết quả này ("bước đầu tiên tách"). Tôi không trừ điểm. |
| Ba làn tính xuôi; giải thích "tính xuôi", `gather` | 2-13 | Chưa | Câu "Hàm: …" cụt đã bỏ, nhưng câu 3 mới cũng chưa đủ nghĩa; xem C3. |
| Biểu đồ Atari, nghĩa của % | 2-14 | Chưa | Nguồn bài báo còn bị chuyển *khỏi* mặt trang; xem B2. |
| Hình bốn ô "bản chọn → bản đánh giá" | 2-18 | Chưa | Xem C4. |
| "gần đúng độc lập" → "không độc lập" | 2-18 | **Đã làm** | "Hai bản đều không độc lập." |
| "Hướng giảm chệch" không phải bảo đảm | 2-18 | Chưa | Xem D1. |
| Điều kiện hội tụ của Q-learning kép | 2-18 | **Đã làm**, thiếu chi phí | Thiếu "gấp đôi bộ nhớ", dù bảng 1.5 của phần chung hứa có. |
| Bộ ba bất ổn ở lần dùng đầu | 2-18 | **Đã làm** | Nêu đủ ba thành phần, không dùng tên chưa giải thích. |
| CartPole $109{,}5>100$ | 2-18 | Chưa | Bảng 1.5 ghi "L09-2-18 (phạm vi, CartPole)" nhưng mặt trang không có; xem D2. |
| Câu "trường hợp riêng" viết đủ | 2-09 | Một phần | Xem E4. |
| Nhãn "Kết luận:", "Chứng minh." | 2-06, 2-09 | **Đã làm** | |
| Chú thích `▷` cho siêu tham số; "dòng 2 bản A, dòng 3 bản B" | 2-10 | **Đã làm, nhưng đặt sai cột** | Cột trái nay 17 dòng, vượt trần 14; xem E2. Chú thích dòng DQN cũ chưa thêm. |
| Listing Q-learning kép: đánh số 2.1, Đầu vào/Đầu ra | 2-16 | **Đã làm** | $M$ vẫn trùng Mát; dòng khởi tạo hai bảng chưa tô. |
| Câu hỏi vận dụng $C=1$ | 2-19 | **Đã làm** | Lời giải chưa bác phương án B; xem A7. |
| Khóa 4, 5 của trang tiêu đề; thêm khóa giới hạn | 2-00 | Một phần | Khóa 4 vẫn thiếu "của mục tiêu DQN kép"; xem E3. |

Tóm lại: v2 làm tốt phần chạy tay, listing có chú thích, Q-learning kép có hình, trang ví dụ/phi ví dụ, và độ chính xác của giả thiết hội tụ. Các đề xuất về **hình mang cơ chế** (2-02, 2-05, 2-13, 2-14, 2-18) và **lời giải thích "thấp hơn nhưng xa hơn"** (2-07) gần như chưa làm.

---

## Kiểm trình tự NT-RL-14 (mười bước)

| Bước | Bài toán 1 (mạch 1–2) | Đánh giá | Bài toán 2 (theo bảng 1.5 phần chung) | Đánh giá |
|---|---|---|---|---|
| 1. Bài toán | L09-1-05, L09-1-12 | đạt | L09-1-08, L09-1-12 | đạt |
| 2. Ví dụ | L09-1-05 (xe đua), L09-1-06 (CartPole, một dòng) | đạt (TB25) | L09-1-09 | đạt |
| 3. Ứng dụng có nguồn | L09-1-07 (Atari) | nguồn chỉ ở ghi chú diễn giả (1.10); ở mạch 2, L09-2-14 cũng bỏ nguồn khỏi mặt trang | L09-1-10 (AlphaGo) | ghi chú chỉ dẫn Sutton và Barto (2018); thiếu Silver và cộng sự (2016) như yêu cầu (câu hỏi 3) |
| 4. Tính chất | L09-2-01 → 2-06 | đạt; khung định nghĩa → ví dụ → phi ví dụ → tính chất đủ cho "độ chệch" và "ước lượng kép" | L09-3-01 → 3-13 | đạt |
| 5. Ý tưởng + cập nhật tính tay | L09-2-07 (một mục tiêu), 2-08, 2-09 | đạt; $\tfrac{19}8$ lặp ở 2-07 và 2-08 | L09-4-01, 4-02 | đạt |
| 6. Listing → chạy tay hiện dần | L09-2-10 → 2-11, 2-12 | đạt, mọi dòng có mặt; listing vượt trần 14 dòng/cột | L09-4-03 → 4-04 | đạt |
| 7. Cài đặt | L09-2-13 | đạt về vị trí; nội dung chưa đủ nghĩa | L09-4-05 | đạt |
| 8. Đánh giá | L09-2-14 (chi phí, Atari) và **L09-2-18 (phạm vi, sau vòng cải tiến)** | **lệch**: đánh giá của DQN kép bị vòng Q-learning kép cắt đôi | L09-4-06 → 4-09 | đạt |
| 9. Cải tiến | L09-2-15 → 2-17, vòng rút gọn; giới hạn có số ($\tfrac54$) | đạt về nội dung; câu nối từ 2-14 ("chép trễ") nay có lý do. Chưa có mạch "cải tiến" riêng (câu hỏi 2) | không có; "đường cơ sở" chỉ gọi tên ở L09-5-06 | đúng ranh giới Bài 10 |
| 10. Câu hỏi, bài tập | L09-2-19, L09-2-20 | đạt | L09-3-14/15, L09-4-10/11; tổng hợp có lời giải L09-4-12/13 ở cuối mạch nội dung cuối | đạt |

Điểm trừ "Mạch dẫn dắt":
- (a) **L09-2-14 → L09-2-15 → … → L09-2-18:** giới hạn chính của DQN kép (không bảo đảm hết chệch lên, bộ ba bất ổn) nằm sau Q-learning kép. Ở 2-14 sinh viên mới biết "chép trễ" mà chưa biết hệ quả. Cách sửa xem B1.
- (b) **L09-2-07 / L09-2-08:** cùng một phép tính $\tfrac{19}8$ trên $\tau_0$ xuất hiện hai lần. Trang 2-08 không đẩy câu hỏi thêm bước nào bằng dòng đó. Cách sửa xem A5.
- (c) **L09-2-07 → L09-2-18:** câu hỏi "thấp hơn có đúng hơn không" mở ở 2-07 và chỉ khép ở 2-18. Cách sửa xem A2.

Ranh giới với Bài 08 đạt: chỉ có "Nhắc lại:" $\theta$, $\theta^-$, quy tắc cập nhật, siêu tham số. Ranh giới với Bài 10 đạt: không có nội dung đường cơ sở hay actor–critic.

---

## Góp ý theo trang (theo thứ tự nên sửa)

### A. Để sinh viên tự kể lại được

**A1. L09-2-01 (Ý đồ, Liên kết ví dụ–toán)**
- Dòng đầu: "Mục tiêu DQN lấy cực đại tại $O'$." (10 âm tiết, thay cho 8).
- Chú giải (1): "trung bình cực đại tại một trạng thái" (bỏ "của" để bù).
- Sau $\mathbb E[\xi_a]=0$ thêm "(không chệch)", vì L09-2-03 dùng chữ này mà chưa trang nào gọi tên. Nếu vượt 40, rút "giá trị đúng cộng nhiễu" thành "đúng cộng nhiễu". Cần đo lại; trang đang 39/40.

**A2. L09-2-07 (Ý đồ, Mạch dẫn dắt)**
- Bỏ câu hai "Mạng trực tuyến là bản $A$ …" (khoảng 17 âm tiết) và chuyển thành hai nhãn trên hình: "bản A: chọn" ở hàng dưới, "bản B: đánh giá" ở hàng trên (mỗi nhãn ≤ 5 âm tiết).
- Thêm nhãn "đã học $\tau_3$" cạnh ô $-\tfrac{129}{32}$.
- Dòng cuối mới: "DQN kép bỏ phần $\tfrac3{32}$ do chọn nhanh; sai số chung ở Nóng vẫn còn." (khoảng 16 âm tiết; trang về khoảng 32/40). Sinh viên khi đó hiểu vì sao $\tfrac{76}{32}$ xa $\tfrac{104}{32}$ hơn mà vẫn đúng hướng ($\tfrac3{32}=\tfrac12(\tfrac{15}{16}-\tfrac34)$, ghi chú Ví dụ 09.5).

**A3. L09-2-06 (Cân bằng trực giác–chứng minh, Hiểu trực quan thuật toán)**
- Sửa dòng "vì" thành: "vì $a^*$ là hàm của $\widehat Q^A$, và $\widehat Q^B$ độc lập với $\widehat Q^A$ nên vẫn có trung bình $q_a$."
- Để giữ trần 50, bỏ dòng đầu "Kết quả ở Mát đúng tổng quát." (7 âm tiết); dòng "Giả thiết:" đã nói đó là phát biểu tổng quát.
- Đây là giả thiết mà DQN kép và Q-learning kép vi phạm (2-18), nên nó phải đứng đúng ở bước then chốt.

**A4. L09-2-11, L09-2-12 (Liên kết ví dụ–toán)**
- L09-2-11:
  - Dòng "Nhắc lại:" thêm "$\mathbf q_\theta(o)=o\,\theta$" (khoảng +3; trang về khoảng 36/40).
  - Ở hàng "con 3", viết $\mathbf q_{\theta^-}(2)=(\tfrac34;\tfrac{15}{16})$ trước khi lấy $\tfrac34$.
  - Ở hàng 5, viết $\tD{Q_{\theta^-}(1,\mathrm{ch})}=\tfrac38$.
  - Đổi "con 2", "con 3" thành "hàm con, dòng 2" hoặc tên hàm MỤC-TIÊU-DQN-KÉP.
  - Hàng 2.2 thêm "(bộ nhớ đầy, $N=4$)" để thấy vì sao $\tau_0$ bị ghi đè.
- L09-2-12:
  - Hàng 1 viết $\tfrac{19}8-(-\tfrac{129}{64})$ để thấy $q=Q_\theta(\mathrm M,\mathrm{nh})$.
  - Dòng "Nhắc lại:" viết $\tfrac\alpha{\lvert B\rvert}$ thay cho $\tfrac\alpha2$.
  - Thêm một fragment cuối: "DQN kép cho cả hai tọa độ thấp hơn DQN, vì cả hai mục tiêu nhỏ hơn." (trang 34 → khoảng 40; nếu vượt, rút dòng đầu).

**A5. L09-2-08 (Từ lý thuyết đến thuật toán, Mạch dẫn dắt)**
- Thay công thức hiển thị thứ hai (dòng thay số trùng 2-07) bằng **mục tiêu DQN** ("Nhắc lại:") thẳng hàng dưới mục tiêu DQN kép, số hạng (3) của mỗi công thức tô nền #FFE9A8.
- Đưa con số vào chú giải (3): "ở $\tau_0$: $\tfrac34$ thay cho $\tfrac{15}{16}$".
- Câu "Chỉ số hạng bootstrap đổi" khi đó được hình chứng minh. Trang này cũng làm sẵn quan hệ "trường hợp riêng" mà 2-09 phát biểu.

**A6. L09-2-17 (Liên kết ví dụ–toán)**
- Fragment 5: "Q-learning kép cho giá trị nhỏ hơn ($\tfrac{116}{128}<\tfrac{117}{128}$, $\tfrac14<\tfrac5{16}$) vì bảng đánh giá không là bảng vừa ghi."
- Bỏ "Hết lượt," để bù. Cần đo; mục tiêu ≤ 40.

**A7. L09-2-19 (Hiểu trực quan thuật toán)**
- Lời giải theo quy ước 1.9 của phần chung (nêu đáp án và bác phương án nhiễu hấp dẫn nhất): "A. Với $C=1$, trước mỗi lần tối ưu $\theta^-=\theta$, nên hai mục tiêu bằng nhau; cùng $\theta$ ban đầu thì $\theta$ trùng ở mọi bước. B sai: DQN kép chỉ thấp hơn khi hai mạng chọn khác nhau."
- Đề hỏi nên nêu bối cảnh: "Trong lượt chạy tay ở trên, với $C=1$, …".

### B. Trình tự

**B1. Đánh giá của DQN kép đứng liền (L09-2-14, L09-2-18)**
- L09-2-14 (53/80) thêm một dòng: "Hai mạng không độc lập: Mệnh đề 09.4 chỉ cho hướng giảm chệch; xấp xỉ hàm, bootstrap, học khác chính sách vẫn còn." (khoảng 25 âm tiết → khoảng 78/80). Chi phí, kết quả và phạm vi của DQN kép khi đó xong trước cải tiến.
- L09-2-18 giữ vai so sánh hai thuật toán, rút ô DQN kép tương ứng. Không thêm trang.

**B2. L09-2-14: nguồn trên mặt trang**
- Bảng có số đo phải có nguồn trên trang: thêm dưới bảng "van Hasselt, Guez và Silver (2016), Bảng 1".
- Nếu trang vượt 80 sau B1, đổi dòng "Điều kiện: …" (nhãn không hợp lệ, xem E5) thành một ô đầu bảng "cùng siêu tham số của DQN".

### C. Trực quan hóa

**C1. L09-2-02: hình cho thấy độ chệch đến từ đâu**
- Trong khung Mát, thêm cột hẹp "cực đại − $\widehat Q_{\mathrm{nh}}$" với bốn giá trị $0$, $0$, $\tfrac54$, $0$. Ô $\tfrac54$ (hàng $(\tfrac{15}4;\tfrac52)$) tô vàng, nhãn "chậm thắng nhờ nhiễu". Dưới cột: "$\tfrac14\cdot\tfrac54=\tfrac5{16}=\beta$".
- Trong khung Nóng, cột tương ứng toàn $0$, nhãn "$\beta=0$".
- Hình khi đó mang cùng lúc ba ý:
  - toàn bộ độ chệch đến từ hàng nhiễu đổi hành động thắng;
  - cột này chính là hiệu $\max_a\widehat Q_a-\widehat Q_{a^\circ}\ge0$ của chứng minh ở L09-2-04, với $a^\circ$ là nhanh ở Mát và chậm ở Nóng;
  - Nóng là trường hợp dấu bằng.
- L09-2-04 khi đó thay dòng đầu bằng "Ở Nóng chậm luôn thắng: dấu bằng; ở Mát thì không." (khoảng 11 âm tiết thay 10; trang khoảng 47/50).
- Câu $\tau_1$ ở L09-2-02: "$\tau_1=(\mathrm N,\mathrm{ch},1,\mathrm M)$ tới Mát, nên mục tiêu của nó chệch $\gamma\beta=\tfrac5{32}$."

**C2. L09-2-05: hình đặt cạnh hình 2-02**
- Trên cột bản $B$ ghi "bản B độc lập, cùng nhiễu ±1".
- Ở mỗi hàng chọn nhanh: "$\tfrac52$ hay $\tfrac92$ → TB $\tfrac72$". Ở hàng chọn chậm: "$\tfrac74$ hay $\tfrac{15}4$ → TB $\tfrac{11}4$".
- Hàng $(\tfrac{15}4;\tfrac52)$ tô vàng như ở 2-02, kèm nhãn so sánh "một bản: $\tfrac{15}4$ · hai bản: $\tfrac{11}4$". Dưới hình: "$\tfrac14(\tfrac{11}4-\tfrac72)=-\tfrac3{16}$".
- Sinh viên thấy cùng một hàng gây ra cả $+\tfrac5{16}$ của phép cực đại lẫn $-\tfrac3{16}$ của ước lượng kép. Ước lượng kép đổi nhiễu dương của hành động thắng thành giá trị đúng (thấp hơn) của nó. Đây cũng là trực giác cho câu "ước lượng kép có thể chệch xuống" ở 2-18.

**C3. L09-2-13: ba làn tính xuôi**
- Hình ba làn:
  - $O_i\to\theta\to q_i$, nhãn "có gradient";
  - $O'_i\to\theta\to$ argmax $\to a^*_i$, nhãn "chỉ lấy chỉ số";
  - $O'_i\to\theta^-\to$ "lấy ô $a^*_i$" $\to y_i$, nhãn "không gradient".
- Một mũi tên đỏ gạch chéo từ làn 2 thẳng sang $y_i$, nhãn "lỗi: thành cực đại".
- Chữ trên trang còn một câu: "Đọc giá trị của $a^*$ ở mạng trực tuyến cho lại phép cực đại của mạng đó và đưa gradient vào mục tiêu."
- "Tính xuôi" giải thích một lần, ví dụ "tính xuôi (forward pass): một lần đưa quan sát qua mạng". `gather` thay bằng nhãn "lấy ô $a^*$" (tên hàm để ở ghi chú diễn giả).

**C4. L09-2-18: hình bốn bậc "bản chọn → bản đánh giá"**
- Bốn ô ngang:
  - ước lượng đơn: "cùng một bản" → "chệch lên";
  - ước lượng kép: "độc lập" → "không chệch lên";
  - DQN kép: "bản chép trễ" → "chỉ có hướng";
  - Q-learning kép: "bảng học riêng" → "hội tụ tới $q_*$".
- Bảng hiện tại có thể giữ ở dạng rút gọn bên dưới, hoặc bỏ để lấy chỗ cho D1, D2. Hình gom cả mạch về một cấu trúc. Đây là trang "So sánh", trần 80.

**C5. L09-2-14: biểu đồ cột**
- Thay bảng bằng biểu đồ cột ghép: hai nhóm (trung vị, trung bình), mỗi nhóm hai cột DQN, DQN kép, có vạch ngang 100 % mang nhãn "bằng người chơi".
- Ý nghĩa của 100 % chưa có trong ghi chú (câu hỏi 3).

### D. Độ chính xác so với ghi chú

**D1. L09-2-18, ô "Có bảo đảm" của DQN kép.** "Hướng giảm chệch do chọn" là định hướng; ghi chú nói "cho hướng giảm độ chệch, không cho số". Bảo đảm thật là Hệ quả 09.7: "trên cùng $\theta$, $\theta^-$, mục tiêu không vượt mục tiêu DQN".

**D2. L09-2-18, dòng cuối.** Dòng $\tau'_0$ có thể chuyển sang A2 (cùng ý, trên $\tau_0$). Chỗ trống dùng cho dòng của Tình huống 09.1: "Trên CartPole, $Q_0$ trung bình của DQN kép vẫn $109{,}5$, trên cận $100$." Dòng này nối với $108{,}5>100$ của mạch 1 và cho con số cụ thể cho "không bảo đảm hết chệch lên". Ô Q-learning kép thêm "gấp đôi bộ nhớ, không thêm tính toán". Ước lượng khoảng 79/80; cần đo.

**D3. L09-2-09.** "**Chứng minh.** Nhân $\gamma$, cộng $R_i$ hai vế:" đứng trước bất đẳng thức gốc. Nên viết "Nhân $\gamma\ge0$ rồi cộng $R_i$ vào hai vế của:". Câu cuối cần $\theta$, $\theta^-$ ở $t=4$; xem E4.

### E. Mật độ, nhãn, yêu cầu chung

**E1. L09-2-03 (phi ví dụ vi phạm đúng một thuộc tính).** $\widehat Q_a=q_a-1$ tất định đổi hai thứ: trung bình nhiễu và bỏ luôn nhiễu, tức bỏ cả cơ chế "cực đại ưu tiên nhiễu dương". Đề xuất thay hàng 3 bằng "cùng nhiễu, chệch xuống $1$: $q_a+\xi_a-1$, $\beta=\tfrac5{16}-1=-\tfrac{11}{16}$". Khi đó hàng 2 và hàng 3 chỉ khác độ chệch, và dòng kết rõ hơn: "dấu của $\beta$ do độ chệch của ước lượng so với $\tfrac5{16}$ của nhiễu". Ghi rõ "hàng 3 tô nền" là hàng nào.

**E2. L09-2-10 (trần dòng listing).** Cột trái hiện có 17 dòng: tên thủ tục, 3 dòng `▷`, 13 dòng thân. Trần là 14 dòng mỗi cột. Dòng `▷` thứ ba (khoảng 70 ký tự) cũng khó vừa nửa trang. Cách sửa:
- chuyển ba dòng `▷` siêu tham số sang cột phải, dưới hàm con; cột phải thành khoảng 9 dòng, cột trái 14;
- thêm vào hàm con dòng chú thích "▷ DQN: trả r + γ maxa′ [qθ⁻(o′)]a′" để thấy dòng 3 đổi gì.

**E3. L09-2-00 (khóa là kiến thức thu được).** Gợi ý năm khóa:
1. giữ khóa 1;
2. giữ khóa 2;
3. "mục tiêu DQN kép: mạng trực tuyến chọn, mạng mục tiêu đánh giá; mục tiêu DQN là trường hợp riêng khi hai mạng trùng nhau";
4. "Q-learning kép: bảng được cập nhật chọn, bảng kia đánh giá";
5. "hai bản không độc lập: chỉ giảm chệch có hướng, không bảo đảm hết chệch lên".

**E4. L09-2-09 ("trường hợp riêng").** Viết đủ: "Mục tiêu DQN là trường hợp riêng của mục tiêu DQN kép khi $\theta^-=\theta$: ở $t=4$, vừa đồng bộ, cả hai cho $\tfrac{79}{32}$ trên $\tau_0$." Trang 49/50 và theo cách đếm chặt đang có khoảng 7 ký hiệu nội dòng ($Z_i$, $\gamma$, $R_i$, $\theta^-$, $\theta$, $t$, $\tau_0$), trên trần 4. Đề xuất bỏ "với $Z_i=0$" khỏi Kết luận và đưa vào "Giả thiết:" ngắn, hoặc bỏ dòng đầu "DQN kép không nâng mục tiêu." Người viết deck cần đo bằng `deck_lint.py`.

**E5. Nhãn ngoài danh sách được phép.** "Điều kiện:" ở L09-2-14: đổi thành "Giả thiết:" hoặc một câu đủ ("Hai thuật toán dùng cùng siêu tham số đã chỉnh cho DQN."). Về "Phi ví dụ:" ở L09-2-03, xem câu hỏi 1.

**E6. L09-2-16.** $M$ vừa là MDP, vừa là Mát ($\mathrm M$), vừa là số lượt ở L09-4-03. Nên đổi tên đối số, ví dụ "Q-LEARNING-KÉP(môi trường)". Dòng 1 "Q1 ← 0; Q2 ← 0" và dòng 3 cũng là dòng đổi so với Q-learning nên tô. Chú giải sửa thành "$Q_u$: bảng cập nhật và chọn".

**E7. Tên chưa giải thích ở lần dùng đầu:** "tính xuôi", `gather` (L09-2-13); "điểm chuẩn hóa theo người chơi" (L09-2-14).

---

## Câu hỏi cho tác giả

*(Các điểm dưới đây chỉ sửa được bằng cách trái một luật cố định, hoặc cần tác giả quyết. Tôi không tính chúng vào điểm.)*

1. **Nhãn "Phi ví dụ:"** (L09-2-03). Phần chung ghi nhãn này theo chốt C2 (như deck 08), nhưng nó không nằm trong danh sách nhãn của luật cố định, mà khung khái niệm của tác giả lại đòi phi ví dụ. Tác giả cho thêm nhãn này vào danh sách, hay viết thành câu không nhãn?
2. **Mạch "cải tiến" riêng.** NT-RL-14 ghi mỗi bài toán có một mạch "tính chất + thuật toán chính", rồi một mạch "cải tiến". Bài 09 gộp Q-learning kép vào mạch 2. Ở bài toán 2, tính chất (mạch 3) lại tách khỏi thuật toán chính (mạch 4). Tách Q-learning kép thành mạch riêng cần thêm một trang tiêu đề. Nếu deck đã ở trần 72 trang thì phải bỏ một trang khác. Tác giả chấp nhận cấu trúc năm mạch hiện tại không?
3. **Nội dung chưa có trong ghi chú.** Định nghĩa "điểm chuẩn hóa theo người chơi" (cần cho L09-2-14) và nguồn Silver và cộng sự (2016) cho AlphaGo (yêu cầu ở mạch mở đầu; ghi chú chỉ dẫn Sutton và Barto 2018, tr. 444–446) đều chưa có trong ghi chú, mà ghi chú là nguồn duy nhất. Có bổ sung ghi chú trước không?
4. **"Liên hệ thực tế" trong khung khái niệm.** Liên hệ thực tế của "độ chệch của phép cực đại" và "ước lượng kép" hiện nằm ở mạch 1 (CartPole) và L09-2-14 (Atari). Các trang 2-01, 2-04, 2-06 đều sát trần. Đặt liên hệ thực tế ở trang khác như vậy có được tính là đủ không?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy vì sao cần nhờ $\tfrac5{16}$ và $\tfrac5{32}$, câu nối của 2-05 và cầu "chép trễ" ở 2-14; nhưng ở 2-07 mục tiêu DQN kép xa giá trị đúng hơn mà không có lời giải thích, và 2-01 chưa ánh xạ $\widehat Q_a$ sang giá trị mạng mục tiêu tại $O'$. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: listing có chú thích, chạy tay đủ dòng và hình đồng xu cho kể lại được DQN kép và Q-learning kép; còn ba lần tính xuôi chỉ bằng chữ (2-13), dòng "vì" của Mệnh đề 09.4 gán sai vai độc lập (2-06), và vì sao mạng trực tuyến khác mạng mục tiêu ở 2-07. |
| Mạch dẫn dắt | 8 | Mốc 8: mỗi trang đẩy câu hỏi thêm một bước, 2-09 nay hợp lý trong cụm khái niệm; còn đánh giá DQN kép bị vòng cải tiến cắt đôi (2-14 / 2-18) và $\tfrac{19}8$ lặp ở 2-07, 2-08. |
| Trực quan hóa | 8 | Mốc 8: bốn hình mang ý chính, có hình mới ở 2-15; nhưng hình 2-02, 2-05 chưa cho thấy độ chệch đến từ hàng nào, và ba lần tính xuôi (2-13), kết quả Atari (2-14), thang bảo đảm (2-18) vẫn ở chữ hoặc bảng. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi công thức chính có dòng thay số đúng, quy tắc từng tọa độ đã nhắc ở 2-12; còn vai của $\widehat Q_a$ (2-01), $\mathbf q_\theta(o)=o\theta$ và $\tfrac38$ hai nghĩa (2-11), và nghĩa của phần trăm Atari (2-14). |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: Mệnh đề 09.2, 09.4 và Hệ quả 09.7 đều có chứng minh trên trang và ví dụ số; nhưng dòng "vì" của Mệnh đề 09.4 gắn độc lập vào bước sai (2-06), và chứng minh 09.2 chưa nối với Mát và Nóng (2-04). |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: dòng đổi và hai dòng của hàm con gắn với bản $A$, $B$ của ước lượng kép, Q-learning kép có hình vai; còn dòng chọn theo $Q_1+Q_2$ và đồng xu chưa gắn với tính chất nào (2-15, 2-16), và mục tiêu DQN cũ không đặt cạnh để thấy chỗ đổi (2-08). |
