# Nhận xét của Claude CLI (thay Codex): storyboard mạch 4 "Học trực tiếp chính sách: REINFORCE", Bài 09 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-09/storyboard.md` tại `16a5b32` cộng thay đổi chưa commit; 14 trang (L09-4-00, L09-4-01, L09-4-03, L09-4-02, L09-4-04, L09-4-05, L09-4-06, L09-4-07, L09-4-08, L09-4-09, L09-4-10, L09-4-11, L09-4-12, L09-4-13).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach4-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,21).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 4 "Học trực tiếp chính sách: REINFORCE", Bài 09: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L09-4-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo rà storyboard mạch 4 "Học trực tiếp chính sách: REINFORCE" (Bài 09), bản v2

Tôi đã đọc mạch 4 trong `storyboard-mach.md`, nhận xét lần trước (`nhan-xet-truoc.md`), phần chung (`storyboard-chung.md`) và các mục §3.1–§4.4, Tình huống 09.2, Bài tập 09.9–09.10 và "Đọc thêm: Vì sao bỏ $\gamma^t$" của `ghi-chu.md`. Tôi đã kiểm lại mọi số trên mặt trang: cột đóng góp ở L09-4-02 và L09-4-04, $\tfrac{81}8$, các hàm điểm và $\widehat g\approx5{,}898$ ở L09-4-13, $p_{\mathrm M}$, $p_{\mathrm N}$, $J$. Tất cả khớp ghi chú, không có lỗi số.

Tóm tắt: bản v2 đã sửa các chỗ tốn ít chữ. Đó là lý do phải lấy mẫu, nghĩa của $\psi$, cột đóng góp vào $\Delta$, ký hiệu ở L09-4-13, tên "lượt ngắn", "Bernoulli–logistic" và tiêu đề "Hội tụ: …". V2 còn thêm một hình vòng thuật toán. Phần lớn đề xuất cần thêm lý do hay hình thì chưa làm: đường $J$ dựng dần, lý do của các điểm cài đặt, vì sao bỏ $\gamma^t$ thì chệch, điểm dừng trên ví dụ, và việc đóng bài toán 2.

---

## 1. Kể lại như sinh viên

*(Chỉ dựa trên mục "Mặt trang" và hình dự kiến của L09-4-00 đến L09-4-13.)*

### 1.1 Ý đồ của mạch

Mạch 3 cho $\nabla J$ dưới dạng một kỳ vọng trên các lượt. Không biết $p$ thì không tính được kỳ vọng đó (L09-4-01). Vì vậy mạch 4 dùng một lượt làm một mẫu và đi một bước lên dốc sau mỗi lượt; đó là REINFORCE. Mạch đi từ công thức $\widehat g$, qua tính tay và listing, tới bốn câu hỏi đánh giá: có chệch không, phân tán bao nhiêu, bỏ $\gamma^t$ thì sao, hội tụ về đâu và tốn bao nhiêu. Mạch kết bằng nhận xét: một lượt có thể làm $J$ giảm.

- **Vì sao phải lấy mẫu:** đã rút ra được từ L09-4-01. Bản v1 chưa có ý này.
- **"Không cần mô hình":** chỉ suy được gián tiếp, vì listing L09-4-03 chỉ dùng dữ liệu của lượt và HÀM-ĐIỂM. Không trang nào nói thẳng "mỗi số hạng chỉ cần dữ liệu của lượt và công thức của $\pi_\theta$".
- **REINFORCE giải bài toán 2 tới đâu:** không rút ra được từ trang chiếu (L09-4-09). Trang có "$J$ … lên $2{,}24$", nhưng không đặt số này cạnh $2$ của chính sách tham lam tốt nhất hay $2{,}29$ của đỉnh. Sinh viên phải tự nhớ từ mạch 1 rằng tham lam chỉ đạt $J\le2$.

### 1.2 Thuật toán REINFORCE

- **Ý tưởng trong một câu:** chạy hết một lượt bằng chính sách hiện tại; với mỗi bước, nhân lợi tức chiết khấu với hướng làm tăng xác suất của hành động đã làm; cộng lại thành $\widehat g$ rồi đi một bước theo $\widehat g$.
- **Các bước bằng lời** (theo hình vòng L09-4-01, listing L09-4-03 và bảng L09-4-04):
  1. Chạy một lượt; mỗi bước rút hành động ngẫu nhiên theo chính sách.
  2. Hết lượt, tính lợi tức ngược từ cuối lượt về đầu.
  3. Ở mỗi bước, nhân lợi tức chiết khấu với hàm điểm, rồi cộng các tích lại. Mọi hàm điểm tính tại cùng tham số.
  4. Cộng $\alpha$ lần tổng đó vào tham số, rồi chạy lượt mới bằng tham số mới.
