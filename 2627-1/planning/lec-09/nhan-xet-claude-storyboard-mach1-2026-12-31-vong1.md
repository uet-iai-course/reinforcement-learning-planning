# Nhận xét của Claude CLI (thay Codex): storyboard mạch 1 "Mở đầu", Bài 09 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-09/storyboard.md` tại `16a5b32` cộng thay đổi chưa commit; 14 trang (L09-1-01, L09-1-02, L09-1-11, L09-3-09, L09-1-05, L09-1-03, L09-1-04, L09-1-06, L09-1-07, L09-1-08, L09-1-09, L09-1-10, L09-1-12, L09-1-13).
- Điểm: Ý đồ của mạch 7,5; Hiểu trực quan thuật toán 7,0; Mạch dẫn dắt 7,5; Trực quan hóa 7,5; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 7,5; Từ lý thuyết đến thuật toán 7,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 1 "Mở đầu", Bài 09: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
Đã đọc đủ mạch 1, phần chung của storyboard và ghi chú §1. Dưới đây là báo cáo.

# Rà storyboard Bài 09, mạch 1 "Mở đầu"

## Kể lại như sinh viên

Phần này chỉ dựa vào mục "Mặt trang" và hình dự kiến của L09-1-01 đến L09-1-13.

### 1. Ý đồ của mạch

Ở Bài 08, DQN dùng phép cực đại trên các giá trị mạng báo, ở hai chỗ: khi tính mục tiêu và khi chọn hành động tham lam.

- **Chỗ thứ nhất:** trên xe đua, mục tiêu của $\tau_0$ lấy giá trị $\tfrac{15}{16}$ mà mạng mục tiêu báo cho "nhanh ở Nóng", trong khi giá trị đúng là $-10$. Trên CartPole, giá trị mạng báo là 108,5, vượt cả cận 100 của mọi lợi tức.
- **Chỗ thứ hai:** trên đặc trưng mức nóng, chính sách tham lam chỉ là "luôn chậm" ($J=2$) hay "luôn nhanh" ($J=-\tfrac23$). Hành động tham lam ở Nóng nhảy giữa 0 và 1. Một chính sách ngẫu nhiên trên cùng đặc trưng đạt $J\approx2{,}28$.

Từ đó bài đặt hai bài toán: (1) một mục tiêu không chệch lên; (2) học trực tiếp một chính sách khả vi. Mạch đi từ hai hiện tượng có số, qua hai ứng dụng, tới bảng hai bài toán và câu hỏi trung tâm.

Những chỗ sinh viên không tự kể được:
- **Vì sao chệch lên là có hại** (sai giá trị thì làm hỏng gì): không rút ra được từ trang chiếu (L09-1-05, L09-1-06, L09-1-07).
- **Vì sao hai mạng khác nhau ở Nóng:** mạng mục tiêu chép ở bước 2 và chưa học $\tau_3$. Không rút ra được từ trang chiếu (L09-1-05).
- **Vì sao bài toán 2 đòi chính sách "khả vi":** không rút ra được từ trang chiếu (L09-1-09, L09-1-12). Câu hỏi L09-1-11 chỉ cho thấy chính sách ngẫu nhiên tốt hơn, không cho thấy cần đạo hàm.
- **Mục tiêu $\tfrac{79}{32}$ có cao hơn mục tiêu đúng không:** không rút ra được từ trang chiếu (L09-1-05). Sinh viên nào tự tính $2+\tfrac12\cdot\tfrac52=\tfrac{13}4$ sẽ thấy mục tiêu còn thấp hơn mục tiêu đúng, rồi không hiểu "chệch lên" nằm ở đâu.

### 2. Phương pháp và thuật toán xuất hiện trong mạch

