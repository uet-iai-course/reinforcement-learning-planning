# Nhận xét của Claude CLI (thay Codex): storyboard mạch 5 "Tổng kết", Bài 09 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-09/storyboard.md` tại `16a5b32` cộng thay đổi chưa commit; 8 trang (L09-5-00, L09-5-01, L09-5-02, L09-5-03, L09-1-04, L09-5-04, L09-5-05, L09-5-06).
- Điểm: Ý đồ của mạch 7,5; Trả lời câu hỏi trung tâm 7,0; Mạch dẫn dắt 7,0; Bảng phương pháp và giới hạn 7,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 7,0; Câu hỏi tự kiểm tra 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem storyboard của mạch 5 "Tổng kết", Bài 09: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L09-5-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Rà storyboard mạch 5 "Tổng kết", Bài 09: DQN kép và gradient chính sách

Tôi đã đọc `storyboard-mach.md` (L09-5-00 đến L09-5-06), `storyboard-chung.md` (bảng ánh xạ NT-RL-14, sơ đồ neo) và các mục 1–4 cùng phần "Tóm tắt chương" của `ghi-chu.md`. Storyboard chi tiết của mạch 1–4 không có trong thư mục, nên phần kiểm trình tự cả bài dựa vào bảng ánh xạ ở `storyboard-chung.md` §1.5.

---

## Kể lại như sinh viên

*Tôi chỉ đọc mục "Mặt trang" của L09-5-00 đến 5-06 và hình neo `anchor-max-deck.svg` theo mô tả: khối "phép cực đại trên ước lượng"; nhánh trái "mục tiêu chệch lên" → "DQN kép: tách chọn, đánh giá"; nhánh phải "chính sách đổi đột ngột" → "chính sách tham số hóa" → "định lý gradient chính sách" → "REINFORCE: lấy mẫu lượt"; hai nhánh gặp ở "Tổng kết".*

### 1. Ý đồ của phần này

Bài này xử lý hai rắc rối có chung một gốc: phép cực đại lấy trên các giá trị ước lượng. Ở mục tiêu học, phép cực đại làm mục tiêu chệch lên. Ở bước chọn hành động, nó làm chính sách đổi hành động đột ngột (hộp câu hỏi ở 5-03, hình neo). Mạch tổng kết xếp các kết quả cạnh giả thiết của chúng (5-01), so ba thuật toán (5-02), trả lời câu hỏi trung tâm (5-03), rồi cho câu hỏi tự kiểm tra và bài tập.

Còn hai chỗ tôi không kể được:
- Vì sao mục tiêu chệch lên là có hại, ví dụ độ chệch lan qua bootstrap: **không rút ra được từ trang chiếu (L09-5-03, L09-5-01)**.
- Vì sao "đổi đột ngột" là vấn đề, và việc chính sách tham lam chỉ chọn được chính sách tất định, nên bỏ lỡ chính sách ngẫu nhiên tốt hơn: **không rút ra được từ trang chiếu (L09-5-03)**. Cả mạch không có chữ "tất định" hay "ngẫu nhiên".

### 2. Từng phương pháp

**Ước lượng kép.**
- *Ý tưởng:* một bản ước lượng chọn hành động, một bản khác báo giá trị của hành động đó (5-00, 5-03).
- *Các bước:* bản thứ nhất chọn hành động $a^*$, bản thứ hai cho giá trị $\widehat Q^B_{a^*}$. Bản nào chọn, và $a^*$ là hành động của bản nào: **không rút ra được từ trang chiếu (L09-5-01**: $a^*$ và $\widehat Q^B$ không có chú giải).
- *Vì sao giải được:* trang chỉ cho điều kiện ("hai bản độc lập"), không cho lý do. Lý do là nhiễu của bản chọn không đi vào giá trị được báo: **không rút ra được (L09-5-01, L09-5-03)**.
- *Khác phép cực đại:* phép cực đại dùng một bản cho cả hai việc. Tôi đoán được điều này từ cụm "tách chọn khỏi đánh giá".