- **Vì sao từng bước làm được việc của nó:**
  - Bước 1 phải rút ngẫu nhiên. L09-4-05 ghi "`argmax` làm mất tính không chệch", nhưng không nói vì sao: lấy cực đại thì lượt không còn do $\pi_\theta$ sinh. Tính không chệch chỉ được phát biểu ở trang sau (L09-4-06). Rút ra được một nửa.
  - Tham số giữ nguyên trong lượt. L09-4-05 chỉ ra lệnh như vậy; lý do chỉ nối được khi sinh viên đọc tới dòng "Giả thiết:" của L09-4-06. Rút ra được một nửa.
  - Bước 3 đẩy xác suất theo dấu của lợi tức. Chú giải "hướng tăng xác suất của $A_t$" (L09-4-01) và "Trực quan." của L09-4-02 cho nửa "lợi tức âm thì giảm"; nửa "lợi tức dương thì tăng" chỉ đọc được từ con số $\tfrac74$ ở hàng $t=0$ của L09-4-04.
  - Lượt 2 có mọi lợi tức âm mà $J$ vẫn tăng: đây là chỗ khó nhất. Cột đóng góp mới ($+\tfrac12,-\tfrac32,-5$) cho thấy bước đầu đẩy ngược hai bước sau. Nhưng mạch 4 không nhắc $\Delta=\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}}$, cũng không nhắc $p_{\mathrm M}=\Lambda(\Delta)$, $p_{\mathrm N}=\Lambda(2\Delta)$. Vì vậy sinh viên không nói được vì sao $\Delta$ âm làm $J$ tăng từ $1{,}41$ lên $2{,}28$. **Không rút ra được từ trang chiếu (L09-4-02).**
  - Ước lượng đúng về trung bình: rút ra được từ L09-4-06, nhờ dòng "vì $\widehat g$ là đại lượng trong kỳ vọng của định lý".
  - Thuật toán dừng ở đâu: L09-4-09 ghi "một điểm dừng của $J$". **Không rút ra được từ trang chiếu** điểm dừng là gì ($\nabla J=0$) và nằm ở đâu trên xe đua ($\Delta\approx-1{,}27$).
- **Khớp listing với chạy tay:** đầu cột L09-4-04 đã ghi TÍNH-LỢI-TỨC và HÀM-ĐIỂM. Còn thiếu kết quả của CẬP-NHẬT-CHÍNH-SÁCH: bảng chỉ cho $\Delta=-\tfrac14$, không cho $\theta=(\tfrac18;-\tfrac18)$, trong khi listing trả $\theta$.
- **Khác phương pháp trước ở đâu:**
  - So với Monte Carlo gradient (L09-4-03): rút ra được chỗ giống (chờ hết lượt, dùng lợi tức thực) và chỗ khác (hướng $\psi_\theta$, chiều tăng $J$). Trang không nói Monte Carlo gradient đi theo hướng nào, nên vế "khác ở hướng" chỉ nửa có nghĩa.
  - So với DQN kép: rút ra được từ L09-4-00 ("không phép cực đại") và L09-4-13(d) ("không bootstrap ↔ bootstrap").
- **Biến thể bỏ $\gamma^t$ (L09-4-08):** rút ra được nó làm gì và việc nó có thể đi xuống. **Không rút ra được từ trang chiếu** vì sao nó chệch: bỏ $\gamma^t$ thì lần ghé muộn được đếm như lần ghé sớm, nên Nóng nặng hơn. Cũng không rút ra được nó dừng sai ở đâu: $\Delta\approx-1{,}71$ thay cho $-1{,}27$.
- **Hàm mất mát thay thế (L09-4-05):** rút ra được $-\nabla L=\widehat g$. **Không rút ra được từ trang chiếu** vì sao có dấu trừ (thư viện hạ gradient) và việc giá trị $L$ không đo chất lượng chính sách.

### 1.3 Công thức chính

