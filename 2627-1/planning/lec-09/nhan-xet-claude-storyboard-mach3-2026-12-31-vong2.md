# Nhận xét của Claude CLI (thay Codex): storyboard mạch 3 "Chính sách tham số hóa và định lý gradient chính sách", Bài 09 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-09/storyboard.md` tại `16a5b32` cộng thay đổi chưa commit; 16 trang (L09-3-00, L09-3-01, L09-3-02, L09-3-03, L09-3-04, L09-3-05, L09-3-06, L09-3-08, L09-3-07, L09-3-11, L09-3-09, L09-3-10, L09-3-13, L09-3-12, L09-3-14, L09-3-15).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach3-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,07).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 3 "Chính sách tham số hóa và định lý gradient chính sách", Bài 09: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
# Báo cáo rà storyboard mạch 3, Bài 09, bản v2: "Chính sách tham số hóa và định lý gradient chính sách"

Tôi đã đọc bản v2 (L09-3-00 đến L09-3-15), nhận xét vòng trước, `storyboard-chung.md` và các mục 1, 3, 4.1–4.2 cùng phần Đọc thêm của `ghi-chu.md`. Các số mới của v2 tôi tính lại đều đúng:

- bảng $q_\pi$: $\tfrac{29}{17}$, $\tfrac{19}{17}$, $\tfrac2{17}$, $-10$;
- bảng $\nu^\pi_\gamma$: $\tfrac{14}{17}$, $\tfrac2{17}$, $\tfrac1{17}$ (tôi kiểm qua $w=(\tfrac{28}{17};\tfrac4{17})$);
- quy tắc chuỗi có dấu: $(-\tfrac{280}{289})\cdot\tfrac14\cdot(-1)+(-\tfrac{688}{289})\cdot\tfrac12\cdot(-1)=\tfrac{414}{289}$;
- $G_0=\tfrac74$ của lượt 1, tích thừa số $\tfrac1{128}$;
- các phương án của L09-3-14.

Có một câu sai về nội dung: dòng đầu của L09-3-13 ghi "Ba cách cho cùng gradient", nhưng hàng sai phân hữu hạn trong chính bảng đó cho $1{,}4023$, không phải $1{,}4325$.

---

## 1. Kể lại như sinh viên

*Tôi đóng vai sinh viên học lần đầu và chỉ đọc mục "Mặt trang" cùng hình dự kiến.*

### 1.1 Ý đồ của mạch

Chính sách tham lam "nhảy" khi $\Delta$ đổi dấu (3-01). Trên đặc trưng mức nóng nó chỉ cho hai chính sách: luôn chậm ($J=2$) và luôn nhanh ($J=-\tfrac23$), là hai vạch ngang trên hình 3-04. Mạch này thay nó bằng một họ phân phối khả vi theo $\theta$, cụ thể là softmax. Mạch đo mỗi chính sách bằng $J$ và thấy đường $J$ của softmax vượt vạch 2, với đỉnh khoảng $2{,}29$. Muốn leo lên đỉnh thì cần $\nabla J$. Sai phân hữu hạn cần nhiều giá trị $J$, mỗi giá trị lấy trung bình trên nhiều lượt (3-05). Vì vậy mạch xây hàm điểm, tách xác suất của một lượt thành phần chính sách và phần động lực, rồi phát biểu $\nabla J$ là kỳ vọng trên lượt. Cuối mạch, định lý được kiểm bằng số tại $\theta=0$.

Chỗ sinh viên chưa kể được:

- **Vì sao định lý giải được bài toán 2: không rút ra được từ trang chiếu (L09-3-10, L09-3-13).** Cột "Cần biết" mới ở 3-13 cho thấy ba cách kiểm cần mô hình $p$, cần $q_\pi$ và $\nu$, hoặc cần giá trị $J$ ở hai $\theta$. Nhưng chính dạng quỹ đạo của định lý không có hàng nào trong bảng. Cũng không có câu nào nói dạng đó chỉ cần các lượt do $\pi_\theta$ hiện tại sinh cùng công thức của $\pi_\theta$. Câu hỏi của mạch ("ước lượng được từ một lượt, không cần $p$") vì thế không có câu trả lời trên trang.
- **$\theta$ đổi vai: không rút ra được từ trang chiếu (L09-3-01, L09-3-03).** Trang 3-01 chỉ ghi "khả vi theo $\theta\in\mathbb R^d$". Trang 3-03 lại viết "ε-tham lam theo $Q_\theta$", nên sinh viên không biết $\theta$ lúc này là tham số của mạng Q hay của chính sách.

### 1.2 Từng phương pháp