| Phương pháp | Ý tưởng (một câu) | Các bước bằng lời | Vì sao giải được vấn đề | Khác phương pháp trước |
|---|---|---|---|---|
| DQN (nhắc lại) | Hồi quy $Q_\theta$ về mục tiêu tính bằng mạng mục tiêu | Trang chỉ có mô hình $Q_\theta(o,a)=o\,\theta_a$ và công thức $y$. Các bước chọn, lưu, rút lô, đồng bộ không có (chấp nhận được, vì chỉ nhắc lại) | — | — |
| Chính sách tham lam | Chọn hành động có $Q$ lớn nhất | Hiệu $Q$ giữa nhanh và chậm bằng $o(s)\Delta$, nên chỉ dấu của $\Delta$ quyết định hành động, giống nhau ở cả hai trạng thái | — | — |
| DQN kép | "Tách chọn, đánh giá" (L09-1-04), "chỉ đổi dòng tính mục tiêu" (L09-1-07) | Mạng nào chọn, mạng nào đánh giá: không rút ra được từ trang chiếu (L09-1-04, L09-1-07). Hàng "trực tuyến" ở L09-1-05 đã cho sẵn đáp án ($\tfrac34>-\tfrac{129}{32}$, chọn chậm) nhưng không câu nào chỉ vào hàng đó | Không rút ra được từ trang chiếu (L09-1-07) | Chỉ đổi dòng mục tiêu |
| Q-learning kép | — | Chỉ có tên ở dòng mục tiêu 2. Không có trên sơ đồ neo: không rút ra được từ trang chiếu (L09-1-03, L09-1-04) | — | — |
| Gradient chính sách (AlphaGo) | Mạng cho phân phối trên nước đi, học qua tự chơi | "Gradient chính sách" làm gì (chỉnh $\theta$ theo hướng tăng $J$): không rút ra được từ trang chiếu (L09-1-10) | Không thấy nối "phân phối" với "đổi liên tục" và "lượt do chính nó sinh" (L09-1-10) | Không cần giá trị của từng nước để chọn: không rút ra được (L09-1-10) |
| REINFORCE | "Lấy mẫu lượt" (sơ đồ neo) | Không rút ra được từ trang chiếu (L09-1-04). Chấp nhận được ở mạch mở đầu | — | — |
| Chính sách ngẫu nhiên $p_{\mathrm M}=\tfrac14$, $p_{\mathrm N}=\tfrac1{10}$ | Trộn hai hành động cho $J>2$ | Vì sao nó dùng "cùng đặc trưng" như chính sách tham lam: không rút ra được từ trang chiếu (L09-1-11) | Lời giải đúng đáp án nhưng lý do cho phương án A lệch (xem L09-1-11 ở dưới) | — |

### 3. Công thức chính