| Công thức (trang) | Kể lại được | Chỗ không rút ra được từ trang chiếu |
|---|---|---|
| $\theta\leftarrow\theta+\alpha\widehat g$, $\widehat g=\sum_t\gamma^tG_t\psi_\theta(S_t,A_t)$ (L09-4-01, thay số ở L09-4-02) | $\psi$ là hướng tăng xác suất của hành động đã làm; $\alpha$ là bước học; dòng thay số $(3;-3)$, $\Delta=-\tfrac32$ đủ đường tính. | Nhãn (1) "lợi tức chiết khấu" mơ hồ, vì $G_t$ đã là lợi tức chiết khấu; vì sao nhân thêm $\gamma^t$ không rút ra được (L09-4-01). $T$ xuất hiện ở công thức hiển thị L09-4-01 trước khi được giải thích ở L09-4-03. $J:1{,}41\to2{,}28$ không có đường tính (L09-4-02). |
| $\Delta=\alpha\cdot$(tổng đóng góp) (L09-4-02, L09-4-04) | Mỗi bước đẩy $\Delta$ lên hay xuống bao nhiêu. | $\widehat g_{\mathrm{nh}}$, $\widehat g_{\mathrm{ch}}$ là ký hiệu mới chưa giải thích. Mạch 4 không nhắc nghĩa của $\Delta$, nên không nối được $\Delta$ với $p_{\mathrm M}\approx0{,}438$ hay với $J$ (L09-4-04, hiện dần 6). |
| $\mathbb E[\widehat g]=\nabla J(\theta)$ (L09-4-06) | Trung bình trên mọi lượt của chính sách hiện tại bằng gradient. | $\tfrac{414}{289}$ không có nguồn trên trang; sinh viên chỉ gặp $1{,}43$ ở bảng L09-4-08, hai trang sau. |
| Độ lệch chuẩn $2{,}355$, $27\%$ (L09-4-07) | Độ phân tán của $\widehat g$ và tỉ lệ lượt đẩy ngược. | Trang không so $2{,}355$ với $1{,}43$, và không nói hai số tính đúng trên mọi lượt hay bằng mô phỏng. |
| $\sum_tG_t\psi_t$ và bảng kỳ vọng (L09-4-08) | Ước lượng khi bỏ $\gamma^t$; tại $(\tfrac34;-\tfrac34)$ nó ngược chiều $\nabla J$. | Vì sao chệch, dừng ở đâu; điểm $(\tfrac34;-\tfrac34)$ là $\theta$ sau lượt 2 (đã qua đỉnh) không được nhắc. |
| $\sum_k\alpha_k=\infty$, $\sum_k\alpha_k^2<\infty$ (L09-4-09) | Điều kiện của bước học. | Mỗi vế làm gì. Listing và lần chạy $1\,000$ lượt dùng $\alpha$ cố định, trong khi bảo đảm cần $\alpha_k$ giảm; không câu nào nối hai chỗ. |
| $O(Td)$ (L09-4-09) | $T$ là số bước của lượt. | $d$ là gì; vì sao "chỉ dùng một lần". |
| $L=-\sum_t\gamma^tG_t\log\pi_\theta$ (L09-4-05) | $-\nabla L=\widehat g$. | Dấu trừ và việc giá trị $L$ vô nghĩa. |

---

## 2. Đề xuất lần trước đã thực hiện tới đâu

| Đề xuất lần trước | Trang | Tình trạng | Đánh giá |
|---|---|---|---|
| Nói vì sao lấy mẫu ("Không biết $p$ …") | 4-01 | Đã làm | Tốt. Nên gọi đủ tên "định lý gradient chính sách". |
| Chú giải $\psi$: "hướng tăng xác suất của $A_t$" | 4-01 | Đã làm | Tốt. |
| Nhãn (1) nói rõ vai của $\gamma^t$ | 4-01 | Một phần | "lợi tức chiết khấu" vẫn không giải thích $\gamma^t$. |
| Câu so với Monte Carlo gradient nêu cả hai phía | 4-03 | Đã làm | Tốt, nhưng đẩy trang lên ≈39/40. |
| Cột đóng góp vào $\Delta$ | 4-02, 4-04 | Đã làm | Số đúng. Đầu cột dùng ký hiệu mới $\widehat g_{\mathrm{nh}}-\widehat g_{\mathrm{ch}}$; thiếu dòng nhắc nghĩa của $\Delta$. |
| "Nhắc lại:" hàm điểm tại $\theta=0$ | 4-02 | Chưa | |
| Tên hàm con ở đầu cột | 4-04 | Đã làm | Chưa có hàng hay dòng CẬP-NHẬT-CHÍNH-SÁCH $\theta=(\tfrac18;-\tfrac18)$. |
| "Trực quan." đủ hai nửa | 4-02 | Chưa | Mục "Quyết định" ghi đã sửa "đủ nghĩa", nhưng nội dung vẫn chỉ có nửa "lợi tức âm". |
| "Trực quan." cho chạy tay (chậm ở Nóng bị giảm dù tối ưu) | 4-04 | Chưa | Trang mới ≈18 âm tiết, còn chỗ. |
| Hình đường $J$ dựng dần | 4-02, 4-04, 4-13 | Chưa | V2 thêm hình vòng thuật toán ở 4-01, một bổ sung tốt ngoài đề xuất. |
| Ghi $p_{\mathrm M}$, $p_{\mathrm N}$ tại $\Delta=-\tfrac32$ | 4-02 | Chưa | |
| Bỏ "$\cdot$" ở tọa độ sau | 4-04 | Đã làm | |
| Chú thích listing gắn với tính chất | 4-03 | Một phần | 2.1 có "$A_t\sim\pi_\theta$", 2.3 có "cùng θ"; đây là mô tả, chưa nêu lý do. 2.4 chưa có chú thích. |
| HÀM-ĐIỂM tổng quát, softmax là trường hợp riêng | 4-03 | Chưa | |
| Nối $\alpha$ cố định với $\alpha_k$ | 4-03, 4-09 | Chưa | |
| Mỗi điểm cài đặt một lý do; thêm "không dùng lại lượt cũ" | 4-05 | Một phần nhỏ | Chỉ điểm `argmax` có nửa lý do. $L$ vẫn là công thức nội dòng. |
| Gom độ chệch (06 → 08 → 07) | 4-06–4-08 | Chưa | |
| Nguồn của $\tfrac{414}{289}$; phi ví dụ có số | 4-06 | Một phần | Phi ví dụ đã có "vì sao" (kỳ vọng khác $\nabla J$), chưa có số của Tình huống 09.2. |
| Dòng "vì" cho bỏ $\gamma^t$; hình điểm dừng sai | 4-08 | Chưa | |
| Giải thích lượt ngắn, $\pi_0$; câu nguồn phương sai đủ nghĩa; so $2{,}355$ với $1{,}43$ | 4-07 | Một phần | Lượt ngắn đã giải thích, $\pi_0$ đã bỏ khỏi mặt trang, nhãn "Nguồn:" đã bỏ. Còn thiếu phép so với $1{,}43$, xác suất của từng lượt và vạch "đỉnh". |
| Tiêu đề "Hội tụ: …"; câu chi phí và kết quả đủ nghĩa | 4-09 | Đã làm | |
| Điểm dừng trên ví dụ; so $2{,}24$ với $2$ và $2{,}29$; trực giác Robbins–Monro | 4-09 | Chưa | Đây là chỗ đóng bài toán 2. |
| Lời giải câu hỏi bác phương án nhiễu | 4-10 | Một phần | Câu hỏi mới tốt hơn (không hỏi lại số in sẵn). Lời giải chưa bác A; phương án lệch bảng §1.9. |
| Giải thích "Bernoulli–logistic" | 4-11 | Đã làm | |
| Tiêu đề "Bài tập: …" | 4-12 | Chưa | Rủi ro trần: ≈62 âm tiết, có thể bị chấm trần 40. |
| Sửa ký hiệu $\pm(\cdot;\cdot;\cdot)$ | 4-13 | Đã làm | Tốt. Hàng (c) vẫn chưa nêu lý do $J$ giảm. |
| Dòng khóa năm cụm | 4-00 | Chưa | Vẫn thiếu "lượt của chính sách hiện tại" và "hội tụ tới điểm dừng". |
| Liên hệ thực tế (AlphaGo) trong mạch 4 | — | Chưa | |