**(a) Chính sách tham số hóa và softmax (3-01 đến 3-03)**
- *Ý tưởng:* biến sở thích của mỗi hành động thành xác suất dương, xác suất này đổi mượt theo $\theta$.
- *Các bước:* tính sở thích từ đặc trưng, lấy mũ, chia cho tổng. Trên xe đua, xác suất chọn nhanh là $\Lambda(\Delta)$ ở Mát và $\Lambda(2\Delta)$ ở Nóng; trang đã có $o(\mathrm M)=1$, $o(\mathrm N)=2$.
- *Vì sao giải được vấn đề:* xác suất không nhảy (hình 3-03), và lớp này có chính sách với $J>2$ (hình 3-04).
- *Chỗ hổng:*
  - $e_a$ chưa được giải thích. Bước "softmax hai hành động là logistic của hiệu hai sở thích" không có trên trang (3-02).
  - Sở thích $o(s)\theta_a$ trùng $Q_\theta$ của mạch trước. Đây là chỗ cho thấy softmax khác tham lam ở đâu, nhưng không rút ra được từ trang chiếu (3-03).
  - Hiển thị $\sum_a\pi_\theta=1$ ở 3-01 không áp được cho chính sách Gaussian, mà 3-03 lại nói Gaussian "cũng là chính sách tham số hóa". Sinh viên thấy hai trang mâu thuẫn nhau.
  - Hình ở 3-03 vẽ softmax, trong khi tiêu đề nêu Gaussian. Sau trang này Gaussian không được dùng lại.

**(b) Sai phân hữu hạn (3-05)**
- *Ý tưởng:* đẩy từng tọa độ một đoạn $\epsilon$ rồi đo $J$ đổi bao nhiêu.
- *Chỗ hổng:* "sai số bị nhân $\tfrac1\epsilon$" vẫn là một cụm cụt. Sai số nào bị nhân, và với $\epsilon=0{,}1$ thì nhân bao nhiêu lần, không rút ra được từ trang chiếu (3-05).

**(c) Hàm điểm (3-06 đến 3-08)**
- *Ý tưởng:* gradient của log xác suất của hành động. Tác tử tính được nó vì biết công thức của chính sách.
- *Các bước (softmax):* lấy đặc trưng của hành động đã làm, trừ đặc trưng trung bình theo chính sách.
- *Vì sao cần log:* v2 đã có câu "Vì $\nabla\pi=\pi\psi$, tổng có trọng số $\pi_\theta$ vẫn là kỳ vọng". Câu này thiếu hai chữ "gradient của". Đọc đúng nguyên văn, nó nói một điều hiển nhiên (một tổng có trọng số $\pi$ thì là kỳ vọng), không phải điều then chốt (gradient của một trung bình theo $\pi_\theta$ lại là một trung bình theo $\pi_\theta$). Rút ra được một phần (3-06).
- *Chỗ hổng:* dòng "vì $\nabla\log\sum_b\dots$ bằng hạng (2)" không cho thấy log tách thành hai hạng (3-07).

**(d) Xác suất quỹ đạo (3-09)**
- *Ý tưởng:* xác suất của một lượt là tích các thừa số chính sách và thừa số động lực. Lấy log rồi lấy gradient thì các thừa số động lực mất đi.
- *Đã có:* định nghĩa $\psi_t$; nhãn "hàng động lực, không chứa θ" trên hình.
- *Chỗ hổng:*
  - Vì sao cần $\nabla\log p_\theta(\zeta)$: mẹo tỉ số khả năng chỉ xuất hiện ở 3-11.
  - Hình không ghi trạng thái, hành động và phần thưởng của từng bước. Alt chỉ ghi "ψ của từng hành động", không có giá trị, nên sinh viên không tự kiểm được hàng hàm điểm.

**(e) Định lý gradient chính sách (3-10, 3-11)**
- *Các bước:* chạy một lượt; ở mỗi bước, lấy lợi tức từ bước đó, nhân chiết khấu và hàm điểm, rồi cộng lại.
- *Vì sao bỏ được phần thưởng quá khứ:* v2 đã nói được (3-11). $G_{<t}$ là hàm của lịch sử, và Mệnh đề 09.16 cho kỳ vọng có điều kiện của hàm điểm bằng 0.
- *Chỗ hổng:* số hạng $\gamma^tG_t\psi_t$ làm gì với xác suất của $A_t$: không rút ra được từ trang chiếu (3-10). Chú giải vẫn chỉ ghi tên ba hạng. Số $(-\tfrac78;\tfrac78)$ của lượt 1 tính được, nhưng trang không nói nó làm tăng xác suất chọn nhanh ở Mát vì $G_0>0$. Dòng "Lượt 1:" cũng không nêu $(S_0,A_0)=(\text{Mát},\text{nhanh})$.

**(f) Dạng phân bố chiếm dụng (3-12)**
- Dòng đầu mới, "Thay $G_t$ bằng kỳ vọng của nó, $q_\pi$", đã cho được ý tưởng. Bảng $q_\pi$ và $\nu$ cũng có trên trang.
- *Không rút ra được:* vì sao có $\tfrac1{1-\gamma}$; các số $\tfrac{14}{17}$, $\tfrac2{17}$, $\tfrac1{17}$ đến từ đâu; vì sao $q_\pi=0$ ở Quá nhiệt (3-12).

