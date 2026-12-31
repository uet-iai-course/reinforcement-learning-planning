# Nhận xét của Claude CLI (thay Codex): storyboard mạch 1 "Mở đầu", Bài 09 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-09/storyboard.md` tại `16a5b32` cộng thay đổi chưa commit; 15 trang (L09-1-01, L09-1-02, L09-1-11, L09-3-09, L09-1-05, L09-1-03, L09-1-04, L09-1-06, L09-1-07, L09-2-14, L09-1-08, L09-1-09, L09-1-10, L09-1-12, L09-1-13).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach1-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 7,5; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,5; Trực quan hóa 7,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 7,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,12).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 1 "Mở đầu", Bài 09: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L09-1-11). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Rà storyboard Bài 09, mạch 1 "Mở đầu" (bản v2, sau nhận xét lần trước)

Tôi đã đọc `storyboard-mach.md` (v2), `nhan-xet-truoc.md`, `storyboard-chung.md` và §1–§3.1 của `ghi-chu.md`. Mọi số trên mặt trang đều được tính lại và đúng: $\tfrac{79}{32}$, $\tfrac{13}4$, $\Delta=\tfrac3{32}$ và $-\tfrac{153}{64}$, $J=-\tfrac23$ của "luôn nhanh", hệ Bellman $9v(\mathrm M)=20+v(\mathrm N)$ và $31v(\mathrm N)=9v(\mathrm M)-4$, nghiệm $v(\mathrm N)=\tfrac8{15}$ và $J=\tfrac{308}{135}$.

---

## Kể lại như sinh viên

Phần này chỉ dựa vào mục "Mặt trang" và hình dự kiến của L09-1-01 đến L09-1-13.

### 1. Ý đồ của mạch

Ở Bài 08, DQN dùng phép cực đại trên các giá trị mạng báo ở hai chỗ.

- **Khi tính mục tiêu:** phép cực đại nhặt ô $\tfrac{15}{16}$ mà mạng mục tiêu báo cho "nhanh ở Nóng", trong khi giá trị đúng là $-10$. Trên CartPole, giá trị mạng báo là 108,5, vượt cận 100 của mọi lợi tức. Trên Atari, giá trị DQN báo tăng vọt đúng lúc điểm giảm.
- **Khi chọn hành động:** đặc trưng mức nóng chỉ cho hai chính sách tham lam, $J=2$ và $J=-\tfrac23$, cả hai dưới $\tfrac72$ của chính sách tối ưu. Hành động tham lam nhảy theo dấu của $\Delta$. Một chính sách ngẫu nhiên đạt $\approx2{,}28$.

Từ hai hiện tượng này, bài đặt hai bài toán: (1) một mục tiêu không chệch lên; (2) học trực tiếp một chính sách khả vi từ các lượt của chính nó. Mạch đi từ hai hiện tượng có số, qua hai ứng dụng và một câu hỏi, tới bảng hai bài toán và câu hỏi trung tâm. Ý đồ đã rõ hơn bản v1, nhờ câu Asterix ở L09-1-07 (chệch lên có hại) và hệ Bellman ở L09-1-11.

Những chỗ sinh viên chưa tự kể được:

- **"Chệch lên" mà mục tiêu lại thấp hơn mục tiêu đúng.** Bản v2 đưa thẳng $\tfrac{79}{32}<\tfrac{13}4$ lên mặt trang nhưng không giải thích, nên sinh viên thấy ví dụ mở bài nói ngược với tên bài toán. Không rút ra được từ trang chiếu (L09-1-05).
- **Vì sao hai mạng khác nhau và mạng mục tiêu là gì.** Trang chỉ có câu "Mạng mục tiêu chưa học từ $\tau_3$". Hai ý không có trên trang: mạng mục tiêu là bản chép của $\theta$ ở lần đồng bộ trước, và các giá trị $\theta$ lấy từ cuối lượt 1 của Bài 08. Không rút ra được từ trang chiếu (L09-1-05). Ý "bản chép trễ" lại chính là giới hạn mà mạch 2 cần.
- **Vì sao bài toán 2 đòi chính sách "khả vi".** Không rút ra được từ trang chiếu (L09-1-09, L09-1-12).
- **$\pi_*$ là gì và vì sao nó không là chính sách tham lam.** Không rút ra được từ trang chiếu (L09-1-08).
- **Chữ "tất định"**, giới hạn mà đề bài nêu, không có trên trang nào (L09-1-08, L09-1-11).

### 2. Phương pháp và thuật toán xuất hiện