Tính ra, khoảng mười đề xuất đã làm trọn, sáu đề xuất làm một phần, khoảng mười hai đề xuất chưa làm. Mục "Quyết định" của L09-4-02 ghi đã thêm dòng "Trực quan." đủ nghĩa, nhưng chữ trên mặt trang chưa đổi; nên rà lại mục này.

---

## 3. Kiểm trình tự NT-RL-14 cho REINFORCE

| Bước | Trang | Kết quả |
|---|---|---|
| 1. Bài toán | L09-1-08, L09-1-12 | Có ở mạch 1. |
| 2. Ví dụ | L09-1-09 | Có. |
| 3. Ứng dụng có nguồn | L09-1-10 (AlphaGo) | Có ở mạch 1. Mạch 4 không có dòng liên hệ thực tế cho REINFORCE, dù ghi chú §1.4 có sẵn: mạng chính sách của AlphaGo được cải thiện bằng gradient chính sách qua ván tự chơi. |
| 4. Tính chất | mạch 3 | Có. L09-4-01 đã nối bằng "Không biết $p$". |
| 5. Ý tưởng và một cập nhật tính tay | L09-4-01, L09-4-02 | Đúng thứ tự. Còn thiếu đường từ $\Delta$ tới $J$. |
| 6. Listing, rồi chạy tay hiện dần | L09-4-03, L09-4-04 | Đúng, có fragment. |
| 7. Cài đặt (không mã) | L09-4-05 | Có, chưa có lý do. |
| 8. Đánh giá | L09-4-06 đến L09-4-09 | Có chệch, phương sai, chi phí và điều kiện hội tụ. **Lệch (a):** chưa nêu điểm bất động trên ví dụ. **Lệch (b):** độ chệch bị L09-4-07 cắt đôi (4-06 không chệch → 4-07 phương sai → 4-08 lại chệch), và chỗ chuyển 4-07 → 4-08 không có lý do. |
| 9. Cải tiến | — | Theo ranh giới, đường cơ sở thuộc Bài 10, nên không trừ. Giới hạn mở "phương sai lớn buộc bước học nhỏ" chưa lên mặt trang. |
| 10. Câu hỏi, bài tập | L09-4-10, L09-4-11, L09-4-12/13 | Đủ; bài tổng hợp có "Lời giải:" ở cuối mạch nội dung cuối. Câu hỏi L09-4-10 và câu (c) của L09-4-12 hỏi cùng một việc; dòng cuối của L09-4-13 lặp đáp án của L09-4-10. |

---

## 4. Yêu cầu chung, ranh giới, giả thiết, mật độ