**(g) Kiểm số (3-13)**
- Hàng 1 nay theo dõi được: quy tắc chuỗi có dấu, còn $\partial J/\partial p$ được cho sẵn.
- Hàng 2 thì chưa: "$\tfrac{28}{17}\cdot\tfrac{10}{17}\cdot\tfrac14$". Trang 3-12 cho $\nu(\mathrm M)=\tfrac{14}{17}$, nên sinh viên phải tự đoán $\tfrac{28}{17}=\nu/(1-\gamma)$. Thừa số $\tfrac14$ (ở Mát) và $\tfrac12$ (ở Nóng) không rút ra được từ trang chiếu.
- Dấu dương của $\partial J/\partial\theta_{\mathrm{ch}}$ nghĩa là gradient đẩy về phía chậm, về đỉnh của hình $J$: không rút ra được từ trang chiếu.

### 1.3 Từng công thức chính

| Công thức (trang) | Kể lại bằng lời | Còn thiếu |
|---|---|---|
| $\pi_\theta=e^h/\sum e^h$, $h=\theta^\top x$ (3-02) | Sở thích lớn thì xác suất lớn; mẫu số làm tổng bằng 1 | $e_a$; bước hai hành động thành logistic |
| $p_{\mathrm M}=\Lambda(\Delta)$, $p_{\mathrm N}=\Lambda(2\Delta)$ (3-02) | Xác suất chọn nhanh; Nóng nhạy gấp đôi vì $o=2$ | Đủ |
| Hệ $v(\mathrm M)$, $v(\mathrm N)$ (3-04) | Giá trị bằng tổng theo hành động của xác suất nhân (thưởng + chiết khấu × giá trị kế tiếp) | $\tfrac14=\gamma\cdot\tfrac12$ không ghi |
| Sai phân hữu hạn (3-05) | Hiệu hai giá trị $J$ chia cho bước đẩy | Sai số nhân lên bao nhiêu |
| $\psi=\nabla\log\pi$, $\nabla\pi=\pi\psi$ (3-06) | Tốc độ tăng của log xác suất | Thiếu "gradient của" trong câu ý nghĩa |
| $\psi=x(s,a)-\sum_b\pi x(s,b)$ (3-07) | (1) đặc trưng hành động đã làm; (2) đặc trưng trung bình | Bước log tách hai hạng |
| $\sum_a\pi\psi=\nabla1=0$ (3-08) | Đủ, có số ở Mát | — |
| $p_\theta(\zeta)$, $J=\sum G_0p_\theta$ (3-09) | Tích thừa số chính sách và động lực | Vì sao lấy log |
| $\nabla J=\mathbb E[\sum\gamma^tG_t\psi_t]$ (3-10) | Tên ba hạng | Vai trò của tích; ý nghĩa của số $(-\tfrac78;\tfrac78)$ |
| $G_0=G_{<t}+\gamma^tG_t$ (3-11) | Lợi tức trước và sau $A_t$; phần trước có kỳ vọng 0 | Đủ |
| $\nu^\pi_\gamma$, dạng $q_\pi\psi$ (3-12) | Tỉ lệ ghé đã chiết khấu; $q_\pi$ thay $G_t$ | $\tfrac1{1-\gamma}$; đường tính $\nu$ |

---

## 2. Đối chiếu với nhận xét trước