| Phương pháp | Ý tưởng (một câu) | Các bước bằng lời | Vì sao giải được vấn đề | Khác phương pháp trước |
|---|---|---|---|---|
| DQN (nhắc lại) | Kéo $Q_\theta$ về một mục tiêu tính bằng mạng mục tiêu | Trang chỉ có công thức $y$ và mô hình $Q_\theta(o,a)=o\,\theta_a$. Đủ cho một trang nhắc lại, nhưng ý "mạng mục tiêu là bản chép trễ, đồng bộ định kỳ" không rút ra được từ trang chiếu (L09-1-02, L09-1-05) | — | — |
| Chính sách tham lam theo $Q$ | Chọn hành động có $Q$ lớn hơn | Hiệu giữa nhanh và chậm bằng mức nóng nhân $\Delta$. Mức nóng dương, nên dấu của $\Delta$ quyết định hành động, và hành động giống nhau ở hai trạng thái. Kể lại được | Không giải được: chỉ có hai chính sách, hành động nhảy khi $\Delta$ đổi dấu (kể lại được từ L09-1-08, L09-1-09) | — |
| DQN kép | "Tách chọn khỏi đánh giá" (bìa, sơ đồ neo); "chỉ đổi dòng tính mục tiêu" (L09-1-07) | Mạng nào chọn, mạng nào đánh giá: không rút ra được từ trang chiếu (L09-1-07). Bảng L09-1-05 có hàng "trực tuyến" ($\tfrac34$ cho chậm, $-\tfrac{129}{32}$ cho nhanh) nhưng không câu nào chỉ vào hàng đó | Không rút ra được từ trang chiếu (L09-1-07). Trang cũng không nói thí nghiệm trên 49 trò có cho kết quả tốt hơn không | Chỉ đổi dòng mục tiêu |
| Q-learning kép | — | Chỉ có tên ở dòng 2 của trang mục tiêu. Chấp nhận được ở mạch mở đầu | — | — |
| Gradient chính sách (AlphaGo) | "Chỉnh $\theta$ để lợi tức kỳ vọng tăng" (mới ở v2, tốt) | Mạng học qua tự chơi và thắng hơn 80 % số ván trước "mạng đã khởi tạo nó". Mạng đó là gì: không rút ra được từ trang chiếu (L09-1-10). Ở đây $\theta$ là tham số chính sách hay tham số mạng Q như ở mọi trang trước: không rút ra được (L09-1-10) | Nối "phân phối nước đi đổi liên tục" và "ván do chính mạng sinh" với bài toán 2: không rút ra được từ trang chiếu (L09-1-10) | Không cần giá trị của từng nước để chọn: không rút ra được |
| REINFORCE | "Lấy mẫu lượt" (sơ đồ neo) | Chấp nhận được ở mạch mở đầu | — | — |
| Chính sách ngẫu nhiên $(\tfrac14;\tfrac1{10})$ | Trộn hai hành động, tỉ lệ theo trạng thái | Hệ Bellman kể lại được từng số hạng (mới ở v2, tốt). Vì sao nó dùng "cùng đặc trưng" như chính sách tham lam: không rút ra được từ trang chiếu (L09-1-11) | Vượt cả hai chính sách tham lam: kể lại được từ hình trục $J$ | — |

### 3. Công thức chính