- **Dòng khóa L09-4-00:** bốn cụm đều là kiến thức thu được. Còn thiếu giả thiết then chốt và kết quả hội tụ. Đề xuất năm cụm:
  1. "một lượt của chính sách hiện tại cho một ước lượng không chệch của gradient"
  2. "mỗi lượt một bước tăng gradient, không phép cực đại, không mô hình"
  3. "phương sai đến từ lợi tức, độ dài lượt và hàm điểm"
  4. "bỏ trọng số chiết khấu hay dùng lượt cũ làm ước lượng chệch"
  5. "bước học giảm dần đưa tham số tới điểm dừng của hàm mục tiêu"
- **Khung khái niệm cho $\widehat g$:** định nghĩa ở 4-01, ví dụ ở 4-02, phi ví dụ ở 4-06 (lượt cũ) và 4-08 (bỏ $\gamma^t$), tính chất ở 4-06 và 4-07. **Thiếu liên hệ thực tế.**
- **Trường hợp riêng:** HÀM-ĐIỂM ở 4-03 chỉ trả công thức softmax, mâu thuẫn với "Đầu vào: chính sách $\pi_\theta$ khả vi" trên cùng trang.
- **Câu cụt còn lại:**
  - 4-02: "Lượt 2, $\theta=0$, …; lợi tức tính ngược."
  - 4-04: "Lượt 1 bốn bước, cùng …" và "…, kém lượt 2."
  - 4-06: "Hai lượt cho hai ước lượng: …" (lượt nào, tại $\theta$ nào).
- **Tên ở lần dùng đầu:**
  - $T$ trong công thức hiển thị 4-01;
  - $\widehat g_{\mathrm{nh}}$, $\widehat g_{\mathrm{ch}}$ ở 4-02;
  - "điểm dừng" và $d$ ở 4-09.
- **Ranh giới:** đúng. Mạch không định nghĩa lại DQN, không nêu đường cơ sở hay actor–critic.
- **Giả thiết:** 4-06 đúng ghi chú; nên viết "chính sách **hiện tại**" cho khớp yêu cầu. 4-09 nên thêm "lượt như ở trang không chệch". Thiếu vế này, sinh viên tưởng chỉ cần điều kiện bước học.
- **Mật độ, cần đo lại bằng `deck_lint.py`:**
  - Có thể vượt trần 4 ký hiệu nội dòng:
    - 4-03: dòng "Đầu vào:" có năm ký hiệu, câu so sánh có thêm $\psi_\theta$, $J$;
    - 4-04: dòng đầu và hiện dần 6, khoảng sáu ký hiệu;
    - 4-05: khoảng sáu ký hiệu;
    - 4-06: khoảng tám ký hiệu;
    - 4-09: $\alpha_k$, $T$, $O(Td)$, $\alpha$, $J$ và các số.
  - Sát trần âm tiết: 4-03 (39/40), 4-06 (50/50), 4-09 (49/50), 4-11 (78/80). Mọi đề xuất dưới đây có thêm chữ đều kèm phần cắt bỏ.

---

## 5. Góp ý theo trang (ưu tiên từ trên xuống, không thêm trang)

### L09-4-02 và L09-4-04: cho thấy tham số đổi thế nào và $J$ đổi theo ra sao (ưu tiên 1)
- **L09-4-02, dòng đầu:** "Áp công thức trên lượt 2 tại $\theta=0$, với $\tB\gamma=\tfrac12$, $\alpha=\tfrac14$."
- **L09-4-02, công thức hiển thị thứ hai** (còn chỗ: trang mới có một), có nhãn "Nhắc lại:": $\Delta=\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}},\ p_{\mathrm M}=\Lambda(\Delta),\ p_{\mathrm N}=\Lambda(2\Delta)$. Công thức hiển thị không tính âm tiết và không tính vào trần ký hiệu nội dòng.
- **Đầu cột:** đổi thành "góp vào $\Delta$, chưa nhân $\alpha$" ở cả hai bảng, bỏ ký hiệu $\widehat g_{\mathrm{nh}}$, $\widehat g_{\mathrm{ch}}$.
- **Công thức hiển thị thứ nhất:** thêm "$\Rightarrow p_{\mathrm M}\approx0{,}18,\ p_{\mathrm N}\approx0{,}05,\ J\approx2{,}28$".
- **"Trực quan." ở 4-02:** "Lợi tức đều âm nên mỗi bước giảm xác suất hành động đã làm; hai bước nhanh đẩy mạnh hơn bước chậm, nên chính sách nghiêng về chậm."
- **Hình H2, "dải $\Delta$", đặt dưới bảng L09-4-04** (rộng 720 px, cao khoảng 140 px). Trang này mới ≈18 âm tiết nên còn chỗ.
  - Hàng dưới là trục $\Delta$ từ $-1$ đến $0{,}5$. Bốn mũi tên nối đuôi nhau, hiện cùng các hàng 1–4 của bảng:
    - $+\tfrac7{16}$, nhãn "nhanh ở Mát";
    - $+\tfrac18$, nhãn "chậm ở Nóng", tô cam vì đây là hành động tốt mà vẫn bị giảm;
    - $-\tfrac3{16}$, nhãn "nhanh ở Mát";
    - $-\tfrac58$, nhãn "nhanh ở Nóng".
  - Điểm cuối ghi $\Delta=-\tfrac14$.
  - Hàng trên là một đường $J(\Delta)$ nhỏ, có chấm $1{,}41\to1{,}75$, hiện ở bước 6.
  - Mọi nhãn ≤ 5 âm tiết.
  - Hình cho sinh viên thấy hai điều: từng bước đẩy chính sách theo chiều nào, và một bước "sai chiều" là nguồn phương sai mà L09-4-07 sẽ nêu.