| Đề xuất trước | Trang | Trạng thái | Nhận xét |
|---|---|---|---|
| Thêm nhánh "MDP hữu hạn, $\gamma<1$" vào giả thiết | 3-10 | **Làm tốt** | Sửa lỗi nặng nhất của v1: xe đua nay nằm trong giả thiết. Tính Markov và đặc trưng bị chặn được ngầm hiểu qua $p$ và qua MDP hữu hạn |
| Định nghĩa $G_{<t}$ bằng chữ, nối Mệnh đề 09.16 | 3-11 | **Làm tốt** | Chưa thêm vế "$G_0$ không chứa $\theta$" (nhỏ) |
| Định nghĩa $\psi_t$ | 3-09 | Làm | — |
| Bảng $q_\pi$ và $\nu$ tại $\theta=0$ | 3-12 | Làm tốt | Thiếu đường tính $\nu$, thiếu lý do của $\tfrac1{1-\gamma}$, thiếu quy ước hấp thụ |
| Cột "Cần biết"; quy tắc chuỗi có dấu | 3-13 | Làm | Thiếu hàng "dạng quỹ đạo", nên phép so sánh không khép lại |
| Trường hợp riêng "lượt một bước" | 3-13 | Làm | Câu thiếu "của định lý gradient chính sách" |
| Phi ví dụ của $J$ ($y_i$) | 3-04 | Làm | — |
| Gọi tên thuộc tính bị vi phạm của ε-tham lam | 3-03 | Làm | — |
| $o(\mathrm M)$, $o(\mathrm N)$ | 3-02 | Làm | — |
| Mô tả "hành lang ngắn" | 3-15 | Làm | — |
| Câu "vì sao log" | 3-06 | Một phần | Thiếu "gradient của"; dòng đầu bỏ vế "qua động lực $p$" |
| Lý do trước bổ đề | 3-09 | Một phần | "θ vào J qua … trạng thái" chưa nói tác tử không biết $p$ |
| Bộ ba trạng thái, hành động, thưởng trên hình; giá trị ψ | 3-09 | Một phần | Chỉ có nhãn "không chứa theta" |
| Gọi tên hệ Bellman | 3-04 | Một phần | "Xe đua, hệ Bellman, $J=v(\mathrm M)$:" vẫn là cụm cụt |
| **Câu cầu nối "chỉ cần lượt do $\pi_\theta$ hiện tại sinh"** | 3-13 | **Chưa làm** | Chỗ hổng lớn nhất của mạch |
| **Vai trò số hạng ở chú giải; thay dòng đầu** | 3-10 | **Chưa làm** | "Gradient thành kỳ vọng trên lượt." vẫn cụt |
| Câu về dấu; hình phân rã theo trạng thái | 3-13 | Chưa làm | — |
| Câu chốt của §1.5; $\theta$ đổi vai; bỏ nhãn "Điều khiển:"/"Học:" | 3-01 | Chưa làm | "nhảy" vẫn là khẩu ngữ và lệch câu đã chốt ở storyboard chung |
| Tiêu đề khớp hình; nối sở thích với $Q_\theta$; ba điểm của Ví dụ 08.11 trên hình | 3-03 | Chưa làm | — |
| Câu đủ nghĩa và hình thanh sai số | 3-05 | Chưa làm | — |
| Hiển thị phân tách log; `log_softmax` | 3-07 | Chưa làm | — |
| "Softmax tuyến tính" → "softmax với sở thích tuyến tính"; AlphaGo | 3-02 | Chưa làm | — |
| "luôn chậm chỉ là giới hạn"; tiếp tuyến trên hình $J$ | 3-04 | Chưa làm | — |
| "$\mathcal A$ hữu hạn" trong giả thiết | 3-08 | Chưa làm | — |
| Nhãn "Thêm giả thiết:" | 3-12 | Chưa làm | — |
| "Suy ra Mệnh đề 09.15" khi 3-07 không ghi số mệnh đề | 3-15 | Chưa làm | — |
| Ý của tiêu đề trong lời giải câu hỏi | 3-14 | Chưa làm | Chỉ sửa giải thích phương án C |
| Đếm ký hiệu nội dòng | toàn mạch | Chưa làm | Không có giải trình |

Tóm lại, v2 sửa tốt các lỗi về đúng–sai: giả thiết, $G_{<t}$, nguồn số. V2 chưa sửa các chỗ giúp sinh viên kể lại cơ chế và ý đồ: vai trò của từng số hạng, câu cầu nối, $\theta$ đổi vai, chỗ lệch giữa tiêu đề và hình ở 3-03.

---

## 3. Kiểm trình tự NT-RL-14 (bài toán 2)

| Bước | Trang | Nhận xét |
|---|---|---|
| 1–3. Bài toán, ví dụ, ứng dụng | L09-1-08, 1-09, 1-10 | Ngoài mạch; thứ tự đúng |
| 4. Tính chất | 3-01 đến 3-13 | Đúng thứ tự ghi chú. Bổ đề quỹ đạo (3-09) vẫn đứng trước lý do cần nó (3-11) |
| Giới hạn có số của công cụ trước | 3-05 | Có, nhưng phần định lượng ("nhân 10 lần") chưa lên trang |
| 5–9. Ý tưởng, listing, chạy tay, cài đặt, đánh giá | Mạch 4 | **Lệch:** mạch 3 kết thúc ở phép kiểm số, không có bước chuyển sang bước 5. Đầu vào của thuật toán sau (lượt do $\pi_\theta$ hiện tại sinh) chưa được gắn với định lý trên mặt trang |
| 10. Cải tiến | — | Đúng ranh giới: đường cơ sở thuộc Bài 10 |
| Câu hỏi, bài tập | 3-14, 3-15 | Cả hai đều kiểm hàm điểm (3-07). Câu hỏi không kiểm ý chính cuối của mạch |

**Khung khái niệm:**

| Khái niệm | ĐN | Ví dụ | Phi ví dụ | Tính chất | Liên hệ thực tế |
|---|---|---|---|---|---|
| Chính sách tham số hóa | 3-01 (mâu thuẫn với Gaussian) | 3-02, 3-03 | 3-03 ✓ | 3-02 (Λ) | **Thiếu** |
| Hàm mục tiêu | 3-04 | 3-04 | 3-04 ✓ | hình $J$ | — |
| Hàm điểm | 3-06 | 3-07 | 3-08 ✓ | 3-08 | **Thiếu** (`log_softmax`) |
| Phân bố chiếm dụng | 3-12 | bảng 3-12 | — | Tổng bằng 1: chưa có | — |

---

## 4. Kiểm yêu cầu chung và luật