**DQN kép.**
- *Ý tưởng:* "đổi một dòng của DQN" (5-00). Đổi dòng nào thì **không rút ra được (L09-5-00)**.
- *Các bước:* lấy một lô từ bộ nhớ phát lại, tính mục tiêu bằng phần thưởng cộng giá trị mạng mục tiêu cho $a^*$ (nhân chiết khấu và mặt nạ), đi một bước gradient về mục tiêu đó, dừng sau $T_{\mathrm{env}}$ bước (5-02). Mạng nào chọn $a^*$ thì **không rút ra được (L09-5-02)**. Tôi đoán là mạng trực tuyến.
- *Vì sao giải được:* 5-01 cho biết mục tiêu DQN kép không vượt mục tiêu DQN. 5-03 nói "không chệch lên khi hai bản độc lập", nên tôi dễ kết luận nhầm rằng DQN kép không chệch lên. Câu 1 của 5-04 hỏi vì sao DQN kép "không có bảo đảm", nhưng lý do (mạng mục tiêu là bản sao trễ của mạng trực tuyến nên hai bản không độc lập) **không rút ra được từ trang chiếu (L09-5-02, L09-5-03)**.
- *Khác DQN:* chỉ khác ở dòng tính mục tiêu.

**Q-learning kép.**
- *Ý tưởng và các bước (5-02):* với mỗi chuyển, tung đồng xu chọn một bảng; bảng đó chọn hành động ở trạng thái kế, bảng kia đánh giá. Bảng nào được cập nhật thì tôi phải đoán.
- *Khác DQN kép:* bản thứ hai là một bảng học riêng, không phải bản sao trễ. Điều này **không rút ra được (L09-5-02)**.
- *Bảo đảm và giới hạn:* hội tụ ở dạng bảng, có thể chệch xuống, gấp đôi bộ nhớ. **Không rút ra được (L09-5-02**: dòng "Giới hạn" không nhắc Q-learning kép).

**Chính sách tham số hóa và định lý gradient chính sách.**
- *Ý tưởng:* học trực tiếp $\pi_\theta$ khả vi (5-03). Gradient của mục tiêu là một kỳ vọng trên lượt (5-00, 5-01).
- *Vì sao bỏ được "đổi đột ngột":* xác suất đổi liên tục theo $\theta$ và có cả chính sách ngẫu nhiên. **Không rút ra được (L09-5-03)**.
- *Vì sao không cần mô hình:* trang chỉ ghi giả thiết "động lực không chứa $\theta$", không nói hệ quả là không cần biết $p$.

**REINFORCE.**
- *Ý tưởng:* sau mỗi lượt do chính sách hiện tại sinh, đi một bước theo tổng $\gamma^tG_t\psi_t$ (5-02).
- *Các bước bằng lời:* chạy một lượt, tính lợi tức từng bước, nhân hàm điểm, cộng lại, bước lên. Ở 5-02 chỉ có công thức. $\psi_t$ là gì: câu 2 của 5-04 gọi nó là "hàm điểm", nhưng hàm điểm đo gì thì **không rút ra được (L09-5-01, L09-5-02)**.
- *Vì sao giải được:* ước lượng không chệch khi lượt do $\pi_\theta$ hiện tại sinh (5-01, hàng 5); phương sai lớn (5-03). Vì sao phương sai lớn thì không có trên trang.
- *Khác DQN kép:* dùng một lượt mới thay cho lô từ bộ nhớ phát lại (5-02, cột "Dữ liệu dùng"). Đây là phép so sánh rõ nhất của mạch.

### 3. Các công thức chính