- **L09-4-04, dòng đầu:** "Chạy listing trên lượt 1 (bốn bước), cùng $\theta=0$ và $\alpha=\tfrac14$." Hiện dần 6 thay bằng: "$\theta=(\tfrac18;-\tfrac18)$; $J$ tăng từ $1{,}41$ lên $1{,}75$, ít hơn bước trên lượt 2." Con số $p$ chuyển vào hình để giảm ký hiệu nội dòng.

### L09-4-01: cho $\gamma^t$ một nghĩa
- **Nhãn (1):** "phần của lợi tức cả lượt đến sau $A_t$". Đúng như vậy: $\gamma^tG_t=G_0-G_{<t}$, cách tách mà mạch 3 đã dùng. Nhãn này giải thích $\gamma^t$ mà không cần thêm trang.
- **Nhãn (2):** "hướng tăng xác suất của hành động đã làm". Cách viết này bớt một ký hiệu nội dòng.
- **Công thức hiển thị:** viết $\sum_t$ thay cho $\sum_{t=0}^{T-1}$, để $T$ xuất hiện lần đầu ở chú thích listing, nơi nó được giải thích.
- **Hình vòng:** mũi tên quay về ghi "lượt cũ bỏ đi" (4 âm tiết). Nhãn này mang luôn ý "không dùng lại lượt cũ" mà L09-4-05 không còn chỗ.

### L09-4-03: listing nói vì sao, HÀM-ĐIỂM tổng quát
- Bỏ dòng "Đầu vào:/Đầu ra:" trên mặt trang, vì nó trùng chú thích đầu listing; chữ trong `<pre>` không tính âm tiết. Trang giảm khoảng 15 âm tiết và năm ký hiệu nội dòng.
- Chú thích `▷`:
  - 2.1: "lượt phải của $\pi_\theta$ hiện tại";
  - 2.3: "một mẫu của $\nabla J$ tại $\theta$ đã sinh lượt";
  - 2.4: "dấu cộng: tăng $J$; $\alpha$ nhỏ vì phương sai".
- HÀM-ĐIỂM: dòng 1 "trả $\nabla_\theta\log\pi_\theta(a\mid s)$", dòng 2 là chú thích "softmax tuyến tính (trường hợp riêng): $x(s,a)-\sum_b\pi_\theta(b\mid s)x(s,b)$".
- Dùng phần chữ vừa tiết kiệm cho dòng liên hệ thực tế: "AlphaGo cải thiện mạng chính sách bằng bước này qua các ván tự chơi."

### L09-4-05: mỗi điểm một lý do, công thức thành công thức hiển thị
Gợi ý chữ (≈40 âm tiết, cần đo):
1. "Rút hành động theo $\pi_\theta$ (`sample_action`), không `argmax`: lượt phải do $\pi_\theta$ sinh."
2. "Tham số giữ nguyên trong lượt; lợi tức tính sau khi hết lượt (`compute_returns`)."
3. "Thư viện hạ gradient, nên hạ mất mát thay thế (surrogate loss) dưới đây; giá trị của nó không đo chất lượng chính sách (`reinforce_loss`)."

Thêm công thức hiển thị: $L=-\sum_t\gamma^tG_t\log\pi_\theta(A_t\mid S_t)$, với $G_t$ là hằng, $-\nabla L=\widehat g$.

### L09-4-06 → L09-4-08 → L09-4-07 → L09-4-09: gom độ chệch, rồi tới phương sai và bước học
- **Đổi thứ tự.** Thứ tự mới đi theo khung định nghĩa → phi ví dụ → tính chất, và tạo một chuỗi lý do: phương sai lớn, nên bước học phải nhỏ, nên mới tới điều kiện hội tụ.
- **L09-4-06:**
  - Dòng đầu: "Lượt 1 và lượt 2 tại $\theta=0$ cho $(\tfrac12;-\tfrac12)$ và $(3;-3)$."
  - Công thức hiển thị thứ hai: $\tfrac12<\tfrac{414}{289}\approx1{,}43<3$, cho thấy trung bình nằm giữa hai lượt.
  - Giả thiết viết bằng chữ: "như định lý gradient chính sách; lượt do chính sách hiện tại sinh, tham số cố định trong lượt."
  - Chuyển phi ví dụ sang 4-08. Trang giảm từ 50 xuống khoảng 38, và ký hiệu nội dòng về 4.