1. **Câu sai.** 3-13: "Ba cách cho cùng gradient". Hàng sai phân hữu hạn cho $1{,}4023$, lệch $0{,}030$.
2. **Câu cụt hoặc khẩu ngữ** (sửa ở mục 5):
   - 3-01: "Tham lam nhảy khi…"; "Điều khiển: … Học: chỉnh $\theta$."
   - 3-03: "Một chính sách khác thuộc lớp, một chính sách quen không thuộc."
   - 3-04: "Xe đua, hệ Bellman, $J=v(\mathrm M)$:"
   - 3-05: "Không có mô hình: $d+1$ trung bình…, sai số bị nhân…"
   - 3-07: "vì … bằng hạng (2)."
   - 3-10: "Gradient thành kỳ vọng trên lượt."; "Lượt 1:"
   - 3-12: "Thêm giả thiết: … Xe đua, $\theta=0$:"
   - 3-13: "Lượt một bước là trường hợp riêng:" (của gì?)
3. **Nhãn ngoài danh sách:**
   - "Điều khiển:", "Học:" (3-01).
   - "Thêm giả thiết:" (3-12). Nên đổi thành "Giả thiết:", và đặt nhãn "Hệ quả." trước kết quả.
   - "Phi ví dụ:" xem câu hỏi 2 cho tác giả.
4. **Trường hợp riêng (3-02).** "Softmax tuyến tính" không phải tên đã định nghĩa. Nên viết "Chính sách softmax với sở thích tuyến tính".
5. **Tên chưa giải thích hoặc số hiệu chưa có trên trang:**
   - $e_a$ (3-02);
   - "Mệnh đề 09.15" (3-15(b)), trong khi 3-07 không ghi số này;
   - $\tfrac{28}{17}$, $\tfrac14$, $\tfrac12$ (3-13).
6. **Giả thiết.** 3-08 thiếu "$\mathcal A$ hữu hạn". Trang chứng minh bằng $\sum_a$, còn 3-03 đã xếp Gaussian vào lớp. 3-01 cần cho thấy định nghĩa cũng áp cho mật độ.
7. **≤ 4 ký hiệu nội dòng** (đếm mỗi công thức nội dòng một lần, ngoài ô bảng). Vượt ở:
   - 3-01 (≈6), 3-03 (≈7), 3-05 (≈6), 3-06 (≈8), 3-08 (≈9);
   - 3-09 (≈7), 3-10 (≈6), 3-11 (≈5), 3-12 (≈6), 3-13 (≈9).

   V2 không đếm tiêu chí này và không giải trình. Cách sửa trong luật: chuyển vào hiển thị thứ hai ở các trang còn chỗ (3-01, 3-06, 3-08, 3-09, 3-12, 3-13; riêng 3-13 chưa có hiển thị nào), hoặc bỏ ký hiệu lặp.
8. **≤ 1 phần tử mới.** 3-09 có cả Định nghĩa 09.17 lẫn Bổ đề 09.18; 3-12 có cả $\nu$ lẫn Hệ quả 09.21. Đây là lệch nhẹ, có thể chấp nhận nếu coi định nghĩa phục vụ ngay kết quả. Nên ghi lý do ở mục "Lý do".
9. **Ranh giới:** đạt. Mạch chỉ nhắc lại Bài 08 ($y_i$, ε-tham lam) và không nhắc đường cơ sở.

---

## 5. Đề xuất theo trang (không thêm trang)

Mọi số âm tiết dưới đây là ước lượng; cần đo lại bằng `deck_lint.py`.

### Ưu tiên 1: để sinh viên kể được ý đồ và cơ chế

**L09-3-13: biến bảng kiểm thành câu trả lời của mạch.**
- Thay hàng "sai phân hữu hạn" bằng hàng **"dạng quỹ đạo (định lý)"** với các ô:
  - Cần biết: "lượt do $\pi_\theta$ hiện tại sinh, công thức $\pi_\theta$";
  - Phép tính: "trung bình của $\sum_t\gamma^tG_t\psi_t$ trên các lượt";
  - Kết quả: "$\tfrac{414}{289}$ theo kỳ vọng".

  Số $1{,}4023$ đã có ở 3-05. Như vậy cột "Cần biết" trả lời thẳng câu hỏi của mạch, và nối sang bước 5 của mạch sau.