- **$y=R+\gamma(1-Z)\max_{a'}Q_{\theta^-}(O',a')$ (L09-1-05).**
  - $R$ là phần thưởng. $\gamma$ chiết khấu phần bootstrap. $(1-Z)$ tắt phần bootstrap khi lượt kết thúc, và dòng thay số $(1-0)$ cho thấy rõ điều đó (mới ở v2).
  - Phép cực đại lấy giá trị lớn nhất mà mạng mục tiêu báo ở quan sát kế.
  - Vai của $y$ ($Q_\theta(O,A)$ được kéo về $y$) và nghĩa của $\theta^-$ (bản chép của $\theta$) không có trên trang.
  - Câu "Cực đại chọn ô có sai số dương lớn nhất" kiểm được, nhưng sinh viên phải tự trừ $\tfrac{15}{16}-(-10)=\tfrac{175}{16}$ và $\tfrac34-\tfrac52=-\tfrac74$.
- **$\tfrac{79}{32}<\tfrac{13}4=2+\tfrac12\max_aq_*(\mathrm N,a)$ (L09-1-05).** Từng số hạng đọc được. Dấu "<" nói gì về độ chệch thì không rút ra được từ trang chiếu.
- **$G_0<\sum_k0{,}99^k=100<108{,}5$ (L09-1-06).** Kể lại được đủ. Câu kết "không là giá trị đúng của chính sách nào" có trên trang.
- **$Q_\theta(s,\mathrm{nh})-Q_\theta(s,\mathrm{ch})=o(s)\Delta$ (L09-1-08).** Kể lại được. Chỗ nhỏ: L09-1-02 viết $Q_\theta(o,a)$, ở đây viết $Q_\theta(s,\cdot)$, mà không câu nào nói quan sát trùng trạng thái.
- **$J=2+\tfrac12(\tfrac12J+\tfrac12(-10))$ (L09-1-08).** Kể lại được (mới ở v2): $2$ là phần thưởng của nhanh ở Mát; một nửa xác suất ở lại Mát với giá trị $J$, một nửa sang Nóng với giá trị $-10$. Hàng $\pi_*$, $\tfrac72$ không có đường tính, cũng không nói $\pi_*$ chọn gì.
- **Bảng $\mathbf q_\theta(2)$ (L09-1-09).** Đọc được nhờ trùng số với L09-1-05. Thứ tự (chậm; nhanh) và nghĩa của "Bước $t$" (bước tối ưu của lượt 1 ở Bài 08) phải đoán.
- **Hệ Bellman (L09-1-11).** Kể lại được từng số hạng nhờ hình xe đua ở L09-1-02.
- **$J(\theta)=\mathbb E_{\pi_\theta}[G_0]$ và $\pi_\theta$ (L09-1-12).** Công thức không có trên mặt trang, và $\pi_\theta$ không được giải thích. Không rút ra được từ trang chiếu.

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Bản v2 | Đánh giá |
|---|---|---|
| L09-1-09: sửa câu sai "đổi $\theta$ một chút" | Câu nối mới "Ba bước DQN cho ba giá trị $\theta$"; thêm cột $\Delta$; câu cuối "theo dấu của $\Delta$" | **Tốt.** Hết câu sai, cột $\Delta$ cho thấy hành động đổi theo dấu. Câu nối còn nhạt: không nói ba bước nào, và không chỉ ra ý "$\Delta$ chỉ đổi $\tfrac3{32}$ mà hành động đổi hẳn" |
| L09-1-09: hình bậc thang theo $\Delta$ | Không làm | **Chưa làm.** Ý "đổi đột ngột" và lý do "khả vi" vẫn chỉ có ở bảng và chữ |
| L09-1-09: giải thích $\mathbf q_\theta(2)$ | "vector giá trị $\mathbf q_\theta(2)$" | **Một phần:** chưa ghi "(chậm; nhanh) ở Nóng" |
| L09-1-05: hình hai mạng ở Nóng | Giữ bảng, ô $\tfrac{15}{16}$ viền đậm | **Chưa làm** |
| L09-1-05: câu nối nêu lý do hai mạng khác nhau | "Mạng mục tiêu chưa học từ $\tau_3$." | **Một phần, có lệch nghĩa:** mạng mục tiêu không học mà được chép. Câu nên nói "bản chép của $\theta$ trước khi học $\tau_3$" |
| L09-1-05: chú giải $y$, $q_*$ | Chú giải vẫn chỉ có $Z$, $O'$; $q_*$ có tên "đúng" ở nhãn hàng | **Một phần.** Mục 1.8 của phần chung ghi chú giải này có cả mạng trực tuyến và mạng mục tiêu ("bản chép của $\theta$ ở lần đồng bộ trước"), nhưng mặt trang không có. Storyboard tự mâu thuẫn |
| L09-1-05: dòng thay số có $(1-0)$ | Có | **Tốt** |
| L09-1-05: lấp chỗ hở $\tfrac{79}{32}<\tfrac{13}4$ (lần trước đề xuất qua câu nối L09-1-06) | Đưa $\tfrac{13}4$ lên trang nhưng không giải thích | **Làm ngược ý:** chỗ hở trước kia ẩn, nay hiện ra trên trang mà không có lời giải thích (xem góp ý 1) |
| Đưa L09-1-12 lên sau L09-1-04 | Giữ chỗ cũ, lý do ở mục 1.9 của phần chung | **Chưa làm.** Lệch NT-RL-14 bước 1 vẫn còn; xem góp ý 5 để có cách sửa khác, nhẹ hơn |
| L09-1-12: $J(\theta)$, chú giải $\pi_\theta$, "hiện tại", "xác suất đổi liên tục" | Không làm | **Chưa làm** |
| L09-1-08: chữ "tất định" | Không có | **Chưa làm** |
| L09-1-08: đường tính của "luôn nhanh" | Có, trong ô bảng | **Tốt** |
| L09-1-08: $\pi_*$ chọn gì, vì sao ngoài lớp | Không làm | **Chưa làm** |
| L09-1-11: tỉ lệ 1 : 3 và 1 : 9 (cùng đặc trưng) | Không làm | **Chưa làm** |
| L09-1-11: hệ Bellman gốc | Có, cả hai phương trình | **Tốt,** hơn cả đề xuất. Nhưng trang thành ba công thức hiển thị (xem phần kiểm luật) |
| L09-1-11: "Lời giải:" | "C. Giá trị không nằm giữa hai chính sách tham lam." | **Được,** đúng quy ước bác phương án nhiễu hấp dẫn nhất (mục 1.9). Lưu ý: câu lần trước đề xuất, "tốt hơn mọi chính sách tất định", **sai**: $\pi_*$ là chính sách tất định theo mức nóng và đạt $\tfrac72$. Không dùng câu đó là đúng. Chữ "Giá trị" còn mơ hồ |
| L09-1-11: bỏ ngoặc khoảng trên trục $J$ | Alt không còn ngoặc | **Tốt** |
| L09-1-11: "So $J$ với 2" | Giữ nguyên | **Chưa làm** (câu cụt) |
| L09-1-07: bỏ câu cụt, thêm cái hại (Asterix) | Có, thêm cả Wizard of Wor | **Tốt** |
| L09-1-07, L09-1-10: nguồn trên mặt trang | Vẫn chỉ ở ghi chú diễn giả | **Chưa làm** |
| L09-1-10: câu nối nói gradient chính sách làm gì | "Gradient chính sách chỉnh $\theta$ để lợi tức kỳ vọng tăng." | **Tốt,** nhưng $\theta$ ở đây đổi vai mà không báo |
| L09-1-10: hình hai giai đoạn của AlphaGo; nối với bài toán 2 | Không làm; "mạng đã khởi tạo nó" | **Chưa làm / một phần** |
| L09-1-06: giải thích CartPole, câu kết theo ghi chú | Có | **Tốt.** Bản v2 bỏ hẳn ý "phép cực đại là một nguồn của phần vượt", nên trang ngầm gán cả 8,5 cho phép cực đại, rộng hơn điều ghi chú nói (dòng sau hình 09.2) |
| L09-1-02: "Lượt 1, lượt 2:"; câu "Nhắc lại:" đủ nghĩa | "Hai lượt của chính sách đều:"; câu "Nhắc lại:" giữ nguyên | **Một phần:** "chính sách đều" chưa được giải thích; dòng "Nhắc lại:" vẫn là chuỗi cụm |
| L09-1-04: số mạch trên sơ đồ | Thêm danh sách năm mạch có liên kết | **Tốt,** hơn đề xuất |
| L09-1-04: khối Q-learning kép trên sơ đồ neo | Không làm, có lý do ở mục 1.11 | **Chấp nhận** cho mạch 1. Ở Tổng kết (L09-5-03), TB32 đòi chuỗi bài toán → thuật toán chính → cải tiến, nên sẽ thiếu |
| L09-1-13: bỏ câu thừa, nhãn "Câu hỏi:" | Có | **Tốt** |
| Mục 1.5: đánh số bước khác NT-RL-14 | Hàng "9 giới hạn …" vẫn đứng trước bước 5 | **Chưa làm** |

Tóm lại, bản v2 làm tốt các sửa nhỏ về câu chữ và đường tính: các câu sai và cụt đã hết, $(1-Z)$ có nghĩa, "luôn nhanh" và hệ Bellman có đường tính, nhãn và câu thừa ở L09-1-13 đã sửa. Ba nhóm việc lớn chưa làm:

- **hình:** L09-1-05, L09-1-09, L09-1-10;
- **trình tự:** bài toán phát biểu sau ví dụ và ứng dụng;
- **các ý nối mạch:** bản chép trễ, tất định, $\pi_*$, khả vi, nguồn.

---

## Kiểm trình tự NT-RL-14 (mười bước)

| Bước | Bài toán 1, DQN kép, Q-learning kép | Bài toán 2, REINFORCE | Nhận xét |
|---|---|---|---|
| 1. Bài toán | L09-1-05 (hiện tượng); phát biểu đầu vào–đầu ra chỉ ở L09-1-12 | L09-1-08 (hiện tượng); phát biểu ở L09-1-12 | **Lệch, như v1:** phát biểu bài toán đứng sau ví dụ, ứng dụng và câu hỏi của cả hai bài toán. L09-1-05 bản chất là Ví dụ 09.1 |
| 2. Ví dụ | L09-1-06 | L09-1-09 | Được |
| 3. Ứng dụng có nguồn | L09-1-07 | L09-1-10 | Thứ tự đúng, nhưng **nguồn không có trên mặt trang**. L09-1-07 không nêu kết quả, dù trường "Bước tiến:" ghi "có tác dụng trên Atari" |
| 4. Tính chất | L09-2-01–2-06 | L09-3-01–3-13 | Được (theo mục 1.5) |
| 5. Ý tưởng và một cập nhật tính tay | L09-2-07–2-09 | L09-4-01, 4-02 | Được |
| 6. Listing, chạy tay ngay sau | L09-2-10 → 2-11 | L09-4-03 → 4-04 | Được. **L09-2-12 không có vai trong mục 1.5 và 1.10**; cần ghi rõ |
| 7. Cài đặt | L09-2-13 | L09-4-05 | Được |
| 8. Đánh giá | L09-2-14 (chi phí, Atari, bản chép trễ); phạm vi và CartPole ở L09-2-18 | L09-4-06–4-09 | **Tiến bộ một phần:** ý "bản chép trễ" đã về trước cải tiến. Phần phạm vi và CartPole vẫn đứng sau vòng Q-learning kép |
| 9. Cải tiến | Q-learning kép (L09-2-15–2-17), mở từ giới hạn của Q-learning một bảng | Không có, đúng ranh giới Bài 10; L09-5-06 gọi tên "đường cơ sở" | Nên mở L09-2-15 bằng giới hạn của DQN kép ("bản thứ hai là bản sao trễ") để cải tiến sinh ra từ thuật toán chính. Kiểm lại ở bản rà mạch 2 |
| 10. Câu hỏi, bài tập | L09-2-19, 2-20 | L09-3-14/15, L09-4-10/11; bài tổng hợp có lời giải L09-4-12/13 ở cuối mạch nội dung cuối | Được |

Mục 1.5 của phần chung vẫn có hàng "9 giới hạn có số của công cụ trước" đặt trước bước 5. Trong NT-RL-14, bước 9 là cải tiến. Nên đổi nhãn thành "5a. giới hạn của công cụ trước" để bảng khớp mười bước.

---

## Kiểm luật mật độ, yêu cầu chung và ranh giới

- **L09-1-11 có ba công thức hiển thị** (dòng phương án A/B/C, hệ Bellman, dòng rút gọn); trần là 2. Sửa: gộp dòng rút gọn vào khối `aligned` của hệ Bellman, thành hàng thứ ba bắt đầu bằng $\Rightarrow$. Cả hai cùng hiện ở "hiện dần 1", nên không mất gì.
- **L09-1-02 có năm ký hiệu nội dòng** ($\gamma=\tfrac12$, $o(\mathrm M)=1$, $o(\mathrm N)=2$, $Q_\theta(o,a)=o\,\theta_a$, $\theta=(\dots)$); trần là 4. Sửa: đưa "$Q_\theta(o,a)=o\,\theta_a,\ \theta=(\theta_{\mathrm{ch}};\theta_{\mathrm{nh}})$" thành công thức hiển thị thứ hai. Trang mới có một công thức hiển thị.
- **L09-1-08 có hai phần tử mới,** $\Delta$ và $J$ (mục 1.8 ghi cả hai được giải thích lần đầu ở trang này); trần là 1. Sửa:
  - ở L09-1-08, viết hàng "luôn nhanh" bằng $v(\mathrm M)$, ký hiệu đã biết từ Bài 02–03;
  - đặt $J$ ở L09-1-11, nơi hệ Bellman kết thúc bằng "$J=v(\mathrm M)$": thêm "$J$: lợi tức kỳ vọng từ Mát" vào hộp.

  Đầu cột hiện ghi "lợi tức kỳ vọng $J$", thiếu "từ Mát" mà mục 1.8 đã hứa.
- **Tên chưa giải thích ở lần dùng đầu:**
  - "chính sách đều" (L09-1-02);
  - "Asterix", "Wizard of Wor" đứng trước câu giới thiệu Atari (L09-1-07);
  - $\theta$ đổi vai (L09-1-10);
  - $\pi_\theta$ (L09-1-12);
  - "mạng đã khởi tạo nó" (L09-1-10).
- **Thuật ngữ không thống nhất:** tên mạch 2 ở L09-1-04 là "Chệch dương …", mọi trang khác viết "chệch lên". Tên này lấy từ tiêu đề §2 của ghi chú. Nếu giữ, cần một chỗ nói hai chữ cùng nghĩa (ở ghi chú trước, rồi lên trang).
- **Nguồn của ứng dụng AlphaGo:** đề bài nêu "Silver và cộng sự 2016", nhưng ghi chú dẫn Sutton và Barto (2018, tr. 444–446), và danh mục tài liệu của ghi chú không có bài Silver 2016. Theo NT3, mặt trang ghi nguồn của ghi chú. Muốn ghi Silver và cộng sự 2016 thì thêm bài này vào ghi chú trước.
- **Mục tiêu học tập (L09-1-03):** mục 1.3 tự đặt "trang ≤ 60 âm tiết", số đo là 64. Vẫn dưới trần 80 của luật, nhưng nên sửa con số trong mục 1.3 cho khớp.
- **Ranh giới:** mạch 1 không định nghĩa lại khái niệm nào của Bài 08 và không nêu đường cơ sở, TRPO, PPO. Đạt. Mạch 1 nên nhắc lại một ý của Bài 08 mà nó đang thiếu: mạng mục tiêu là bản chép đồng bộ định kỳ. Ý này nằm đúng trong phạm vi "nhắc lại mạng mục tiêu".
- **Bìa:** khoảng 20 âm tiết, không có câu luận điểm. Đạt.

---

## Góp ý theo trang (ưu tiên từ trên xuống)

### 1. L09-1-05: chỉ ra cơ chế chệch bằng hình, nói rõ bản chép trễ, giải thích $\tfrac{13}4$

- **Hình:** dùng nửa trên của `ddqn-example.svg` (ghi chú §2.3 đã có hình này). Ở mạch 1 chỉ hiện phần DQN; ở L09-2-07, hình đầy đủ hiện thêm phần DQN kép.
  - Hai hàng giá trị ở Nóng: mạng mục tiêu (tím, gạch chéo) $\tfrac34$ và $\tfrac{15}{16}$; mạng trực tuyến (lục lam, nét liền) $\tfrac34$ và $-\tfrac{129}{32}$.
  - Thêm một vạch xám rỗng cho $q_*$ ở mỗi hành động: $\tfrac52$ và $-10$.
  - Mũi tên "cực đại chọn" chỉ vào ô $\tfrac{15}{16}$; ngoặc giữa $\tfrac{15}{16}$ và $-10$ ghi "sai số $+\tfrac{175}{16}$".
  - Nhãn ≤ 5 âm tiết. Màu không là kênh duy nhất.
  - Sinh viên thấy được câu "cực đại chọn ô có sai số dương lớn nhất" mà không phải tự trừ. Đến mạch 2 họ nhận lại đúng hình này.
- **Cách rẻ hơn, nếu muốn giữ bảng:** thêm hàng "sai số của mạng mục tiêu" ($-\tfrac74$; $+\tfrac{175}{16}$, ô sau viền đậm). Số trong ô không tính âm tiết.
- **Câu nối:** "Cuối lượt 1, mạng mục tiêu còn là bản chép cũ." Câu này không có ký hiệu nội dòng.
- **Chú giải:** "**Nhắc lại:** $\theta^-$ là bản chép $\theta$ ở bước tối ưu 2 (Ví dụ 08.11) · $Z$: cờ kết thúc · $O'$: quan sát kế". Trang có đúng 4 ký hiệu nội dòng. Chú giải trả lời câu "các số lấy từ đâu" và gieo ý "bản sao trễ" cho phần phạm vi ở mạch 2.
- **Giải thích $\tfrac{13}4$:** cho dòng so sánh hiện dần, kèm câu "Mục tiêu còn dưới $\tfrac{13}4$: mạng mới học bốn bước." (theo ghi chú, Ví dụ 09.1). Câu nối của L09-1-06 nói nốt ý còn lại (mục 3). Bỏ bảng thì bớt được khoảng 8 âm tiết nhãn hàng, đủ chỗ cho câu này. Người viết đo lại.

### 2. L09-1-08 và L09-1-09: một họ hình theo trục $\Delta$ thay chữ và bảng

- **Hình `tham-lam-truc-delta.svg` ở L09-1-08:**
  - Trục ngang $\Delta$. Hai dải: $\Delta<0$ ghi "cả hai: chậm", nhãn "luôn chậm, $J=2$"; $\Delta>0$ ghi "cả hai: nhanh", nhãn "luôn nhanh, $J=-\tfrac23$".
  - Hai hàng nhỏ "Mát" và "Nóng" đổi hành động tại cùng một điểm $\Delta=0$.
  - Ngoài trục có ô nét đứt "$\pi_*$: nhanh ở Mát, chậm ở Nóng", ghi "không $\Delta$ nào", và mốc $\tfrac72$.
  - Hình cho thấy cả hai ý còn thiếu: tham lam là tất định và giống nhau ở hai trạng thái, và $\pi_*$ cần $\Delta>0$ cùng $2\Delta<0$ (ghi chú, câu hỏi tự kiểm tra 2 của §1.4).
- **Câu của L09-1-08:** "Vì $o(s)>0$, chính sách tham lam là tất định và chọn cùng hành động ở hai trạng thái." Không viết "tốt hơn mọi chính sách tất định" (sai, xem phần đối chiếu).
- **L09-1-09, dùng lại hình trên:** đặt ba chấm $t=2,3,4$ ($\Delta=0$, $\tfrac3{32}$, $-\tfrac{153}{64}$) trên đường bậc thang "xác suất chọn nhanh ở Nóng". Ngoặc nhỏ giữa $t=2$ và $t=3$ ghi "$\Delta$ đổi $\tfrac3{32}$". Câu cuối có thể bỏ.
- **Tùy chọn (hiện dần), lý do của chữ "khả vi":** đường nét đứt mượt ghi "đổi mượt", đi qua $0{,}5$, $0{,}547$, $0{,}008$ tại cùng ba chấm. Ghi chú có ba số này ngay sau Ví dụ 09.3 ("$\Lambda(2\Delta)$ đi $0{,}5\to0{,}547\to0{,}008$"). Công thức để sang mạch 3, ở đây chỉ ghi "cùng đặc trưng, công thức ở mạch 3". Đây cũng là bản báo trước của `softmax-vs-greedy.svg`, nên hai mạch nối nhau bằng hình.
- **Câu nối L09-1-09:** "Trong lượt 1, ba bước tối ưu liên tiếp đổi $\theta$." Đầu cột: "giá trị (chậm; nhanh) ở Nóng, $\mathbf q_\theta(2)$".

### 3. L09-1-06: câu nối lấp chỗ hở và giữ ý "một nguồn"

- **Câu nối:** "Một mẫu chưa cho chiều chệch; trên CartPole, giá trị báo vượt mọi lợi tức." Theo ghi chú, đoạn trước Ví dụ 09.2.
- **Nhãn ngoặc trên hình:** ghi "vượt cận 8,5". Thêm câu "Phép cực đại là một nguồn của phần vượt." (theo ghi chú, đoạn sau hình), để trang không gán cả 8,5 cho phép cực đại. Đo lại; nếu vượt 40, bỏ chữ "Vậy" và rút câu CartPole.

### 4. L09-1-07 và L09-1-10: nguồn, kết quả và cơ chế trên mặt trang

- **L09-1-07:**
  - "DQN kép (Double DQN; van Hasselt và cộng sự, 2016): mạng trực tuyến chọn hành động, mạng mục tiêu đánh giá." Câu này nối với hàng "trực tuyến" của L09-1-05 và lấp chỗ "mạng nào chọn".
  - "Ở trò Atari Asterix, giá trị DQN báo tăng vọt đúng lúc điểm giảm." Đặt tên trò sau chữ "Atari".
  - Bảng nhỏ: trung vị điểm chuẩn hóa trên 49 trò, DQN $93{,}5\,\%$, DQN kép $114{,}7\,\%$ (ghi chú, Nhận xét 09.9). Số trong ô không tính âm tiết. L09-2-14 giữ Bảng 2, Pong, Rainbow và phạm vi.
- **L09-1-10:**
  - Câu nối: "Gradient chính sách chỉnh tham số của chính sách để lợi tức kỳ vọng tăng." Không dùng $\theta$ ở đây cho đến L09-1-12.
  - Hình `alphago-hai-giai-doan.svg`, theo ghi chú §1.4:
    - hộp "ván chuyên gia" → hộp "mạng có giám sát";
    - mũi tên "khởi tạo" → hộp "mạng học tăng cường", có vòng "tự chơi" và biểu đồ cột nhỏ "phân phối nước đi";
    - mũi tên đấu ngược lại ghi "thắng > 80 %".
  - Câu: "Mạng cho phân phối trên nước đi và học từ ván do chính nó chơi." Câu này nối ứng dụng với bài toán 2.
  - Dòng nguồn: "Sutton và Barto (2018), tr. 444–446" (xem phần kiểm luật về Silver 2016).

### 5. Trình tự bài toán → ví dụ → ứng dụng: cách sửa giữ ý tác giả

Tác giả muốn L09-1-12 đứng sau câu hỏi, vì đáp án câu hỏi là lý do của bài toán 2. Cách sửa trong luật mà không dời trang:

- Câu nối của L09-1-05: "Bài toán 1 tìm mục tiêu bootstrap không chệch lên." Ý "bản chép cũ" chuyển vào chú giải (mục 1).
- Câu nối của L09-1-08: "Bài toán 2 học chính sách mà không chọn bằng cực đại."
- L09-1-12 giữ tiêu đề "So sánh hai bài toán của bài" và làm trang tổng hợp đầu vào–đầu ra.

Như vậy mỗi bài toán được phát biểu trước ví dụ và ứng dụng của nó. Nếu tác giả chấp nhận dời trang, cách của lần trước (đưa L09-1-12 lên sau L09-1-04) vẫn sạch hơn.

### 6. L09-1-12: đủ phát biểu của bài toán 2

- Thêm công thức hiển thị $J(\theta)=\mathbb E_{\pi_\theta}[G_0]$ (không tính âm tiết). Chú giải: "$\pi_\theta(a\mid s)$: xác suất chọn $a$ ở $s$".
- Ô đầu vào: "lượt do $\pi_\theta$ **hiện tại** sinh, không có mô hình". Ô đầu ra: "$\theta$ cực đại hóa $J(\theta)$; xác suất đổi mượt theo $\theta$". Câu sau ngắn hơn câu cũ, bù được chỗ cho chú giải. Nó cũng là lý do của chữ "khả vi" và nối với đường mượt ở L09-1-09.
- Ô bài toán 1, thêm "tác tử không biết $q_*$" (ghi chú §1.3). Đây là lý do không thể trừ thẳng sai số.
- Trang đang 79/80; người viết đo lại sau khi đổi.

### 7. L09-1-11: cùng đặc trưng, câu đủ nghĩa, trần công thức

- Thay câu xác suất trong hộp bằng bảng nhỏ hai cột, Mát ($o=1$) và Nóng ($o=2$):
  - hàng "xác suất nhanh": $\tfrac14$ và $\tfrac1{10}$;
  - hàng "nhanh : chậm": $1:3$ và $1:9=(1:3)^2$.

  Sinh viên tự thấy xác suất theo mức nóng mà chưa cần $\Lambda$. Số trong ô không tính âm tiết. Tỉ lệ này suy thẳng từ $\Lambda(-\ln3)$ và $\Lambda(-2\ln3)$ ở ghi chú; nếu cổng NT3 đòi chữ y hệt thì thêm một dòng vào ghi chú, sau Ví dụ 09.3.
- Hộp: "**Câu hỏi:** Chính sách trong bảng chọn theo mức nóng. So sánh $J=v(\mathrm M)$ của nó với $J=2$ của luôn chậm."
- Gộp dòng rút gọn vào khối hệ Bellman (luật ≤ 2 công thức hiển thị).
- "**Lời giải:** C. $J\approx2{,}28$ vượt cả hai chính sách tham lam, không nằm giữa $-\tfrac23$ và $2$."

### 8. Trang khung

- **L09-1-02:**
  - "Hai lượt do chính sách đều sinh (mỗi hành động xác suất ½):".
  - "**Nhắc lại:** xe đua có ba trạng thái và hai hành động; nhãn cạnh ghi hành động · xác suất · phần thưởng; $\gamma=\tfrac12$."
  - "mạng Q không tầng ẩn" thay cho "mạng Q sâu … dùng"; tên đầy đủ "deep Q-network, DQN" giữ trong ngoặc.
  - Chuyển công thức $Q_\theta$ thành công thức hiển thị (trần ký hiệu nội dòng).
- **L09-1-04:** trên sơ đồ neo, đổi nhãn "chính sách đổi đột ngột" thành "tham lam: tất định, nhảy" (≤ 5 âm tiết) để giới hạn thứ hai của đề bài có tên ngay từ đầu.

---

## Điểm trừ theo tiêu chí

| Mã trang | Tiêu chí | Điểm trừ | Cách sửa |
|---|---|---|---|
| L09-1-12 (với L09-1-05, L09-1-08) | Mạch dẫn dắt | Bài toán phát biểu sau ví dụ, ứng dụng và câu hỏi, lệch NT-RL-14 bước 1 | Góp ý 5 |
| L09-1-07, L09-1-10 | Mạch dẫn dắt | Ứng dụng không có nguồn trên mặt trang (bước 3); L09-1-07 không nêu kết quả | Góp ý 4 |
| L09-1-11, L09-1-02, L09-1-08 | Mạch dẫn dắt | Ba công thức hiển thị; năm ký hiệu nội dòng; hai phần tử mới | Phần kiểm luật, góp ý 7, 8 |
| L09-1-02, L09-1-07, L09-1-10, L09-1-11 | Mạch dẫn dắt | "chính sách đều", tên trò trước "Atari", $\theta$ đổi vai, "So $J$ với 2" | Góp ý 4, 7, 8 |
| L09-1-05 | Ý đồ của mạch | $\tfrac{79}{32}<\tfrac{13}4$ hiện mà không giải thích, ngược với "chệch lên" | Góp ý 1, 3 |
| L09-1-05 | Ý đồ của mạch; Liên kết ví dụ–toán | Bản chép trễ và nguồn của $\theta$, $\theta^-$ không có trên trang (mâu thuẫn với mục 1.8) | Góp ý 1 |
| L09-1-09, L09-1-12 | Ý đồ của mạch; Từ lý thuyết đến thuật toán | Lý do "khả vi" và "lượt do $\pi_\theta$ hiện tại sinh" chưa có | Góp ý 2, 6 |
| L09-1-07, L09-1-10 | Hiểu trực quan thuật toán | DQN kép: không biết mạng nào chọn, mạng nào đánh giá; gradient chính sách chưa nối với bài toán 2 | Góp ý 4 |
| L09-1-08, L09-1-11 | Cân bằng trực giác–chứng minh | "$\pi_*$ ngoài lớp tham lam" thiếu lý do; "cùng đặc trưng" không kiểm được; "tất định" không có | Góp ý 2, 7 |
| L09-1-08, L09-1-12 | Liên kết ví dụ–toán | $\tfrac72$ không có đường tính; $J(\theta)$, $\pi_\theta$ không có trên trang | Góp ý 2, 6 |
| L09-1-05, L09-1-08, L09-1-09, L09-1-10 | Trực quan hóa | Cơ chế cực đại, lớp tham lam theo $\Delta$, bước nhảy và quy trình AlphaGo vẫn bằng bảng hay chữ; chưa hình nào trong ba hình đề xuất được làm | Góp ý 1, 2, 4 |
| L09-1-06 | Cân bằng trực giác–chứng minh | Bỏ ý "phép cực đại là một nguồn", nên trang nói rộng hơn ghi chú | Góp ý 3 |

## Câu hỏi cho tác giả

1. **Tên trên trang Mục tiêu và Nội dung (L09-1-03, L09-1-04).** Softmax, hàm điểm, Q-learning kép, REINFORCE, định lý gradient chính sách xuất hiện ở hai trang này trước khi được giải thích. Khung mở đầu của NT-RL-14 đặt hai trang này trước mọi trang nội dung, nên không thể giải thích các tên đó ở lần dùng đầu mà vẫn trong trần. Hai trang này có được miễn yêu cầu "mọi tên được giải thích ở lần dùng đầu" không? Không trừ điểm.
2. **Cấu trúc mạch so với chữ của NT-RL-14.** Luật ghi mỗi bài toán có một mạch "tính chất + thuật toán chính" rồi một mạch "cải tiến". Bài 09 làm khác:
   - bài toán 1 gộp cải tiến (Q-learning kép) vào mạch 2;
   - bài toán 2 tách tính chất (mạch 3) khỏi thuật toán chính (mạch 4) và không có mạch cải tiến, vì cải tiến tự nhiên là đường cơ sở, thuộc Bài 10.

   Sửa đúng chữ của luật thì phải trái ranh giới Bài 10. Xin tác giả xác nhận cách chia năm mạch. Không trừ điểm.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 7,5 | Mốc 7, cộng 0,5: nay thấy vì sao cần cả hai bài toán (Asterix ở L09-1-07, $J\approx2{,}28>2$ ở L09-1-11), nhưng bản chép trễ, lý do "khả vi" và chỗ $\tfrac{79}{32}<\tfrac{13}4$ phải lấy từ ngoài trang (L09-1-05, L09-1-12) |
| Hiểu trực quan thuật toán | 7,5 | Mốc 7, cộng 0,5: chính sách tham lam kể lại đủ, gradient chính sách đã có một câu ý tưởng, nhưng DQN kép chưa nói mạng nào chọn, mạng nào đánh giá (L09-1-07) |
| Mạch dẫn dắt | 7,5 | Mốc 7, cộng 0,5: câu sai và câu thừa đã sửa, nhưng bài toán vẫn phát biểu sau ví dụ và ứng dụng (L09-1-12), nguồn không trên trang, và có ba chỗ vượt trần công thức, ký hiệu, phần tử mới (L09-1-11, L09-1-02, L09-1-08) |
| Trực quan hóa | 7,5 | Mốc 7, cộng 0,5: hình xe đua, trục CartPole, trục $J$ và sơ đồ neo mang ý, nhưng cơ chế cực đại, lớp tham lam theo $\Delta$ và AlphaGo vẫn bằng bảng hay chữ (L09-1-05, L09-1-08, L09-1-09, L09-1-10) |
| Liên kết ví dụ–toán | 8 | Mốc 8: $(1-Z)$, "luôn nhanh" và hệ Bellman đã có dòng thay số đọc được, còn $\theta^-$, $\tfrac72$ của $\pi_*$, $J(\theta)$ và $\pi_\theta$ chưa có nghĩa trên trang |
| Cân bằng trực giác–chứng minh | 7,5 | Mốc 7, cộng 0,5: cận CartPole và lớp tham lam có lý do, nhưng "$\pi_*$ ngoài lớp" và "cùng đặc trưng" vẫn thiếu lý do (L09-1-08, L09-1-11) |
| Từ lý thuyết đến thuật toán | 7,5 | Mốc 7, cộng 0,5: hàng "trực tuyến" ở L09-1-05 và chính sách ngẫu nhiên báo trước DQN kép và softmax nhưng chưa câu nào chỉ ra; giả thiết "lượt do $\pi_\theta$ hiện tại sinh" và lý do khả vi chưa có (L09-1-12) |