- **L09-4-08**, tiêu đề "Hai ước lượng chệch: bỏ $\gamma^t$, dùng lượt cũ". Bảng ghi tọa độ đầu, kèm câu "tọa độ sau đối dấu":

  | Ước lượng | tại $\theta=0$ | tại $\theta=(\tfrac34;-\tfrac34)$, sau lượt 2 |
  |---|---|---|
  | $\widehat g$ trên lượt mới (bằng $\nabla J$) | $1{,}43$ | $-0{,}094$ |
  | bỏ $\gamma^t$ | $11$ | $8{,}86$ |
  | lượt cũ của $\theta=0$ | $1{,}43$ | $1{,}75$ |

  - Dòng "vì": "Bỏ $\gamma^t$ thì lần ghé muộn nặng như lần ghé sớm; Nóng, nơi hai hành động chênh nhau nhiều, bị đếm nặng hơn."
  - Thay công thức hiển thị $\tfrac{81}8$ bằng **hình H4**: trục $\Delta$ từ $-3$ đến $0{,}5$, đường $J$ mờ phía trên. Tại $\Delta=0$ và $\Delta=-\tfrac32$ có ba mũi tên chiều: đúng (đen), bỏ $\gamma^t$ (cam), lượt cũ (xám nét đứt). Hai vạch "đỉnh $-1{,}27$" và "dừng sai $-1{,}71$". Số lấy từ "Đọc thêm" và Tình huống 09.2.
  - Phép tính $\tfrac{81}8$ còn lại một dòng chữ.
  - Đo lại; trang có hình trần 40.
- **L09-4-07:**
  - Câu số liệu: "Tại $\theta=0$, độ lệch chuẩn mỗi tọa độ là $2{,}355$, gấp $1{,}6$ lần độ lớn $1{,}43$ của gradient; $27\%$ số lượt đẩy ngược gradient."
  - Hình: ghi xác suất cạnh mỗi mũi tên ($\tfrac1{128}$, $\tfrac1{16}$, $\tfrac18$); thêm vạch "đỉnh" tại $-1{,}27$ và vạch ngang "tham lam tốt nhất" tại $J=2$. Sinh viên sẽ thấy lượt hay gặp nhất lại vượt đỉnh.
- **L09-4-09** (ưu tiên 2: đóng bài toán 2):
  - Kết luận: "tới một điểm dừng ($\nabla J=0$), thường là cực đại địa phương; trên xe đua là đỉnh $\Delta\approx-1{,}27$, $J\approx2{,}29$."
  - Kết quả chạy: "Với $\alpha=\tfrac1{32}$ cố định, sau $1\,000$ lượt, $J$ trung bình đạt $2{,}24$: hơn $2$ của mọi chính sách tham lam, dưới đỉnh $2{,}29$."
  - Để vừa trần, nên dùng **hình H5**: đường học $J$ theo số lượt của sáu hạt giống, cùng hai vạch ngang $2$ và $2{,}29$. Dữ liệu chạy từ `train_reinforce` của ghi chú. Hình thay câu kết quả chạy. Trang thành trần 40, gồm "Giả thiết:", công thức, "Kết luận:" và câu chi phí "$O(Td)$ với $d$ tham số; mỗi lượt dùng một lần".
  - Thêm một vế trực giác ngắn cho Robbins–Monro: "tổng vô hạn để đi đủ xa, tổng bình phương hữu hạn để nhiễu tắt dần."

### L09-4-10 đến L09-4-13
- **L09-4-10:** dùng đúng bốn phương án của bảng §1.9, mỗi phương án một lý do cùng dạng: "tăng, vì không chệch" · "giảm" · "tăng, vì $\alpha$ nhỏ" · "gần như không đổi, vì gần đỉnh". Lời giải: "B. Chậm đã hay được chọn nên hàm điểm của chậm nhỏ; hai bước nhanh kéo $\Delta$ xa đỉnh. Không chệch chỉ nói về trung bình." Đo lại trần 40; nếu vượt, rút gọn câu hỏi thành "Tại $\Delta=-\tfrac32$, sau đỉnh, lượt kế lại là lượt 2: $J$ đổi thế nào."
- **L09-4-12:** đổi tiêu đề thành "Bài tập: tổng hợp trên xe đua".
- **L09-4-13:** hàng (c) thêm "$\theta$ đã qua đỉnh $\Delta\approx-1{,}27$, lượt này đẩy tiếp cùng chiều". Dòng cuối dùng lớp cuối của hình L09-4-07 (mũi tên từ $-\tfrac32$ tới $-4{,}45$, $J$ từ $2{,}28$ xuống $2{,}02$) thay cho câu lặp đáp án của L09-4-10.

---

## 6. Điểm trừ theo tiêu chí

- **Ý đồ của mạch:** L09-4-09 và L09-4-13 không đóng bài toán 2 (thiếu so với $2$ và $2{,}29$). Ý "không mô hình" không được nói thẳng ở L09-4-01.
- **Hiểu trực quan thuật toán:**
  - L09-4-02: thiếu đường từ $\Delta$ tới $p$ và $J$; "Trực quan." chỉ có một nửa.
  - L09-4-01: $\gamma^t$ chưa có nghĩa.
  - L09-4-05: lý do của việc giữ tham số và của mất mát thay thế chỉ có dạng mệnh lệnh.