- Đổi tiêu đề thành "So sánh ba dạng của $\nabla J(0)$ trên xe đua". Đổi dòng đầu thành "Hai dạng tính được khớp nhau; dạng quỹ đạo chỉ cần lượt." Như vậy câu sai ở mục 4.1 cũng được sửa.
- Viết lại ô hàng 2 theo đúng dạng của ghi chú, để mọi số lấy được từ bảng 3-07 và bảng 3-12: "Mát $2\cdot\tfrac{14}{17}\cdot\tfrac{10}{68}$ + Nóng $2\cdot\tfrac2{17}\cdot\tfrac{86}{17}$", đầu cột ghi "$\tfrac1{1-\gamma}\,\nu\sum_a\pi q_\pi\psi$". Ở đây $\tfrac{10}{68}=\tfrac12\cdot\tfrac{29}{17}\cdot\tfrac12-\tfrac12\cdot\tfrac{19}{17}\cdot\tfrac12$ và $\tfrac{86}{17}=\tfrac12\cdot\tfrac2{17}+\tfrac12\cdot10$ đều là số của ghi chú. Cách viết này bỏ được các thừa số $\tfrac14$, $\tfrac12$ không rõ nguồn.
- Chuyển dòng quy tắc chuỗi thành công thức hiển thị (bớt 3 ký hiệu nội dòng).
- Rút "Trực quan." còn: "Nóng góp gần gấp năm Mát vì hai giá trị hành động ở Nóng cách xa hơn." Sửa câu cuối thành "Lượt một bước là trường hợp riêng của định lý gradient chính sách: …".
- Ước lượng: 69 + 17 (hàng mới trừ hàng cũ) − 7 (rút "Trực quan.") ≈ 79/80.

**L09-3-10: vai trò của số hạng.**
- Chú giải: "(1) chiết khấu của bước $t$ · (2) lợi tức sau $A_t$ · (3) hướng tăng xác suất của $A_t$".
- Dòng đầu: "Mỗi số hạng đẩy xác suất của $A_t$ theo lợi tức sau $A_t$."
- Trang đang ở trần 40. Để giữ dưới trần: viết giả thiết theo đúng nhánh mà xe đua dùng, "$\mu_0$, $p$ không chứa $\theta$; $\pi_\theta$ softmax; MDP hữu hạn, $\gamma<1$"; chuyển (G1)–(G4) sang ghi chú diễn giả (xem câu hỏi 4). Đưa "lượt 1, $t=0$" vào trong công thức hiển thị, bỏ chữ "Lượt 1:". Ước lượng ≈ 42; đo lại.

**L09-3-06: câu then chốt.**
- Thay dòng 3 bằng: "Ý nghĩa: vì $\nabla\pi=\pi\psi$, gradient của một trung bình theo $\pi_\theta$ lại là một trung bình theo $\pi_\theta$, nên ước lượng được bằng mẫu."
- Bỏ dòng 4 ("Bước nhỏ theo $\psi\ne0$…"), vì "Trực quan." ở 3-07 đã nói ý này.
- Ước lượng ≈ 39, và giảm 2 ký hiệu nội dòng.

**L09-3-01 và L09-3-03: $\theta$ đổi vai, softmax khác tham lam ở đâu.**
- 3-01, dòng đầu: dùng câu đã chốt "Tham lam theo $Q$ đổi hành động đột ngột khi $\Delta$ đổi dấu."
- 3-01, định nghĩa: "khả vi theo tham số chính sách $\theta\in\mathbb R^d$". Dòng cuối: "Tác tử lấy mẫu $A_t\sim\pi_\theta(\cdot\mid S_t)$ để hành động." Ước lượng ≈ 41; đo lại.
- 3-03, tiêu đề: "So sánh: chính sách softmax, Gaussian và ε-tham lam", để khớp với hình.
- 3-03, phi ví dụ: "chính sách ε-tham lam theo $Q_\theta(s,a)=o(s)\theta_a$, cùng dạng với sở thích $h$."
- 3-03, Gaussian: thêm "mật độ dương, tích phân bằng 1". Như vậy định nghĩa ở 3-01 không còn mâu thuẫn với Gaussian.
- 3-03, dòng đầu: thay câu cụt bằng liên hệ thực tế "Mạng chính sách của AlphaGo cũng là một $\pi_\theta$: $s$ là thế cờ, $a$ là nước đi." Ước lượng ≈ 76/80.
- **Hình `softmax-vs-greedy-slide.svg`:**
  - mở trục $\Delta$ tới $-2{,}5$;
  - đánh dấu ba điểm $\theta$ của Ví dụ 08.11, tại $\Delta=0$, $\tfrac3{32}$, $-\tfrac{153}{64}$;
  - trên đường softmax, ba điểm ứng với $0{,}5$, $0{,}547$, $0{,}008$; trên bậc ε-tham lam là "đồng hạng", $0{,}9$, $0{,}1$;
  - nhãn: "ba bước của lượt 1".

  Như vậy "đổi đột ngột" hiện ra bằng chính ví dụ chung. Số của softmax lấy từ ghi chú §1.2; số của ε-tham lam là số mới, cần ghi vào mục 8.

### Ưu tiên 2