- **$y=R+\gamma(1-Z)\max_{a'}Q_{\theta^-}(O',a')$ (L09-1-05).**
  - $R$ là phần thưởng của bước; $\gamma$ chiết khấu phần bootstrap; $(1-Z)$ tắt phần bootstrap khi lượt kết thúc; số hạng cực đại lấy giá trị lớn nhất mà mạng mục tiêu báo ở quan sát kế.
  - $y$ dùng để làm gì (giá trị mà $Q_\theta(O,A)$ được kéo về): không rút ra được từ trang chiếu. Chú giải chỉ có $Z$ và $O'$.
  - Dòng thay số bỏ qua $(1-Z)$: không thấy $Z=0$ ở $\tau_0$.
  - $q_*$ ("giá trị đúng") không được gọi tên trên trang.
- **$G_0<\sum_k0{,}99^k=100<108{,}5$ (L09-1-06):** kể lại được từng số hạng. Kết luận "108,5 không là giá trị của chính sách nào" sinh viên phải tự suy.
- **$Q_\theta(s,\mathrm{nh})-Q_\theta(s,\mathrm{ch})=o(s)\Delta$ (L09-1-08):** kể lại được.
- **Hàng "luôn nhanh" $\tfrac34J=2-\tfrac14\cdot10$ (L09-1-08):** số $\tfrac34$ và $\tfrac14\cdot10$ từ đâu ra: không rút ra được từ trang chiếu. Hàng $\pi_*$ có $J=\tfrac72$ nhưng $\pi_*$ là gì và vì sao nó không là tham lam: không rút ra được từ trang chiếu.
- **$\mathbf q_\theta(2)$ (L09-1-09):** ký hiệu không được giải thích, chỉ đoán được nhờ các số trùng với L09-1-05.
- **Hệ $9v(\mathrm M)=20+v(\mathrm N)$, $31v(\mathrm N)=9v(\mathrm M)-4$ (L09-1-11):** không có đường tính, không rút ra được từ trang chiếu.
- **$J(\theta)=\mathbb E_{\pi_\theta}[G_0]$ và $\pi_\theta$ (L09-1-12):** công thức không có trên mặt trang, $\pi_\theta$ không được giải thích. Không rút ra được từ trang chiếu.

---

## Kiểm trình tự NT-RL-14 cho cả bài (mười bước)

| Bước | Bài toán 1 / DQN kép / Q-learning kép | Bài toán 2 / REINFORCE | Nhận xét |
|---|---|---|---|
| 1. Bài toán | L09-1-05 (hiện tượng); đầu vào–đầu ra ở L09-1-12 | L09-1-08 (hiện tượng); đầu vào–đầu ra ở L09-1-12 | **Lệch:** phát biểu bài toán chỉ có ở L09-1-12, sau cả ví dụ và ứng dụng của hai bài toán. Các trang gắn nhãn `bai-toan` thực chất là hiện tượng |
| 2. Ví dụ | L09-1-06 CartPole | L09-1-09 | Được. L09-1-09 có một câu sai (xem dưới) |
| 3. Ứng dụng có nguồn | L09-1-07 | L09-1-10 | Thứ tự đúng, nhưng **nguồn chỉ ở ghi chú diễn giả**, mà người chấm không đọc phần này |
| 4. Tính chất | L09-2-01–2-06 | L09-3-01–3-13 | Được |
| 5. Ý tưởng + cập nhật tính tay | L09-2-07–2-09 | L09-4-01, 4-02 | Được |
| 6. Listing + chạy tay ngay sau | L09-2-10 → 2-11 | L09-4-03 → 4-04 | Được |
| 7. Cài đặt | L09-2-12 | L09-4-05 | Được |
| 8. Đánh giá | L09-2-13 (chi phí, Atari); **phạm vi ở L09-2-17** | L09-4-06–4-09 | **Lệch ở mạch 2:** ý "không bảo đảm hết chệch lên vì $\theta^-$ là bản sao trễ" đứng sau vòng Q-learning kép, nên phần đánh giá của thuật toán chính bị cải tiến cắt làm đôi |
| 9. Cải tiến | Q-learning kép L09-2-14–2-16 (vòng rút gọn) | Không có, đúng ranh giới Bài 10 | Mạch 2: cải tiến xuất phát từ giới hạn của Q-learning một bảng, không từ giới hạn của DQN kép (xem dưới) |
| 10. Câu hỏi, bài tập | L09-2-18, 2-19 | L09-3-14/15, L09-4-10/11; tổng hợp L09-4-12/13 ở cuối mạch nội dung cuối | Được |

Hai chỗ lệch ngoài mạch 1 (bước 8 và 9, đều ở mạch 2) có chung một cách sửa: đưa ý phạm vi "bản sao trễ, không độc lập, nên không bảo đảm hết chệch lên" về cuối L09-2-13, rồi mở L09-2-14 bằng chính giới hạn đó ("bản thứ hai học riêng"). Khi đó cải tiến sinh ra từ giới hạn của thuật toán chính, đúng ghi chú §2.5. Hai chỗ này được ghi nhận ở đây, còn điểm sẽ chấm ở bản rà mạch 2.

Phần chung (mục 1.5) đánh số bước khác NT-RL-14: "9" là "giới hạn của công cụ trước" và đứng trước bước 5. Nên đổi nhãn cho khớp mười bước.

---

## Kiểm yêu cầu chung và ranh giới

- **Bìa (L09-1-01):** khoảng 20 âm tiết, trong trần 22, không có câu luận điểm. Đạt. Người viết cần kiểm `h1` vừa một dòng ở cỡ chữ của khuôn.
- **"Câu hỏi trung tâm:" (L09-1-13):** nhãn này không có trong danh sách được phép, và phần chung mục 1.1 ghi "Câu hỏi:". Trang còn thừa câu "Hai bài toán chung một nguồn.", trái NT11 (trang chỉ có một hộp). Cả hai sửa được trong luật.
- **Câu cụt:** "Lượt 1, lượt 2:" (L09-1-02); "So $J$ với 2." (L09-1-11); "Phép cực đại góp một phần của 8,5." (L09-1-06).
- **Tên chưa giải thích ở lần dùng đầu trên trang nội dung:**
  - CartPole (L09-1-06);
  - Atari (L09-1-07);
  - "gradient chính sách" (L09-1-10);
  - $q_*$ (L09-1-05);
  - $\pi_*$ (L09-1-08);
  - $\mathbf q_\theta$ (L09-1-09);
  - $\pi_\theta$ (L09-1-12).
- **Giới hạn "chỉ chọn được chính sách tất định":** chữ "tất định" không có trên trang nào. L09-1-08 chỉ nói "luôn chậm hay luôn nhanh".
- **Giả thiết của REINFORCE:** L09-1-12 viết "lượt do chính sách $\pi_\theta$ sinh". Nên thêm "hiện tại" để gieo sẵn giả thiết mà mạch 4 cần.
- **Ranh giới với Bài 08 và Bài 10:** mạch 1 không định nghĩa lại khái niệm nào của Bài 08 và không nêu đường cơ sở, TRPO, PPO. Đạt.
- **"Trường hợp riêng" và khung khái niệm:** đều thuộc mạch 2 và 3. Mạch 1 không có khái niệm mới nên không cần.

---

## Góp ý theo trang (ưu tiên từ trên xuống)

### 1. L09-1-09: câu sai trên mặt trang

"Ba bước DQN của Bài 08 đổi $\theta$ một chút mỗi bước" sai ở bước 3→4: $\theta_{\mathrm{nh}}$ đi từ $\tfrac{15}{32}$ xuống $-\tfrac{129}{64}$, giảm khoảng 2,48. Còn $\Delta$ đi $0\to\tfrac3{32}\to-\tfrac{153}{64}$. Ý "đổi ít, hành động đổi hẳn" chỉ đúng ở bước 2→3.

- **Sửa câu nối:** "Hành động tham lam ở Nóng chỉ theo dấu của $\Delta$."
- **Thêm hình `tham-lam-theo-delta.svg`** (rộng khoảng 760 px), thay cho câu cuối.
  - Hai ô xếp chồng, chung trục $\Delta$ từ −2,5 đến 0,5.
  - Ô trên: xác suất chọn nhanh ở Nóng là bậc thang, 0 khi $\Delta<0$ và 1 khi $\Delta>0$; điểm rỗng tại 0 ghi "đồng hạng". Ba chấm đánh số $t=2$ ($\Delta=0$), $t=3$ ($\tfrac3{32}$), $t=4$ ($-\tfrac{153}{64}$). Ngoặc nhỏ giữa $t=2$ và $t=3$ ghi "$\Delta$ đổi $\tfrac3{32}$".
  - Ô dưới: $J$ của chính sách tham lam là bậc thang, 2 khi $\Delta<0$ ("luôn chậm") và $-\tfrac23$ khi $\Delta>0$ ("luôn nhanh"). Vạch ngang nét đứt ở $\tfrac72$ ghi "$\pi_*$, ngoài lớp".
  - Nhãn đều ≤ 5 âm tiết. Hình này gánh luôn ý "khả vi": $J$ chỉ nhận hai giá trị nên không có hướng để chỉnh $\theta$ dần dần. Ghi chú đã có ý "xác suất đổi liên tục theo $\theta$" ở đoạn sau Ví dụ 09.3. Nếu muốn ghi lời "đạo hàm bằng 0" trên trang thì phải thêm câu đó vào ghi chú §1.2 trước (NT3).
- **Giải thích $\mathbf q_\theta(2)$** ngay ở tiêu đề cột bảng: "giá trị (chậm; nhanh) ở Nóng".

### 2. L09-1-05: hình thay bảng, chỉ vào cơ chế chệch, nêu lý do hai mạng khác nhau

- **Hình `nong-hai-mang.svg`** (thay bảng).
  - Hai cụm cột tại Nóng, một cụm cho chậm, một cụm cho nhanh. Mỗi cụm ba cột: mạng trực tuyến (lục #00796B, viền liền), mạng mục tiêu (tím #7B5EA7, gạch chéo), $q_*$ (chỉ viền xám).
  - Giá trị: chậm $\tfrac34$, $\tfrac34$, $\tfrac52$; nhanh $-\tfrac{129}{32}$, $\tfrac{15}{16}$, $-10$. Trục tung từ −10 đến 3.
  - Mũi tên "cực đại chọn" chỉ vào cột $\tfrac{15}{16}$. Ngoặc giữa $\tfrac{15}{16}$ và $-10$ ghi "sai số $+\tfrac{175}{16}$".
  - Màu không là kênh duy nhất, vì mỗi loại cột có kiểu nét riêng.
- **Câu nối:** "Mạng mục tiêu chép $\theta$ ở bước 2, trước khi học $\tau_3$." Câu này trả lời vì sao hai mạng khác nhau.
- **Chú giải:** thêm "$y$: mục tiêu mà $Q_\theta(O,A)$ được kéo về · $q_*$: giá trị đúng".
- **Dòng thay số:** viết $\tA2+\tB{\tfrac12}(1-0)\max(\dots)$ để số hạng $(1-Z)$ có nghĩa.
- **Câu cuối:** "Cực đại chọn đúng hành động có sai số dương lớn nhất." Đây là cơ chế mà mạch 2 định nghĩa.
- **Mật độ:** bỏ bảng giảm được khoảng 8 âm tiết (chữ trong ô), đủ bù chú giải dài thêm. Người viết đo lại bằng `deck_lint.py`.

### 3. Trình tự bài toán → ví dụ → ứng dụng (L09-1-12, L09-1-05, L09-1-08)

Đưa L09-1-12 lên ngay sau L09-1-04. Khi đó L09-1-05, L09-1-06, L09-1-08, L09-1-09 thành ví dụ của bài toán đã phát biểu, còn L09-1-07, L09-1-10 là ứng dụng. Số trang không đổi. L09-1-13 vẫn đứng sau các hiện tượng (TB33).

- **Câu nối mới cho L09-1-12:** "Bài 08 để lại hai giới hạn của phép cực đại trên giá trị ước lượng."
- **Ô bài toán 2:**
  - thêm hiển thị $J(\theta)=\mathbb E_{\pi_\theta}[G_0]$ (không tính âm tiết);
  - chú giải "$\pi_\theta(a\mid s)$: xác suất chọn $a$ ở $s$, tham số $\theta$";
  - ghi "lượt do $\pi_\theta$ hiện tại sinh";
  - ghi "lớp chính sách có xác suất đổi liên tục, khả vi theo $\theta$".
- **Câu "DQN kép vẫn chọn hành động bằng phép cực đại…"** chuyển thành câu nối của L09-1-08: "Sửa mục tiêu chưa đủ: hành động vẫn chọn bằng phép cực đại."
- **Mật độ:** trang đang 79/80. Bỏ câu đó đi thì có chỗ cho chú giải $\pi_\theta$.

### 4. L09-1-08: giải thích $\pi_*$, tất định, đường tính của "luôn nhanh"

- Thay câu "Vì $o(s)>0$…" bằng: "Vì $o(s)>0$, chính sách tham lam là tất định và giống nhau ở hai trạng thái: luôn chậm hay luôn nhanh."
- Hàng "luôn nhanh": viết $J=\tA2+\tB{\tfrac12}\bigl(\tfrac12J+\tfrac12\cdot(\tA{-10})\bigr)\Rightarrow J=-\tfrac23$. Nên đặt thành công thức hiển thị thứ hai để không tính âm tiết.
- Hàng $\pi_*$: "nhanh ở Mát, chậm ở Nóng: cần $\Delta>0$ và $2\Delta<0$". Ghi chú đã có lý do này (câu hỏi tự kiểm tra 2, §1.4).
- Nếu chọn hình ở mục 1, có thể bỏ hẳn bảng $J$ khỏi L09-1-08 vì ô dưới của hình đã mang các giá trị đó.

### 5. L09-1-11: đường tính, lý do "cùng đặc trưng", lời giải đúng chỗ

- **Thêm vào hộp:** "tỉ lệ nhanh : chậm là 1 : 3 ở Mát, 1 : 9 = (1 : 3)² ở Nóng, theo mức nóng $o$". Sinh viên tự kiểm được cùng đặc trưng mà chưa cần $\Lambda$, vì xác suất $\tfrac14$ ứng với tỉ lệ 1 : 3 và $\tfrac1{10}$ ứng với 1 : 9.
- **Thay dòng hệ rút gọn** (hiện dần 1) bằng hệ Bellman gốc, để có đường tính:
  $v(\mathrm M)=\tfrac34\bigl(1+\tfrac12v(\mathrm M)\bigr)+\tfrac14\bigl(2+\tfrac14v(\mathrm M)+\tfrac14v(\mathrm N)\bigr)$, rồi $v(\mathrm N)=\tfrac8{15}$, $J=\tfrac{308}{135}$.
  Phương trình của Nóng giữ ở dạng rút gọn.
- **"Lời giải:"** "C. Trên lớp bị giới hạn này, chính sách ngẫu nhiên tốt hơn mọi chính sách tất định." Câu "A sai: lớp tham lam không chứa $\pi_*$" không giải thích vì sao $J$ không nhỏ hơn 2. Lý do của các phương án sai để ở ghi chú diễn giả.
- **Hình `j-policies-line.svg`:** bỏ ngoặc "từ $-\tfrac23$ đến 2 ghi các chính sách tham lam", vì ngoặc gợi cả một khoảng giá trị trong khi lớp tham lam chỉ có hai điểm. Vẽ hai điểm tham lam cùng hình vuông ghi "tham lam", điểm ngẫu nhiên hình tròn tô, $\pi_*$ hình thoi rỗng ghi "ngoài lớp".
- **"So $J$ với 2"** → "So sánh $J$ với $J=2$ của luôn chậm."

### 6. L09-1-07 và L09-1-10: nguồn và kết quả trên mặt trang, nêu cái hại, hình cho AlphaGo

- **L09-1-07.**
  - Bỏ câu "Cách sửa mục tiêu đã chạy trên Atari." vì nó cụt.
  - Viết: "DQN kép (Double DQN) chỉ đổi dòng tính mục tiêu của DQN (van Hasselt và cộng sự, 2016)."
  - Thêm câu: "Ở trò Atari Asterix, giá trị DQN báo tăng vọt đúng lúc điểm giảm." Ghi chú Nhận xét 09.9 có ý này. Đây là chỗ duy nhất trên mặt trang cho thấy chệch lên làm hỏng chính sách.
  - Câu 49 trò rút còn: "Thí nghiệm chạy 49 trò, giữ siêu tham số của DQN."
  - Nhắm ≤ 40 âm tiết. Số liệu trung vị để ở L09-2-13.
- **L09-1-10.**
  - Câu nối: "Gradient chính sách chỉnh $\theta$ theo hướng làm lợi tức kỳ vọng tăng."
  - **Hình `alphago-hai-giai-doan.svg`:** "ván chuyên gia" → hộp "mạng học có giám sát" → mũi tên "khởi tạo" → hộp "mạng học tăng cường" có vòng lặp "tự chơi". Trong hộp sau có biểu đồ cột nhỏ "phân phối nước đi". Mũi tên đấu từ mạng học tăng cường sang mạng học có giám sát ghi "thắng hơn 80 %".
  - Dòng nguồn: "Sutton và Barto (2018), tr. 444–446". Ghi chú dẫn nguồn này; nếu muốn ghi Silver và cộng sự 2016 thì thêm vào ghi chú trước.
  - Câu "Nó thắng hơn 80 % số ván trước mạng học từ ván chuyên gia" sửa thành "… trước chính mạng học có giám sát đã dùng để khởi tạo nó". Có chữ "khởi tạo" thì phép so sánh mới có nghĩa.
  - Một dòng nối với bài toán 2: "Phân phối trên nước đi đổi liên tục theo tham số; dữ liệu là ván do chính mạng sinh."

### 7. L09-1-06: CartPole

- **Câu nối mới:** "Một mẫu chưa cho chiều chệch; trên CartPole, giá trị báo vượt mọi lợi tức." Câu này lấp chỗ hở $\tfrac{79}{32}<\tfrac{13}4$ của L09-1-05, và không phải đưa $\tfrac{13}4$ lên trang.
- **Giải thích tên:** "CartPole (giữ một cột đứng trên xe đẩy): thưởng 1 mỗi bước cột còn đứng".
- **Câu cuối:** "Không chính sách nào có giá trị 108,5. Phép cực đại là một nguồn của phần vượt; sai số xấp xỉ của mạng là nguồn khác."
- **Mật độ:** tách nhãn hình như mục "Hình cần vẽ" đã ghi. Người viết đo lại.

### 8. Các trang khung

- **L09-1-02.** "Lượt 1, lượt 2:" → "Hai lượt của Bài 05, dùng lại trong cả bài:". Dòng "Nhắc lại:" viết thành câu: "Nhắc lại: xe đua có ba trạng thái và hai hành động; nhãn cạnh ghi hành động · xác suất · phần thưởng; $\gamma=\tfrac12$."
- **L09-1-03.** Dòng 2 nên là "Tính mục tiêu DQN kép, nêu vì sao nó không bảo đảm hết chệch lên." Ý phạm vi của DQN kép (mục tiêu 7 của ghi chú) đang mất khi gộp năm dòng. "Chạy tay Q-learning kép" có thể gộp vào cuối dòng nếu còn chỗ.
- **L09-1-04.** Trên sơ đồ neo, ghi số mạch cạnh mỗi khối ("Mạch 2" … "Mạch 5") để hình làm luôn mục lục. Thêm khối "Q-learning kép: hai bảng" nét đứt dưới DQN kép, để chuỗi bài toán → thuật toán chính → cải tiến hiện đủ và khớp sơ đồ của Tổng kết (TB32).
- **L09-1-13.** Bỏ câu "Hai bài toán chung một nguồn." Đổi nhãn hộp thành "Câu hỏi:".

---

## Điểm trừ theo tiêu chí

| Mã trang | Tiêu chí | Điểm trừ | Cách sửa |
|---|---|---|---|
| L09-1-12 (cùng L09-1-05, L09-1-08) | Mạch dẫn dắt | Phát biểu bài toán đứng sau ví dụ và ứng dụng, lệch NT-RL-14 bước 1 | Mục 3 |
| L09-1-09 | Mạch dẫn dắt | Câu "đổi $\theta$ một chút mỗi bước" sai ở bước 3→4 | Mục 1 |
| L09-2-13 / L09-2-17 | Mạch dẫn dắt | Phạm vi của DQN kép bị cải tiến cắt đôi; cải tiến không mở từ giới hạn của thuật toán chính (ghi nhận cho mạch 2) | Phần kiểm trình tự |
| L09-1-13 | Mạch dẫn dắt | Nhãn ngoài danh sách được phép; câu thừa ngoài hộp | Mục 8 |
| L09-1-05, L09-1-06, L09-1-07 | Ý đồ của mạch | Không thấy vì sao chệch lên có hại; không thấy vì sao hai mạng khác nhau | Mục 2, 6 |
| L09-1-09, L09-1-12 | Ý đồ của mạch; Từ lý thuyết đến thuật toán | "Khả vi" và "lượt do $\pi_\theta$ hiện tại sinh" chưa có lý do hay chưa có trên trang | Mục 1, 3 |
| L09-1-04, L09-1-07, L09-1-10 | Hiểu trực quan thuật toán | DQN kép: không biết mạng nào chọn, mạng nào đánh giá. Gradient chính sách: không biết làm gì | Mục 2 (hàng trực tuyến), 6, 8 |
| L09-1-08, L09-1-11 | Liên kết ví dụ–toán | $J$ của "luôn nhanh" và hệ Bellman không có đường tính | Mục 4, 5 |
| L09-1-05 | Liên kết ví dụ–toán | $(1-Z)$, $y$, $q_*$ chưa có nghĩa trên trang | Mục 2 |
| L09-1-08 | Cân bằng trực giác–chứng minh | "$\pi_*$ không là tham lam" thiếu lý do | Mục 4 |
| L09-1-11 | Cân bằng trực giác–chứng minh | "Cùng đặc trưng" không kiểm được; lời giải giải thích lệch đáp án | Mục 5 |
| L09-1-05, L09-1-08, L09-1-09, L09-1-10 | Trực quan hóa | Cơ chế cực đại, cách tham lam đổi theo $\Delta$ và quy trình AlphaGo đều viết bằng bảng hay chữ | Hình ở mục 1, 2, 6 |
| L09-1-11 | Trực quan hóa | Ngoặc trên trục $J$ gợi một khoảng giá trị | Mục 5 |
| L09-1-02, L09-1-06, L09-1-07, L09-1-10, L09-1-12 | Mạch dẫn dắt (câu đủ nghĩa, tên ở lần dùng đầu) | Câu cụt; CartPole, Atari, gradient chính sách, $\pi_\theta$ chưa giải thích | Mục 3, 6, 7, 8 |
| L09-1-07, L09-1-10 | Ý đồ của mạch | Nguồn của ứng dụng không có trên mặt trang | Mục 6 |

## Câu hỏi cho tác giả

1. **Tên trên trang Mục tiêu và Nội dung (L09-1-03, L09-1-04).** Softmax, hàm điểm, REINFORCE, Q-learning kép, gradient chính sách xuất hiện ở đây trước khi được giải thích. Khung mở đầu (NT-RL-14) đặt hai trang này trước mọi trang nội dung, nên không thể vừa giữ khung vừa giải thích mọi tên ở lần dùng đầu mà không quá trần. Hai trang này có được miễn yêu cầu "mọi tên được giải thích ở lần dùng đầu" không? Các nhãn của sơ đồ neo đã đóng vai chú giải ngắn.
2. **Cấu trúc mạch so với NT-RL-14.** Luật ghi "mỗi bài toán một mạch tính chất + thuật toán chính, tiếp theo một mạch cải tiến". Bài 09 làm khác:
   - bài toán 1 gộp cải tiến (Q-learning kép) vào mạch 2;
   - bài toán 2 tách tính chất (mạch 3) khỏi thuật toán chính (mạch 4) và không có mạch cải tiến, vì cải tiến tự nhiên là đường cơ sở, thuộc Bài 10.

   Muốn sửa cho đúng chữ của luật thì phải đưa đường cơ sở vào Bài 09, trái ranh giới. Xin tác giả xác nhận cách chia năm mạch này. Ở đây không trừ điểm.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 7,5 | Mốc 7, cộng 0,5: thấy vì sao cần bài toán 2 (L09-1-11), nhưng cái hại của chệch lên, lý do hai mạng khác nhau và lý do "khả vi" phải lấy từ ngoài trang (L09-1-05, L09-1-07, L09-1-12) |
| Hiểu trực quan thuật toán | 7 | Mốc 7: chính sách tham lam kể lại được, nhưng DQN kép và gradient chính sách chỉ có nhãn, không nói được chúng làm gì và vì sao giải được bài toán (L09-1-04, L09-1-07, L09-1-10) |
| Mạch dẫn dắt | 7,5 | Mốc 7, cộng 0,5: các trang nối nhau bằng câu nối, nhưng bài toán phát biểu sau ví dụ và ứng dụng (L09-1-12), L09-1-09 có câu sai, L09-1-13 có nhãn và câu thừa |
| Trực quan hóa | 7,5 | Mốc 7, cộng 0,5: hình xe đua, trục số CartPole và sơ đồ neo mang ý, nhưng cơ chế cực đại và cách tham lam đổi theo $\Delta$ nằm trong bảng, AlphaGo chỉ có chữ (L09-1-05, L09-1-09, L09-1-10) |
| Liên kết ví dụ–toán | 7,5 | Mốc 7, cộng 0,5: L09-1-05 có dòng thay số, nhưng $(1-Z)$, $y$, $q_*$ chưa có nghĩa, và $J$ ở L09-1-08, L09-1-11 không có đường tính |
| Cân bằng trực giác–chứng minh | 7,5 | Mốc 7, cộng 0,5: lớp tham lam có lý do $o(s)>0$, nhưng "$\pi_*$ không là tham lam" và "cùng đặc trưng" thiếu lý do (L09-1-08, L09-1-11) |
| Từ lý thuyết đến thuật toán | 7,5 | Mốc 7, cộng 0,5: hàng "trực tuyến" và chính sách ngẫu nhiên báo trước DQN kép và softmax, nhưng không câu nào chỉ ra, và giả thiết "lượt do $\pi_\theta$ hiện tại sinh" chưa có trên trang (L09-1-05, L09-1-12) |