- **Mạch dẫn dắt (lệch trình tự):**
  - Bước 8 thiếu điểm bất động trên ví dụ (L09-4-09).
  - Độ chệch bị L09-4-07 cắt đôi; chỗ chuyển 4-07 → 4-08 thiếu lý do.
  - L09-4-10 trùng câu (c) của L09-4-12, và L09-4-13 lặp đáp án của L09-4-10.
- **Trực quan hóa:** có hình vòng (4-01) và hình ba bước (4-07). Quá trình cập nhật (4-02, 4-04), điểm dừng sai (4-08) và hội tụ (4-09) vẫn chỉ có chữ hoặc bảng vector.
- **Liên kết ví dụ–toán:**
  - $J$ ở 4-02 và 4-04 không có đường tính.
  - $\widehat g_{\mathrm{nh}}$, $\widehat g_{\mathrm{ch}}$ chưa giải thích.
  - $\tfrac{414}{289}$ không có nguồn trên trang (4-06).
  - $(\tfrac34;-\tfrac34)$ ở 4-08 không được nhắc là $\theta$ sau lượt 2.
- **Cân bằng trực giác–chứng minh:** bỏ $\gamma^t$ không có lý do (4-08); điều kiện hội tụ không có trực giác (4-09); $\gamma^t$ trong công thức không có lý do (4-01).
- **Từ lý thuyết đến thuật toán:** dòng 2.4 và $\alpha$ cố định chưa gắn với điều kiện hội tụ; HÀM-ĐIỂM chỉ có dạng softmax (4-03).
- **Ngoài thang (sửa trong luật):**
  - tiêu đề L09-4-12 chưa đúng dạng "Bài tập: …";
  - L09-4-03, 4-04, 4-05, 4-06, 4-09 có thể vượt trần 4 ký hiệu nội dòng;
  - câu cụt ở 4-02, 4-04, 4-06.

---

## 7. Câu hỏi cho tác giả

1. **Nhãn "Phi ví dụ:".** Storyboard dùng nhãn này theo chốt C2, nhưng danh sách nhãn được phép của luật không có nó. Có đưa nhãn này vào danh sách không? Nếu không, viết thành câu: "Lượt do tham số cũ sinh là một phi ví dụ: …". Điểm này không tính vào điểm.
2. **Trần của trang "Cài đặt".** Để mỗi điểm cài đặt có lý do và có thêm điểm "không dùng lại lượt cũ", L09-4-05 cần khoảng 50 âm tiết. Trần 40 buộc phải chuyển một ý sang nhãn hình ở L09-4-01. Deck đã sát trần 72 trang, nên không tách được trang. Tác giả có cho trang "Cài đặt: …" dùng trần 50 như trang "Hội tụ: …" không? Phần này không tính vào điểm.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: L09-4-01 nay đã nói vì sao phải lấy mẫu, nhưng muốn thấy REINFORCE giải được bài toán 2 thì sinh viên phải tự nhớ $J\le2$ từ mạch 1, vì L09-4-09 không so $2{,}24$ với $2$ và $2{,}29$. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: các bước và lý do chính kể được nhờ chú giải $\psi$, hình vòng và cột đóng góp, nhưng đường từ $\Delta$ tới $J$ ở L09-4-02 và vai của $\gamma^t$ ở L09-4-01 vẫn chỉ có công thức. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: thứ tự mười bước đúng, nhưng thiếu điểm dừng trên ví dụ (L09-4-09), độ chệch bị cắt đôi (L09-4-06, L09-4-08), và L09-4-10 trùng bài tổng hợp. |
| Trực quan hóa | 8 | Mốc 8: hình vòng (L09-4-01) và hình ba bước (L09-4-07) mang ý chính, nhưng quá trình cập nhật (L09-4-02, L09-4-04), điểm dừng sai (L09-4-08) và hội tụ (L09-4-09) vẫn viết bằng chữ. |
| Liên kết ví dụ–toán | 8 | Mốc 8: dòng thay số và chạy tay đủ, nhưng $J$ không có đường tính (L09-4-02, L09-4-04), $\widehat g_{\mathrm{nh}}$, $\widehat g_{\mathrm{ch}}$ chưa giải thích và $\tfrac{414}{289}$ không có nguồn trên trang (L09-4-06). |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa mốc 7 và 8: tính không chệch có dòng "vì" và số, nhưng bỏ $\gamma^t$ (L09-4-08) và điều kiện hội tụ (L09-4-09) đều thiếu cả lý do lẫn trực giác. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: dòng 2.1 và 2.3 đã gắn với giả thiết của định lý, nhưng dòng 2.4, $\alpha$ cố định và HÀM-ĐIỂM chỉ có dạng softmax chưa gắn với tính chất hay điều kiện hội tụ (L09-4-03). |