**L09-3-12.**
- Thêm hiển thị thứ hai cho đường tính $\nu$, dạng $w$ của ghi chú: "$w_{\mathrm M}=1+\tfrac12(\tfrac34w_{\mathrm M}+\tfrac14w_{\mathrm N})$, $w_{\mathrm N}=\tfrac12(\tfrac14w_{\mathrm M}+\tfrac14w_{\mathrm N})$, $\nu=(1-\gamma)w$". Trên trang 3-13 khi đó $\tfrac{28}{17}$ là $w_{\mathrm M}$.
- Gắn `\underbrace{\tfrac1{1-\gamma}}_{\sum_t\gamma^t}` vào hệ quả. Nhãn dưới là công thức nên không tốn âm tiết, mà vẫn cho thấy vì sao có thừa số này.
- Thay dòng giả thiết bằng "Giả thiết: thêm $\mathcal S$, $\mathcal A$ hữu hạn; sau khi kết thúc, $q_\pi=0$." Ghi hàng bảng là "Quá nhiệt (hấp thụ)". Ước lượng ≈ 37.

**L09-3-09.**
- Dòng đầu: "Tác tử không biết $p$, nên cần tách phần chứa $\theta$ khỏi phần động lực."
- **Hình `trajectory-factors-slide.svg`:**
  - trên mỗi bước ghi (Mát, nhanh, 2), (Nóng, chậm, 1), (Mát, nhanh, 2), (Nóng, nhanh, −10);
  - hàng hàm điểm ghi đủ $(-\tfrac12;\tfrac12)$, $(1;-1)$, $(-\tfrac12;\tfrac12)$, $(-1;1)$;
  - hàng động lực tô mờ, có mũi tên "log, gradient: 0".

  Mỗi nhãn đều ≤ 5 âm tiết.

**L09-3-05.**
- Đưa "$d+1=3$, $\tfrac1\epsilon=10$" vào công thức hiển thị thứ hai.
- Câu chữ: "Không có mô hình, mỗi giá trị $J$ là trung bình lợi tức của nhiều lượt, và sai số của hiệu bị nhân $\tfrac1\epsilon$."
- **Hình mới:**
  - đường $J$ phóng to quanh $\Delta=0$;
  - ba điểm ước lượng có thanh sai số (nhãn "trung bình $n$ lượt");
  - dải cát tuyến tô nhạt, rộng hơn hẳn tiếp tuyến đúng (nét đậm, "hệ số góc −1,43").

  Ước lượng ≈ 41; đo lại.

**L09-3-07.**
- Thay dòng "vì…" bằng hiển thị $\log\pi_\theta(a\mid s)=\theta^\top x(s,a)-\log\sum_be^{\theta^\top x(s,b)}$.
- Dòng đầu: "Thư viện tính $\psi$ bằng `log_softmax`; softmax còn có dạng đóng." Dòng này là liên hệ thực tế của hàm điểm. Ước lượng ≈ 38.

**L09-3-02.**
- "Chính sách softmax với sở thích tuyến tính là trường hợp riêng của chính sách tham số hóa."
- Thay $x(s,a)=o(s)e_a$ bằng "$x(s,\mathrm{ch})=o(s)(1;0)$, $x(s,\mathrm{nh})=o(s)(0;1)$", đặt trong hiển thị thứ hai.

**L09-3-04.** Trên hình $J$:
- nhãn "luôn chậm: chỉ là giới hạn";
- tiếp tuyến tại $\Delta=0$ (hiện dần), nhãn "hệ số góc −1,43", dùng lại ở 3-05 và 3-13. Tiếp tuyến này cho thấy dấu của gradient mà không tốn chữ.

### Ưu tiên 3

- **L09-3-14:** thêm vào lời giải "$\psi_\theta(\mathrm M,\mathrm{ch})=(\tfrac14;-\tfrac14)$: hành động ít được chọn có hàm điểm dài gấp ba." Đây là ý của tiêu đề. Ước lượng ≈ 40.
- **L09-3-15(b):** "Suy ra công thức hàm điểm của softmax với sở thích tuyến tính."
- **L09-3-08:** thêm "$\mathcal A$ hữu hạn" vào giả thiết. Ước lượng ≈ 50/50.
- **Storyboard:** thêm cột đếm ký hiệu nội dòng cho mỗi trang.

---

## 6. Điểm trừ theo tiêu chí

- **Ý đồ của mạch.** Câu trả lời cho câu hỏi của mạch (chỉ cần lượt của $\pi_\theta$ hiện tại, không cần $p$) không có trên trang (3-13, 3-10). $\theta$ đổi vai không được báo (3-01, 3-03).
- **Hiểu trực quan thuật toán.** Vai trò của $\gamma^tG_t\psi_t$ chỉ có tên (3-10). Câu "vì sao log" thiếu chữ then chốt "gradient của" (3-06). Bước log tách hai hạng chỉ có chữ "vì" (3-07).
- **Mạch dẫn dắt.**
  - Không có bước chuyển sang bước 5 của NT-RL-14 (3-13).
  - Tiêu đề và hình của 3-03 lệch nhau; Gaussian không được dùng tiếp.
  - Bổ đề đứng trước lý do cần nó (3-09).
  - Câu đầu 3-01 lệch câu đã chốt.
  - Câu hỏi 3-14 không kiểm ý cuối, và trùng mục tiêu với 3-15.
  - Thiếu liên hệ thực tế cho chính sách tham số hóa và cho hàm điểm.