- $\mathbb E[\max_a\widehat Q_a]\ge\max_a q_a$ (5-01). Vế trái là trung bình của giá trị lớn nhất trong các ước lượng, vế phải là giá trị đúng lớn nhất, nên phép cực đại báo cao. Trong mạch 5 không chỗ nào nói $\widehat Q_a$ là ước lượng và $q_a$ là giá trị đúng; tôi đoán theo dấu mũ. Điều kiện để dấu bằng xảy ra (một hành động tốt nhất luôn thắng) không có.
- $\mathbb E[\widehat Q^B_{a^*}]\le\max_a q_a$ (5-01): **không rút ra được** $a^*$ và $\widehat Q^B$ đo gì (L09-5-01).
- $Q_{\theta^-}(O',a^*)\le\max_{a'}Q_{\theta^-}(O',a')$ (5-01): mạng mục tiêu đánh giá $a^*$ không cao hơn giá trị lớn nhất của chính nó. Tôi hiểu được nếu biết $a^*$; $O'$ không có chú giải.
- $\nabla J=\mathbb E[\sum_t\gamma^tG_t\psi_t]$ (5-01): $\gamma^t$ là chiết khấu theo bước. $J$, $G_t$, $\psi_t$ đo gì: **không rút ra được (L09-5-01)**.
- $y=R+\gamma(1-Z)Q_{\theta^-}(O',a^*)$ (5-02): $R$ là phần thưởng, $\gamma$ là chiết khấu. $(1-Z)$ là mặt nạ kết thúc thì tôi phải đoán.
- $\theta\leftarrow\theta+\alpha\sum_t\gamma^tG_t\psi_t$ (5-02): $\alpha$ là bước học. $\psi_t$ như trên.

**Những chỗ cần sửa trước hết:**
1. Không trang nào nói ai chọn, ai đánh giá trong DQN kép (5-01, 5-02).
2. Lý do DQN kép không bảo đảm hết chệch lên vắng mặt (5-02, 5-03).
3. Không có lý do chính sách khả vi bỏ được "đổi đột ngột" và "chỉ tất định" (5-03).
4. $a^*$, $\psi_t$, $G_t$, $J$ không có nghĩa ngay trên trang (5-01, 5-02).

---

## Kiểm trình tự NT-RL-14 (theo `storyboard-chung.md` §1.5)

| Bước | Bài toán 1 / DQN kép / Q-learning kép | Bài toán 2 / REINFORCE | Nhận xét |
|---|---|---|---|
| 1 bài toán | 1-05, 1-12 | 1-08, 1-12 | đúng |
| 2 ví dụ | 1-06 (CartPole) | 1-09 (xe đua) | được: CartPole chỉ là một dòng kết quả và một hình, đúng TB25 |
| 3 ứng dụng có nguồn | 1-07 (Atari) | 1-10 (AlphaGo) | ghi chú và 5-06 không có Silver và cộng sự (2016) (xem Câu hỏi cho tác giả) |
| 4 tính chất | 2-01 đến 2-06 | 3-01 đến 3-13 | đúng |
| 5 ý tưởng + cập nhật tính tay | 2-07 đến 2-09 | 4-01, 4-02 | đúng |
| 6 listing → chạy tay ngay sau | 2-10 → 2-11 | 4-03 → 4-04 | đúng |
| 7 cài đặt | 2-12 | 4-05 | đúng; Q-learning kép đi vòng rút gọn, được phép |
| 8 đánh giá | 2-13 (chi phí, Atari), **2-17 (phạm vi) đặt sau Q-learning kép** | 4-06 đến 4-09 | **lệch** (xem dưới) |
| 9 cải tiến | 2-14 mở từ giới hạn của **Q-learning một bảng** | không có (đường cơ sở thuộc Bài 10) | **lệch** ở bài toán 1; bài toán 2 xem Câu hỏi cho tác giả |
| 10 câu hỏi, bài tập | 2-18, 2-19 | 3-14, 3-15; 4-10, 4-11; tổng hợp 4-12, 4-13 | đúng; bài tổng hợp có lời giải ở cuối mạch nội dung cuối |

Điểm trừ của "Mạch dẫn dắt" ở cấp bài:
- **Đánh giá của DQN kép bị cắt đôi.** Phạm vi bảo đảm ($\theta^-$ là bản sao trễ, bộ ba bất ổn vẫn còn, L09-2-17) đứng sau vòng cải tiến. Theo NT-RL-14, đánh giá của thuật toán chính phải xong trước, và cải tiến mở từ giới hạn mà đánh giá vừa nêu. Cách sửa: chuyển phần phạm vi của DQN kép lên ngay sau L09-2-13, rồi mở L09-2-14 bằng chính giới hạn đó: "Mạng mục tiêu là bản sao trễ, không độc lập với mạng trực tuyến; Q-learning kép dùng bản thứ hai là một bảng học riêng." Con số $y=\tfrac54$ của Q-learning một bảng vẫn giữ làm dòng thay số. L09-2-17 chỉ còn đánh giá của Q-learning kép.
- **Sơ đồ neo thiếu bước cải tiến.** TB32 đòi chuỗi bài toán → thuật toán chính → cải tiến. Hình neo ở 5-03 không có ô Q-learning kép (xem đề xuất hình).
- **Chia mạch.** Bài toán 2 tách thành mạch 3 (tính chất) và mạch 4 (thuật toán chính), còn cải tiến của bài toán 1 nằm trong mạch 2. Như vậy là lệch nhẹ so với cấu trúc "mỗi bài toán một mạch tính chất và thuật toán chính, tiếp theo một mạch cải tiến". Tôi không đề xuất gộp: mạch sẽ rất dài, và tác giả đã chọn cách này. Chỉ cần mặt trang L09-2-14 tách rõ thành một vòng mới.

---

## Điểm trừ và đề xuất theo trang

### L09-5-00 (tiêu đề mạch)

**Ý đồ của mạch.** Cụm "DQN kép đổi một dòng của DQN" nói một sự kiện nhưng không cho kiến thức thu được. Cụm "tách chọn khỏi đánh giá bỏ chệch lên…" dùng chữ "bỏ", dễ đọc thành "hết chệch". Đề xuất năm cụm (≤ 5):
- "ước lượng kép không chệch lên khi hai bản độc lập"
- "DQN kép: mạng trực tuyến chọn, mạng mục tiêu đánh giá"
- "bản sao trễ chỉ giảm chệch lên"
- "gradient chính sách là kỳ vọng trên lượt"
- "REINFORCE không chệch, phương sai lớn"

### L09-5-01 (bảng kết quả)

**Cân bằng trực giác–chứng minh.** Cột "Giả thiết không được bỏ" có ba chỗ lệch ghi chú:
- Hàng "định lý gradient chính sách" ghi "lượt và phần thưởng bị chặn" là giả thiết không được bỏ. Ghi chú (§3.4, sau Định lý 09.20) lại nói xe đua không thỏa $T\le T_{\max}$ mà định lý vẫn đúng khi MDP hữu hạn và $\gamma<1$. Sinh viên đối chiếu với mạch 3 (định lý dùng trên xe đua) sẽ thấy mâu thuẫn. Hàng này cũng bỏ mất giả thiết then chốt (G2): $\pi_\theta$ khả vi, miền hỗ trợ không đổi. Đó chính là chỗ chính sách tham lam vi phạm. Sửa thành: "động lực không chứa $\theta$; $\pi_\theta$ khả vi, miền hỗ trợ không đổi".
- Hàng "ước lượng kép" thiếu giả thiết bản đánh giá không chệch (Mệnh đề 09.4: $\mathbb E[\widehat Q^B_a]=q_a$). Sửa thành: "hai bản độc lập; bản đánh giá không chệch".
- Hàng DQN kép ghi "$Z=0$" là giả thiết không được bỏ. Khi $Z=1$, hai mục tiêu cùng bằng $R$ nên bất đẳng thức vẫn đúng. Giả thiết thật là hai mục tiêu cùng đánh giá bằng $\theta^-$. Hàng này cũng thiếu nửa "trùng khi $\theta^-=\theta$", tức mục tiêu DQN là trường hợp riêng của mục tiêu DQN kép, đúng yêu cầu của tác giả.

**Liên kết ví dụ–toán.** $a^*$, $\widehat Q^B$, $\psi_t$, $G_t$, $J$, $O'$ không có nghĩa trên trang.

**Đề xuất tái cấu trúc** (giữ trần 80):
- Đổi tiêu đề thành "Tổng kết: tính chất của hai bài toán".
- Giữ ba hàng: phép cực đại, ước lượng kép, định lý gradient chính sách, với giả thiết đã sửa như trên.
- Chuyển hai hàng "mục tiêu DQN kép không vượt mục tiêu DQN" và "REINFORCE không chệch" sang cột "Bảo đảm" của 5-02. Đó là bảo đảm của thuật toán, không phải tính chất của bài toán.
- Dùng phần chữ dư (≈ 25 âm tiết) cho một dòng "Ký hiệu:", ví dụ: "$a^*$ là hành động bản chọn trả về; $\psi_t$ là hàm điểm, gradient của log xác suất hành động ở bước $t$; $G_t$ là lợi tức từ bước $t$."
- Tùy chọn: thêm hai hàng nhóm "Mục tiêu bootstrap" và "Chọn hành động" để sinh viên gắn mỗi kết quả với một bài toán.
- Đo lại bằng `deck_lint.py`. Nếu vượt 80, bỏ câu mở "Mỗi kết quả đúng khi giữ đủ giả thiết của nó."

### L09-5-02 (so sánh ba thuật toán)

**Bảng phương pháp và giới hạn.**
- TB32 đòi các cột quy tắc cập nhật, dữ liệu dùng, bảo đảm, giới hạn. Bảng hiện có cột "Điều kiện dừng" ("hết $T_{\mathrm{env}}$ bước", "hết số lượt", "hết $M$ lượt"), cột này gần như không mang thông tin. Bảng thiếu cột "Bảo đảm", và giới hạn bị dồn vào một dòng dưới bảng.
- Dòng "Giới hạn: DQN kép vẫn chọn bằng phép cực đại; REINFORCE có phương sai lớn" bỏ qua Q-learning kép. Nó cũng bỏ giới hạn quan trọng nhất của DQN kép: $\theta^-$ là bản sao trễ nên chỉ giảm chệch lên, không bảo đảm hội tụ (đây là giả thiết phải đúng như ghi chú, Nhận xét 09.9).
- Nhãn "Giới hạn:" không có trong danh sách nhãn được phép.

**Mạch dẫn dắt.** "Ba thuật toán, ba cách dùng dữ liệu." là cụm không có vị ngữ.

**Đề xuất** (bỏ câu mở cụt và dòng dưới bảng):

| Phương pháp | Quy tắc cập nhật | Dữ liệu dùng | Bảo đảm | Giới hạn |
|---|---|---|---|---|
| DQN kép | $\theta$ chọn $a^*$, $\theta^-$ đánh giá: $y=R+\gamma(1-Z)Q_{\theta^-}(O',a^*)$ | lô từ bộ nhớ phát lại | mục tiêu không vượt mục tiêu DQN, trùng khi $\theta^-=\theta$ | $\theta^-$ là bản sao trễ: chỉ giảm chệch lên; chính sách vẫn tham lam |
| Q-learning kép | đồng xu chọn bảng cập nhật; bảng đó chọn, bảng kia đánh giá | từng chuyển | hội tụ tới $q_*$ ở dạng bảng | chỉ dạng bảng; có thể chệch xuống |
| REINFORCE | $\theta\leftarrow\theta+\alpha\sum_t\gamma^tG_t\psi_t$ | một lượt của $\pi_\theta$ hiện tại, dùng một lần | $\mathbb E[\widehat g]=\nabla J$; tới điểm dừng của $J$ | phương sai lớn |

- Cột "Giới hạn" tạo thành chuỗi. Ở DQN kép, "bản sao trễ" dẫn tới Q-learning kép với bản thứ hai học riêng, còn "chính sách vẫn tham lam" dẫn tới bài toán 2. Ở REINFORCE, "phương sai lớn" là giới hạn còn mở.
- Có thể thêm câu nối đủ nghĩa "Mỗi giới hạn ở cột cuối mở bước tiếp theo của bài." nếu còn chỗ.
- Ước tính sau khi bỏ hai dòng chữ là ≈ 80–90 âm tiết. Nếu vượt, rút gọn chữ trong ô (công thức chỉ tính 1), chứ không bỏ cột.

### L09-5-03 (câu hỏi trung tâm và câu trả lời)

**Trả lời câu hỏi trung tâm.**
- Hiện dần 1 nêu điều kiện "hai bản độc lập" nhưng không nói DQN kép không thỏa điều kiện đó. Sinh viên dễ rút ra đúng hiểu nhầm mà ghi chú cảnh báo (Tình huống 09.1, câu ôn 2).
- Hiện dần 2 thiếu điều kiện "lượt do $\pi_\theta$ hiện tại sinh". Nó cũng không nói chính sách khả vi trả lời "đổi đột ngột" và "chỉ tất định" bằng cách nào.
- "Mục tiêu:", "Chính sách:", "Câu hỏi trung tâm:" không có trong danh sách nhãn; dùng "Câu hỏi:" và câu đủ nghĩa.
- Tiêu đề "Vấn đề trung tâm: …" không thuộc nhóm trần 80, nên trần là 40, trong khi số đo ≈ 63. Đổi thành "Tổng kết: hai câu trả lời có điều kiện" (trang "Tổng kết: …" có hình vẫn trần 80).

**Đề xuất chữ:**
- (hiện dần 1) "Mục tiêu bootstrap tách bản chọn khỏi bản đánh giá: không chệch lên khi hai bản độc lập; DQN kép dùng bản sao trễ nên chỉ giảm chệch lên."
- (hiện dần 2) "Chọn hành động bằng $\pi_\theta$ khả vi thì xác suất đổi liên tục, kể cả chính sách ngẫu nhiên; REINFORCE trên lượt của $\pi_\theta$ hiện tại cho gradient không chệch, phương sai lớn."

Cùng với việc tách nhãn hình neo thành các nhãn ≤ 5 âm tiết, trang ước còn ≈ 75–80 âm tiết.

### L09-5-04 (câu hỏi tự kiểm tra)

**Câu hỏi tự kiểm tra.**
- Ba câu đều là câu khái niệm tốt, mỗi câu kiểm một giả thiết: độc lập, phần thưởng quá khứ, đúng chính sách. Nhưng không có câu vận dụng sang tình huống mới.
- Câu 3 lặp nguyên câu tự kiểm tra của mạch 4 (ghi chú §4.4).
- Câu 1 viết "chỉ giảm chệch lên có hướng" khó hiểu. Đổi thành: "Vì sao DQN kép không bảo đảm hết chệch lên, dù ước lượng kép không chệch lên?"

**Đề xuất** thay câu 3 bằng hai câu vận dụng định tính, không dùng số của ví dụ (TB32):
- "Một tác tử chọn hành động ε-tham lam theo $Q_\theta$ rồi cập nhật $\theta$ bằng REINFORCE. Giả thiết nào của định lý gradient chính sách không còn đúng?" Đáp án: xác suất là hàm bậc thang theo $\theta$, không khả vi tại chỗ đồng hạng (G2). Câu này nối thẳng "đổi đột ngột" với "chính sách khả vi".
- "Khi có nhiều hành động cùng giá trị đúng gần nhau, độ chệch của phép cực đại tăng hay giảm? Ước lượng kép cần gì để không chệch lên?" (ghi chú §2.1, Mệnh đề 09.4)

Tiêu đề "Câu hỏi tự kiểm tra" cũng không thuộc nhóm trần 80 nếu `deck_lint.py` xếp theo tiêu đề. Số đo ≈ 49 đã vượt 40. Đổi thành "Tổng kết: câu hỏi tự kiểm tra".

### L09-5-05, L09-5-06 (nhỏ)

- 5-05: ≈ 41 âm tiết với tiêu đề "Bài tập về nhà". Nếu `deck_lint.py` xếp theo tiêu đề, đổi thành "Bài tập: về nhà theo từng mạch" để thuộc nhóm trần 80. "ghi chú 09.1–09.4" nên ghi rõ hơn: "bài tập củng cố trong ghi chú: 09.1–09.4".
- 5-06: ghi chú viết hội nghị 2000 và 2010 là *NIPS*, trang chiếu viết *NeurIPS*; nên khớp ghi chú. Ghi chú dẫn §16.5–16.6, trang chiếu chỉ ghi §16.6.

---

## Đề xuất hình

1. **Sơ đồ neo cho tổng kết** (bản `anchor-max-tongket.svg`, cùng bố cục với `anchor-max-deck.svg`, chữ ≥ 20 px):
   - Nhánh trái thêm ô thứ ba "Q-learning kép", nối từ "DQN kép" bằng cạnh ghi "bản học riêng".
   - Từ "DQN kép" kẻ một mũi tên nét đứt ngang sang khối "chính sách đổi đột ngột", ghi "vẫn chọn tham lam". Mũi tên này cho thấy hai bài toán nối nhau qua phép cực đại (ghi chú §1.3).
   - Từ "REINFORCE" kẻ một mũi tên nét đứt ra mép phải, ghi "phương sai lớn". Không ghi tên bài sau.
   - Mỗi nhãn ≤ 5 âm tiết. Hai câu hiện dần đặt cạnh nhánh tương ứng. Khi câu 1 hiện thì nhánh trái được tô, khi câu 2 hiện thì nhánh phải được tô.
2. **Ký hiệu hình ở cột "Dữ liệu dùng" của 5-02** (không có chữ, không tốn âm tiết):
   - hình trụ có mũi tên vòng cho bộ nhớ phát lại, mang nghĩa "dùng lại";
   - một mũi tên đơn cho một chuyển;
   - một dải lượt có dấu ✕ sau khi dùng, mang nghĩa "dùng một lần".

   Phép so sánh giữa dùng lại và dùng một lần khi đó đọc được bằng mắt.

---

## Câu hỏi cho tác giả

1. **Trần ký hiệu nội dòng ở trang bảng tổng kết.** Cột "Công thức" (CLAUDE.md, NT15) buộc 5-01 và 5-02 có ≥ 5 công thức nội dòng, vượt trần "≤ 4 ký hiệu nội dòng mỗi trang". Trần này có áp cho trang "Tổng kết …" và "So sánh …" không? Tôi không trừ điểm vì chỗ này.
2. **Dòng nối Bài 10 ở L09-5-06.** Dòng "Bài 10: đường cơ sở…" đúng NT15 (dòng nối bài sau) và đúng ranh giới tác giả đặt (gọi tên "đường cơ sở"). Nhưng chốt của điều phối viên ghi "không được nêu tên hay số hiệu bài sau". Chốt đó chỉ áp cho câu nêu giới hạn, hay cả trang tài liệu?
3. **Nguồn AlphaGo.** Yêu cầu của tác giả nêu Silver và cộng sự (2016), nhưng ghi chú chỉ dẫn Sutton và Barto (2018, tr. 444–446). Theo NT3, trang chiếu chỉ dẫn được nguồn có trong ghi chú. Có thêm Silver và cộng sự (2016, *Nature* 529) vào ghi chú không?
4. **Cải tiến của bài toán 2.** Cải tiến tự nhiên của REINFORCE là đường cơ sở, mà ranh giới đặt nó ở Bài 10. Vòng NT-RL-14 cho bài toán 2 vì thế dừng ở bước 8. Tác giả có chấp nhận đây là ngoại lệ có chủ ý không? Tôi không trừ điểm vì chỗ này.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 7,5 | Giữa mốc 7 và 8: thấy được hai vấn đề và lộ trình (5-03), nhưng vì sao chệch lên và "chỉ tất định" có hại, cùng các ý tưởng (ai chọn ai đánh giá ở 5-02, vì sao chính sách khả vi bỏ được đổi đột ngột ở 5-03), đều không rút ra được từ trang. |
| Trả lời câu hỏi trung tâm | 7 | Mốc 7: có câu trả lời định tính, nhưng thiếu điều kiện "bản sao trễ chỉ giảm chệch lên" và "lượt do $\pi_\theta$ hiện tại sinh" ở 5-03, nên dễ dẫn tới hiểu nhầm DQN kép hết chệch lên. |
| Mạch dẫn dắt | 7 | Mốc 7: thứ tự các trang hợp lý, nhưng ở cấp bài, phạm vi của DQN kép (2-17) đứng sau vòng cải tiến, cải tiến mở từ giới hạn của Q-learning một bảng, sơ đồ neo thiếu ô cải tiến, và 5-02 mở bằng một cụm cụt. |
| Bảng phương pháp và giới hạn | 7 | Mốc 7: bảng 5-02 thiếu cột "Bảo đảm" và "Giới hạn" (thay bằng "Điều kiện dừng"); Q-learning kép không có giới hạn và giới hạn bản sao trễ của DQN kép vắng mặt. |
| Liên kết ví dụ–toán | 7,5 | Giữa mốc 7 và 8: công thức ở 5-01 và 5-02 đúng, nhưng $a^*$, $\psi_t$, $G_t$, $J$, $O'$ không có nghĩa trên trang, nên không kể được đủ ý 3. |
| Cân bằng trực giác–chứng minh | 7 | Mốc 7: các kết quả ở 5-01 không có dòng lý do nào, và cột giả thiết lệch ghi chú (cận $T$ ghi là không được bỏ, thiếu G2 và thiếu "bản đánh giá không chệch"). |
| Câu hỏi tự kiểm tra | 8 | Mốc 8: ba câu khái niệm kiểm đúng giả thiết (độc lập, phần thưởng quá khứ, đúng chính sách), nhưng chưa có câu vận dụng sang tình huống mới, và câu 3 lặp câu của mạch 4. |