- **Trực quan hóa.**
  - 3-05 (quá trình) và 3-13 (phân rã) chỉ có chữ và bảng.
  - Hình 3-09 thiếu trạng thái, hành động và giá trị hàm điểm.
  - Hình 3-03 không khớp tiêu đề, và chưa đặt ví dụ chung lên trục.
- **Liên kết ví dụ–toán.** $\tfrac{28}{17}$, $\tfrac14$, $\tfrac12$ (3-13) và các số của $\nu$ (3-12) chưa có đường tính. Số $(-\tfrac78;\tfrac78)$ (3-10) chưa có nghĩa trên trang.
- **Cân bằng trực giác–chứng minh.** $\tfrac1{1-\gamma}$ của Hệ quả 09.21 chưa có lý do (3-12). Định lý thiếu trực giác về cơ chế ("lợi tức sau cao thì tăng xác suất") (3-10, 3-13).
- **Từ lý thuyết đến thuật toán.** Bước sinh lượt của REINFORCE chưa gắn với tính chất trên trang: kỳ vọng lấy trên lượt của $\pi_\theta$ hiện tại (3-10, 3-13).
- **Kiểm luật** (không tính riêng thành điểm, nhưng làm trang khó đọc):
  - vượt 4 ký hiệu nội dòng ở 10 trang;
  - nhãn ngoài danh sách ở 3-01, 3-12;
  - câu cụt ở 3-01, 3-03, 3-04, 3-05, 3-07, 3-10, 3-12, 3-13.

  Tất cả sửa được trong luật.

---

## 7. Câu hỏi cho tác giả

1. Ở bài toán 2, phần tính chất (mạch 3) và REINFORCE (mạch 4) là hai mạch riêng, trong khi NT-RL-14 ghép "tính chất + thuật toán chính" vào một mạch. Câu hỏi này vẫn chưa được trả lời từ vòng trước. Báo cáo không trừ điểm cho việc tách mạch, chỉ trừ cho việc thiếu bước chuyển ở 3-13.
2. Nhãn "Phi ví dụ:" có trên mặt trang, theo chốt C2 của storyboard chung, nhưng không có trong danh sách nhãn của luật cố định. Xin xác nhận chốt C2 có hiệu lực như luật. Báo cáo không trừ điểm cho nhãn này.
3. Ký hiệu $\varepsilon$ (ε-tham lam) và $\epsilon$ (bước sai phân), cũng như $\mu_0$ và $\mu_\theta(s)$, lấy đúng theo ghi chú. Hai cặp này gần như trùng hình. Tác giả có cho phép đổi một ký hiệu trong mỗi cặp ở cả ghi chú và deck không?
4. Trên mặt trang 3-10, có được chỉ phát biểu nhánh "MDP hữu hạn, $\gamma<1$" của định lý (Sutton và cộng sự 2000, nhánh mà xe đua dùng) và đưa (G1)–(G4) sang ghi chú diễn giả không? Việc này lấy chỗ cho chú giải vai trò của số hạng mà vẫn đúng với ghi chú.

---

## 8. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy vì sao cần $\nabla J$ (hình 3-04, 3-05), nhưng lý do định lý giải được bài toán 2 (chỉ cần lượt của $\pi_\theta$ hiện tại) vẫn phải lấy từ ngoài trang (3-10, 3-13). |
| Hiểu trực quan thuật toán | 8 | Mốc 8: đã nói được vì sao lấy log và vì sao bỏ phần thưởng quá khứ, nhưng số hạng then chốt $\gamma^tG_t\psi_t$ làm gì với xác suất của $A_t$ chỉ có công thức (3-10). |
| Mạch dẫn dắt | 7,5 | Mốc 7 (lên 7,5): các trang đẩy câu hỏi tiến lên, nhưng mạch không có bước chuyển sang thuật toán (3-13), 3-03 lệch tiêu đề và hình, và 3-09 đứng trước lý do cần nó. |
| Trực quan hóa | 8 | Mốc 8: hình mang ý chính (3-03, 3-04, 3-09, 3-11), còn 3-05 và 3-13 là quá trình và phân rã viết bằng chữ, và hình 3-09 thiếu nhãn trạng thái, hành động. |
| Liên kết ví dụ–toán | 8 | Mốc 8: bảng $q_\pi$, $\nu$ và quy tắc chuỗi nối được số với công thức, còn $\tfrac{28}{17}$, $\tfrac14$, $\tfrac12$ (3-13) và ý nghĩa của $(-\tfrac78;\tfrac78)$ (3-10) chưa có trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: giả thiết nay phủ xe đua và chứng minh 3-11 đã khép, còn Hệ quả 09.21 thiếu lý do của $\tfrac1{1-\gamma}$ và định lý thiếu trực giác về cơ chế. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: hàm điểm, lợi tức và tăng gradient đã sẵn cho thuật toán sau, nhưng bước sinh lượt chưa gắn với tính chất "lượt do $\pi_\theta$ hiện tại sinh" trên trang. |
