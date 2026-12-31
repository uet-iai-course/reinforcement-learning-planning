# Nhận xét của Claude CLI (thay Codex): storyboard mạch 5 "Tổng kết", Bài 09 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-09/storyboard.md` tại `16a5b32` cộng thay đổi chưa commit; 8 trang (L09-5-00, L09-5-01, L09-5-02, L09-5-03, L09-1-04, L09-5-04, L09-5-05, L09-5-06).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach5-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,0; Trả lời câu hỏi trung tâm 7,5; Mạch dẫn dắt 7,5; Bảng phương pháp và giới hạn 7,5; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 7,5; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,43).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem storyboard của mạch 5 "Tổng kết", Bài 09: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
# Nhận xét storyboard mạch 5 "Tổng kết", Bài 09 (bản v2, sau vòng 1)

Tôi đã đọc các tệp `storyboard-mach.md` (L09-5-00 đến L09-5-06), `nhan-xet-truoc.md` và `storyboard-chung.md` (§1.4 khung lý thuyết, §1.5 ánh xạ NT-RL-14, §1.11 sơ đồ neo). Ở `ghi-chu.md`, tôi đối chiếu §1.1–1.3, §2.2, §2.4–2.5, §3.4 (G1–G4), §4.4, mục "Tóm tắt chương", "Đọc thêm" và "Tài liệu tham khảo". Thư mục không có storyboard chi tiết của mạch 1–4, nên phần kiểm trình tự cả bài dựa vào bảng §1.5. Mọi số âm tiết tôi nêu dưới đây là ước tính, người viết deck cần đo lại bằng `deck_lint.py`.

---

## Kể lại như sinh viên

*Tôi chỉ đọc mục "Mặt trang" của 5-00 đến 5-06 và hình neo `anchor-max-deck-slide.svg` theo mô tả ở §1.11. Hình có khối chung "cực đại trên ước lượng". Nhánh trái đi "mục tiêu chệch lên" → "DQN kép, tách chọn, đánh giá". Nhánh phải đi "chính sách đổi đột ngột" → "chính sách tham số hóa" → "định lý gradient chính sách" → "REINFORCE, lấy mẫu lượt". Hai nhánh gặp nhau ở "Tổng kết".*

### 1. Ý đồ của phần này

Bài này có hai rắc rối chung một gốc: phép cực đại lấy trên các giá trị ước lượng. Trong mục tiêu học, phép cực đại làm mục tiêu chệch lên. Khi chọn hành động, nó làm chính sách đổi hành động đột ngột (hộp "Câu hỏi:" và hình neo ở 5-03). Mạch tổng kết xếp mỗi kết quả cạnh giả thiết không được bỏ (5-01), so ba thuật toán cùng giới hạn của từng thuật toán (5-02), trả lời câu hỏi trung tâm có điều kiện (5-03), rồi cho câu hỏi tự kiểm tra, bài tập và giới hạn còn lại là phương sai lớn (5-04 đến 5-06).

Còn hai chỗ tôi không kể được:
- Vì sao chệch lên là có hại, chẳng hạn mục tiêu lấy giá trị của một hành động tồi rồi lan qua bootstrap: **không rút ra được từ trang chiếu (L09-5-03)**.
- Vì sao "đổi đột ngột" là vấn đề, và việc tham lam theo $Q$ chỉ cho chính sách tất định: **không rút ra được từ trang chiếu (L09-5-03)**. Cả mạch không có chữ "tất định" hay "ngẫu nhiên".

### 2. Từng phương pháp

**Ước lượng kép.**
- *Ý tưởng:* một bản ước lượng chọn hành động, một bản khác báo giá trị của hành động đó (5-03, hiện dần 1). So với v1, chỗ này rõ hơn.
- *Các bước:* bản thứ nhất chọn $a^*$, bản $B$ báo $\widehat Q^B_{a^*}$ (5-01, hàng 2). Ký hiệu $a^*$ là "hành động bản kia chọn" thì tôi phải ghép từ 5-03.
- *Vì sao giải được:* trang chỉ cho điều kiện ("hai bản độc lập; bản đánh giá không chệch"). Lý do là nhiễu của bản chọn chỉ quyết định hành động nào được đánh giá, không đi vào giá trị được báo về: **không rút ra được từ trang chiếu (L09-5-01, L09-5-03)**.
- *Khác phép cực đại:* phép cực đại dùng một bản cho cả hai việc. Ý này đoán được từ cụm "một bản chọn, bản khác đánh giá".

**DQN kép.**
- *Ý tưởng:* mạng trực tuyến chọn, mạng mục tiêu đánh giá (5-00, cụm 2). Đây là chỗ v2 làm được mà v1 chưa có.
- *Các bước bằng lời (5-02):* rút một lô từ bộ nhớ phát lại. Với mỗi mẫu, mục tiêu là phần thưởng cộng chiết khấu nhân giá trị mạng mục tiêu báo cho $a^*$. Đi một bước gradient về mục tiêu đó và dừng sau $T_{\mathrm{env}}$ bước. Thừa số $(1-Z)$ là mặt nạ kết thúc thì tôi phải đoán.
- *Vì sao chỉ giải được một phần:* 5-00 ghi "bản chép trễ chỉ giảm chệch lên có hướng", 5-03 ghi "DQN kép chỉ giảm có hướng". Tôi biết DQN kép không hết chệch lên. Nhưng "bản chép trễ" là bản chép của gì, vì sao "trễ" thì không độc lập, và "có hướng" nghĩa là gì: **không rút ra được từ trang chiếu (L09-5-00, L09-5-03)**. Câu 1 của 5-04 hỏi đúng chỗ này, nhưng các trang trước không cho đủ ý để trả lời.
- *Khác DQN:* hai mục tiêu bằng nhau khi $\theta^-=\theta$ (5-01, hàng 3). Tôi đọc được rằng mục tiêu DQN là trường hợp riêng, dù trang không dùng chữ "trường hợp riêng".
- Việc DQN kép không có bảo đảm hội tụ (bộ ba bất ổn vẫn còn): **không có trên mạch 5 (L09-5-02)**.

**Q-learning kép (5-02, hàng 2).**
- *Các bước:* một đồng xu chọn một bảng, bảng đó chọn hành động, bảng kia đánh giá. Bảng nào được cập nhật thì tôi phải đoán.
- *Khác DQN kép:* bản thứ hai là một bảng học riêng, không phải bản sao trễ: **không rút ra được từ trang chiếu (L09-5-02)**.
- *Bảo đảm và giới hạn:* "chỉ dạng bảng" có trên trang. Hội tụ ở dạng bảng và khả năng chệch xuống: **không rút ra được (L09-5-02)**.

**Chính sách tham số hóa và định lý gradient chính sách.**
- *Ý tưởng:* học trực tiếp một $\pi_\theta$ khả vi (5-03). Gradient của mục tiêu là một kỳ vọng trên lượt (5-00, 5-01).
- *Vì sao bỏ được "đổi đột ngột":* xác suất chọn hành động đổi liên tục theo $\theta$: **không rút ra được (L09-5-03)**. Đây là nửa câu trả lời cho chính câu hỏi trung tâm.
- *Vì sao không cần mô hình:* 5-01 ghi giả thiết "$p$ không chứa $\theta$" nhưng không nói hệ quả là không cần biết $p$.

**REINFORCE.**
- *Ý tưởng:* sau mỗi lượt do chính sách hiện tại sinh, đi một bước theo tổng $\gamma^tG_t\psi_t$ (5-02).
- *Các bước bằng lời:* chạy một lượt, tính lợi tức từ từng bước, nhân với hàm điểm, cộng lại, rồi bước lên. Trang chỉ có công thức. $\psi_t$ được gọi tên "hàm điểm" ở câu 2 của 5-04, sau khi đã xuất hiện ở 5-01 và 5-02. Hàm điểm đo gì: **không rút ra được (L09-5-01, L09-5-02)**.
- *Vì sao giải được:* ước lượng không chệch khi lượt do $\pi_\theta$ hiện tại sinh (5-01, hàng 5), phương sai lớn (5-02, 5-03). Hội tụ tới điểm dừng của $J$ khi bước học giảm dần: **không có trên mạch 5**.
- *Khác DQN kép:* dùng một lượt mới thay cho lô từ bộ nhớ phát lại (5-02, cột "Dữ liệu dùng"). Đây vẫn là phép so sánh rõ nhất của mạch. Ý "dùng lợi tức thực tế nên mục tiêu cũng không có phép cực đại", mối nối REINFORCE với bài toán 1, không có trên trang.

### 3. Các công thức chính

- $\mathbb E[\max_a\widehat Q_a]\ge\max_aq_a$ (5-01): trung bình của giá trị lớn nhất trong các ước lượng không nhỏ hơn giá trị đúng lớn nhất, nên phép cực đại báo cao. Việc $q_a$ là giá trị đúng thì tôi suy từ giả thiết "ước lượng không chệch".
- $\mathbb E[\widehat Q^B_{a^*}]\le\max_aq_a$ (5-01): giá trị bản $B$ báo cho hành động bản kia chọn không vượt giá trị đúng lớn nhất. Kể được nếu ghép 5-01 với 5-03.
- $Q_{\theta^-}(O',a^*)\le\max_{a'}Q_{\theta^-}(O',a')$ (5-01): mạng mục tiêu đánh giá hành động mạng trực tuyến chọn, kết quả không vượt cực đại của chính nó. Ký hiệu $O'$ (quan sát kế) không có chú giải.
- $\nabla J=\mathbb E[\sum_t\gamma^tG_t\psi_t]$ (5-01): $\gamma^t$ là chiết khấu theo bước. $J$, $G_t$, $\psi_t$ đo gì: **không rút ra được (L09-5-01)**.
- $\mathbb E[\widehat g]=\nabla J$ (5-01): $\widehat g$ không được định nghĩa. Tôi phải tự đoán đó là tổng ở 5-02: **không rút ra được (L09-5-01)**.
- $y=R+\gamma(1-Z)Q_{\theta^-}(O',a^*)$ (5-02): phần thưởng cộng chiết khấu nhân giá trị đánh giá. Nghĩa của $(1-Z)$ phải đoán.
- $\theta\leftarrow\theta+\alpha\sum_t\gamma^tG_t\psi_t$ (5-02): $\alpha$ là bước học, các ký hiệu còn lại như trên.

**Những chỗ cần sửa trước hết:**
1. $G_t$, $\psi_t$, $\widehat g$, $J$ không có nghĩa trên trang (5-01, 5-02).
2. Câu trả lời ở 5-03 không nói chính sách khả vi trả lời "đổi đột ngột" bằng cách nào, và thiếu chữ "hiện tại" trong điều kiện của REINFORCE.
3. Lý do DQN kép chỉ giảm chệch lên (bản sao trễ nên không độc lập) chỉ có dưới dạng cụm từ ("bản chép trễ", "có hướng"), không có quan hệ nhân quả (5-00, 5-03).
4. Bảo đảm của từng thuật toán không có chỗ chung. Đặc biệt mạch 5 không nói DQN kép không có bảo đảm hội tụ, cũng không nói REINFORCE chỉ hội tụ tới điểm dừng (5-02).

---

## Đề xuất lần trước đã được thực hiện đến đâu

| Đề xuất của vòng 1 | Trạng thái v2 | Đánh giá |
|---|---|---|
| 5-00: năm cụm khóa mới | Làm gần như nguyên văn | Tốt. Cụm 3 giữ "có hướng" (vòng 1 đã chê ở 5-04) và dùng "bản chép trễ" trong khi ghi chú §2.4–2.5 viết "bản sao trễ". |
| 5-01: hàng ước lượng kép thêm "bản đánh giá không chệch" | Làm | Đúng Mệnh đề 09.4. |
| 5-01: hàng định lý bỏ "lượt bị chặn" như giả thiết bắt buộc, thêm (G2) | Làm một nửa | Đã thêm nhánh "hoặc MDP hữu hạn, $\gamma<1$", đúng ghi chú. Chưa có "$\pi_\theta$ khả vi, miền hỗ trợ không đổi", mà câu 4 mới của 5-04 cần chính giả thiết này. |
| 5-01: hàng DQN kép bỏ "$Z=0$", thêm "trùng khi $\theta^-=\theta$" | Làm một nửa | Đã thêm "bằng nhau khi $\theta^-=\theta$". "$Z=0$" vẫn ghi là giả thiết không được bỏ, trong khi bất đẳng thức trên $Q_{\theta^-}(O',\cdot)$ đúng với mọi $Z$. |
| 5-01: dòng "Ký hiệu:" cho $a^*$, $\psi_t$, $G_t$ | Chưa làm | Còn là chỗ hụt lớn nhất của "Liên kết ví dụ–toán". |
| 5-01 → 5-02: chuyển bảo đảm thuật toán sang cột "Bảo đảm" | Chưa làm, không nêu lý do | Bảng phương pháp vẫn thiếu cột bảo đảm. |
| 5-02: cột "Giới hạn" thay dòng dưới bảng, có Q-learning kép | Làm | Tốt về hình thức. Nội dung chưa thành chuỗi (xem 5-02). |
| 5-02: thay "Điều kiện dừng" bằng "Bảo đảm" | Chưa làm | Xem Câu hỏi cho tác giả 1. |
| 5-02: bỏ cụm cụt "Ba thuật toán, ba cách dùng dữ liệu." | Chưa làm | Vẫn là cụm không vị ngữ. |
| 5-03: hiện dần 1 nói DQN kép không thỏa độc lập | Làm một nửa | Có "DQN kép chỉ giảm có hướng", không có lý do. "Giảm" thiếu tân ngữ. |
| 5-03: hiện dần 2 thêm "hiện tại" và "xác suất đổi liên tục" | Chưa làm | Câu trả lời chưa chạm nửa "đổi đột ngột" của câu hỏi. |
| 5-03: bỏ nhãn ngoài danh sách ("Mục tiêu:", "Chính sách:") | Chưa làm | Còn nguyên. |
| 5-03, 5-04, 5-05: đổi tiêu đề để vào nhóm trần 80 | Chưa làm | Storyboard tự ghi trần 80 nhưng không dẫn quy tắc nào (xem dưới). |
| 5-04: sửa câu 1 | Làm, nhưng lệch ghi chú | "chỉ thỏa gần đúng" ngược với ghi chú ("không độc lập… Mệnh đề 09.4 không áp dụng", Tình huống 09.1). |
| 5-04: thêm câu vận dụng ε-tham lam | Làm | Câu tốt, gọn. Chữ "hỏng" là khẩu ngữ. |
| 5-04: thay câu 3 (lặp câu tự kiểm tra của ghi chú §4.4) | Không làm | Bộ câu hỏi vẫn chưa có câu nào về Q-learning kép hay về phân biệt "hai chỗ của phép cực đại". |
| 5-05: rõ "ghi chú 09.1–09.4" | Chưa làm | Nhỏ. Bài 09.10 "(trên lớp)" mới thêm là tốt. |
| 5-06: *NIPS*, §16.5–16.6, dòng nối không ghi số hiệu bài sau | Làm | Đúng ghi chú và chốt C4. |
| Hình neo cho tổng kết thêm ô Q-learning kép và mũi tên giới hạn | Không làm | §1.11 giữ lý do "vòng rút gọn". TB32 vẫn đòi chuỗi bài toán → thuật toán chính → cải tiến. |
| Ký hiệu hình ở cột "Dữ liệu dùng" | Không làm | Tùy chọn, không tính điểm. |
| Cả bài: đưa phạm vi DQN kép lên trước cải tiến | Làm một phần | "Bản chép trễ" đã vào 2-14 (trước Q-learning kép). Phạm vi trên CartPole vẫn ở 2-18, sau vòng cải tiến. |
| (thêm) Bỏ trang dùng lại L09-1-04 khỏi mạch 5 | Làm | Hình neo nằm luôn trên 5-03. Mạch còn 7 trang, gọn hơn. |

Tóm lại, v2 sửa đúng các lỗi nội dung của giả thiết (hàng 2 và hàng 4 của 5-01) và thêm cột "Giới hạn" cùng câu vận dụng. Các đề xuất làm cho ký hiệu có nghĩa trên trang và làm cho câu trả lời trung tâm đủ điều kiện thì phần lớn chưa được thực hiện.

---

## Kiểm trình tự NT-RL-14 (theo `storyboard-chung.md` §1.5)

| Bước | Bài toán 1: DQN kép (chính), Q-learning kép (cải tiến) | Bài toán 2: REINFORCE (chính) | Nhận xét |
|---|---|---|---|
| 1 bài toán | 1-05, 1-12 | 1-08, 1-12 | đúng |
| 2 ví dụ | 1-05 (xe đua, $\tau_0$), 1-06 (CartPole, một dòng kết quả) | 1-09 (xe đua) | đúng TB25 |
| 3 ứng dụng có nguồn | 1-07 (Atari) | 1-10 (AlphaGo) | nguồn AlphaGo trong ghi chú là Sutton và Barto (2018, tr. 444–446), không phải Silver và cộng sự (2016) (Câu hỏi cho tác giả 2) |
| 4 tính chất | 2-01 đến 2-06 | 3-01 đến 3-13 | đúng |
| 5 ý tưởng + cập nhật tính tay | 2-07 đến 2-09 | 4-01, 4-02 | đúng |
| 6 listing → chạy tay hiện dần ngay sau | 2-10 → 2-11 | 4-03 → 4-04 | đúng |
| 7 cài đặt | 2-13 | 4-05 | đúng |
| 8 đánh giá | 2-14 (chi phí, Atari, bản chép trễ), **2-18 (phạm vi, CartPole) sau vòng cải tiến** | 4-06 đến 4-09 | lệch nhẹ ở bài toán 1 |
| 9 cải tiến | 2-15 đến 2-18, vòng rút gọn đủ thành phần; **mở từ giới hạn của Q-learning một bảng ($y=\tfrac54$)** | không có (đường cơ sở thuộc Bài 10) | lệch ở bài toán 1; bài toán 2 xem Câu hỏi cho tác giả 3 |
| 10 câu hỏi, bài tập | 2-19, 2-20 | 3-14, 3-15; 4-10, 4-11; tổng hợp có lời giải 4-12, 4-13 | đúng; bài tổng hợp ở cuối mạch nội dung cuối |

Điểm trừ "Mạch dẫn dắt" ở cấp bài:
- **Cải tiến chưa mở từ giới hạn của thuật toán chính (2-14 → 2-15).** Theo §1.5, giới hạn mở Q-learning kép là giới hạn của Q-learning một bảng, không phải giới hạn "bản chép trễ" mà 2-14 vừa nêu. Cách sửa không thêm trang: câu nối dòng đầu của 2-15 viết "Mạng mục tiêu là bản sao trễ, không độc lập với mạng trực tuyến; Q-learning kép dùng bản thứ hai là một bảng học riêng.", và giữ $y=\tfrac54$ làm dòng thay số.
- **Đánh giá DQN kép còn một nửa sau cải tiến (2-18).** Phần phạm vi của DQN kép (CartPole, bộ ba bất ổn) nên gộp vào 2-14, để 2-18 chỉ còn đánh giá một dòng của Q-learning kép, đúng vòng rút gọn. Nếu 2-14 vượt trần, chuyển phần Atari của 2-14 xuống ghi chú diễn giả và giữ một dòng kết quả.
- **Sơ đồ neo ở 5-03 thiếu bước cải tiến.** TB32 đòi chuỗi bài toán → thuật toán chính → cải tiến. Cách sửa không thêm trang: một bản riêng của hình cho 5-03 (xem Đề xuất hình).
- **Chia mạch.** Bài toán 2 tách thành mạch 3 (tính chất) và mạch 4 (thuật toán chính), còn cải tiến của bài toán 1 nằm chung mạch 2. Như vậy lệch khuôn "một mạch tính chất và thuật toán chính, tiếp theo một mạch cải tiến". Tôi không trừ điểm, vì cách sửa duy nhất là tổ chức lại mạch 2–4, ngoài phạm vi mạch này (Câu hỏi cho tác giả 3).

---

## Điểm trừ và đề xuất theo trang

### L09-5-00 (tiêu đề mạch)

**Ý đồ của mạch.** Cụm "bản chép trễ chỉ giảm chệch lên có hướng" không nói bản chép của gì, và "có hướng" khó hiểu. Đề xuất: "mạng mục tiêu là bản sao trễ: chỉ giảm chệch lên". Thống nhất "bản sao trễ" như ghi chú §2.4–2.5 trên cả deck (5-00, 5-03, 2-14). Bốn cụm còn lại giữ nguyên.

### L09-5-01 (Tổng kết các kết quả)

**Cân bằng trực giác–chứng minh.**
- Hàng định lý thiếu (G2). Sửa ô giả thiết thành: "$p$ không chứa $\theta$; $\pi_\theta$ khả vi, miền hỗ trợ không đổi, như softmax hay Gaussian; phần thưởng bị chặn; lượt bị chặn hoặc MDP hữu hạn, $\tB\gamma<1$". Không có (G2) trên trang thì câu 4 của 5-04 chỉ trả lời được kiểu "ε-tham lam không phải softmax", tức bỏ qua đúng điểm cần kiểm.
- Hàng DQN kép: bỏ "$Z=0$" khỏi cột giả thiết. Giả thiết thật là "cùng $\tC{\theta^-}$". Nếu đo lại còn chỗ, viết điều kiện dấu bằng thành "dấu bằng ở trường hợp riêng $\tC{\theta^-}=\theta$" (dùng đúng chữ "trường hợp riêng" như yêu cầu của tác giả).
- Không hàng nào có một chữ "vì". Trên trang này hết chỗ, nên đưa lý do lên nhãn hình neo ở 5-03 (xem Đề xuất hình).

**Liên kết ví dụ–toán.** $G_t$, $\psi_t$, $\widehat g$, $J$ không có nghĩa trên trang. Ngân sách: trang đang ≈ 79/80. Bỏ câu mở "Mỗi kết quả cần đủ giả thiết." (≈ 7 âm tiết), vì tiêu đề cột "Giả thiết không được bỏ" đã nói đúng ý đó. Bỏ "$Z=0$". Phần chỗ trống dùng cho (G2). Hàng 5 viết công thức thành $\mathbb E[\widehat g]=\nabla J$ với $\widehat g$ được định nghĩa ở 5-02 (xem dưới). Nghĩa của $G_t$, $\psi_t$ đặt ở ô REINFORCE của 5-02. Ước tính sau khi sửa ≈ 78–80.

**Trực quan (không tính điểm).** Tô viền trái các hàng 1–3 bằng màu nhánh trái của hình neo và các hàng 4–5 bằng màu nhánh phải, không thêm chữ hay số. Sinh viên sẽ thấy ngay kết quả nào thuộc bài toán nào. Màu đi kèm vị trí hàng nên không phải là kênh duy nhất.

### L09-5-02 (So sánh ba thuật toán)

**Bảng phương pháp và giới hạn.**
- Bảng chưa có cột "Bảo đảm" như TB32 đòi. Cột "Điều kiện dừng" ("hết $T_{\mathrm{env}}$ bước", "hết số lượt", "hết $M$ lượt") gần như không mang thông tin.
- Cột "Giới hạn" chưa thành chuỗi. Ở DQN kép, "vẫn chọn bằng phép cực đại" mở bài toán 2 chứ không mở cải tiến kế tiếp (Q-learning kép). Giới hạn mở Q-learning kép, tức bản sao trễ, không có trong bảng. Ở Q-learning kép, "chỉ dạng bảng" bỏ mất ý "có thể chệch xuống" của ghi chú §2.5.
- Mạch 5 không chỗ nào nói DQN kép không có bảo đảm hội tụ, hay REINFORCE chỉ hội tụ tới điểm dừng. Cả hai đều là giả thiết "phải đúng như ghi chú".

**Mạch dẫn dắt.** "Ba thuật toán, ba cách dùng dữ liệu." là cụm không vị ngữ. Bỏ nó cũng giải phóng ≈ 8 âm tiết.

**Đề xuất bảng** (ước tính ≈ 78–82 âm tiết, cần đo lại):

| Phương pháp | Quy tắc cập nhật | Dữ liệu dùng | Bảo đảm | Giới hạn |
|---|---|---|---|---|
| DQN kép | $\theta$ chọn $a^*$, $\tC{\theta^-}$ đánh giá: $\tC y=\tA R+\tB\gamma(1-Z)\tD{Q_{\tC{\theta^-}}(O',a^*)}$ | lô từ bộ nhớ phát lại | $\tC y\le$ mục tiêu DQN | bản sao trễ; vẫn tham lam |
| Q-learning kép | đồng xu chọn bảng được cập nhật; bảng đó chọn, bảng kia đánh giá | từng chuyển | hội tụ (dạng bảng) | chỉ dạng bảng; có thể chệch xuống |
| REINFORCE | $\theta\leftarrow\theta+\alpha\widehat g$, $\widehat g=\sum_t\tB{\gamma^t}\tA{G_t}\psi_t$: lợi tức nhân hàm điểm | một lượt của $\pi_\theta$ hiện tại, dùng một lần | $\mathbb E[\widehat g]=\nabla J$ | phương sai lớn |

- Chuỗi giới hạn đọc được như sau. Ở DQN kép, "bản sao trễ" dẫn tới Q-learning kép (bản học riêng), và "vẫn tham lam" dẫn tới bài toán 2. Ở REINFORCE, "phương sai lớn" dẫn tới dòng nối ở 5-06.
- "Không bảo đảm hội tụ" của DQN kép và "tới điểm dừng của $J$" của REINFORCE vượt ngân sách của bảng. Hai ý này đặt thành nhãn ≤ 5 âm tiết trên hình neo của 5-03 ("chưa chắc hội tụ", "tới điểm dừng").
- Điều kiện dừng đã có trong listing của mạch 2 và mạch 4. Việc bỏ cột này còn chờ tác giả (Câu hỏi cho tác giả 1).

**Trực quan (không tính điểm).** Như vòng 1: trong cột "Dữ liệu dùng", thêm ba biểu tượng không chữ. Hình trụ có mũi tên vòng cho bộ nhớ phát lại ("dùng lại"), một mũi tên đơn cho một chuyển, một dải lượt có dấu ✕ sau khi dùng ("dùng một lần").

### L09-5-03 (Vấn đề trung tâm: hai câu trả lời có điều kiện)

**Trả lời câu hỏi trung tâm.**
- Hiện dần 1 có điều kiện độc lập và câu "DQN kép chỉ giảm có hướng", nhưng thiếu lý do và thiếu tân ngữ của "giảm".
- Hiện dần 2 không trả lời nửa "đổi hành động đột ngột" của câu hỏi, và viết "lượt của $\pi_\theta$" thiếu "hiện tại".
- "Mục tiêu:", "Chính sách:" không có trong danh sách nhãn.

**Đề xuất chữ** (bỏ nhãn, câu đủ nghĩa):
- (hiện dần 1) "Tách chọn khỏi đánh giá cho mục tiêu không chệch lên khi hai bản độc lập; DQN kép dùng bản sao trễ nên chỉ giảm chệch lên." (≈ 26)
- (hiện dần 2) "Chính sách khả vi đổi xác suất liên tục theo $\theta$; REINFORCE trên lượt của $\pi_\theta$ hiện tại cho gradient không chệch, phương sai lớn." (≈ 28)

Cộng hộp "Câu hỏi:" (≈ 30), trang ước ≈ 80–84. Nếu vượt, đưa "theo $\theta$" và "cho gradient" lên nhãn hình.

**Mật độ (không gắn tiêu chí).** Tiêu đề "Vấn đề trung tâm: …" không thuộc danh sách trần 80 trong luật, nên theo luật trần là 40, trong khi số đo ≈ 71. Đổi thành "Tổng kết: trả lời câu hỏi trung tâm". Cách này không tốn gì và không đổi chức năng của trang.

### L09-5-04 (Câu hỏi tự kiểm tra)

**Câu hỏi tự kiểm tra.**
- Câu 1 "chỉ thỏa gần đúng" ngược với ghi chú ($\theta^-$ không độc lập với $\theta$, Mệnh đề 09.4 không áp dụng). Câu hỏi gợi đúng hiểu nhầm "DQN kép gần như không chệch". Sửa: "Giả thiết nào của ước lượng kép mà DQN kép không thỏa, và vì thế DQN kép bảo đảm được gì?"
- Câu 4: thay "bước nào hỏng" bằng "giả thiết nào của định lý gradient chính sách bị vi phạm, và hàm điểm cho kết quả gì?". Đáp án: $\pi_\theta$ là hàm bậc thang theo $\theta$, không khả vi, nên hàm điểm bằng 0 hầu khắp nơi và $\theta$ không đổi. Câu này chỉ trả lời được khi 5-01 có (G2).
- Câu 3 lặp câu tự kiểm tra của ghi chú §4.4, và ý "lượt hiện tại" đã có ở 5-01 (hàng 5) và 5-02 (cột dữ liệu). Thay bằng câu phân biệt nối thẳng câu hỏi trung tâm và hình neo: "Phép cực đại ở hai chỗ nào của DQN, và mỗi thuật toán của bài sửa chỗ nào?" (câu ôn 1 của ghi chú). Đáp án gồm cả ý REINFORCE dùng lợi tức thực tế nên mục tiêu không còn phép cực đại. Nếu muốn một câu vận dụng thứ hai: "Nếu hai bảng của Q-learning kép luôn bằng nhau, thuật toán thành gì?". Đáp án: Q-learning, trường hợp riêng khi hai bản trùng nhau.
- Mật độ: tiêu đề "Câu hỏi tự kiểm tra" (≈ 64 âm tiết) không thuộc nhóm trần 80. Đổi thành "Tổng kết: câu hỏi tự kiểm tra".

### L09-5-05 (Bài tập về nhà)

- Đổi tiêu đề thành "Bài tập: về nhà theo từng mạch" (trang không có lời giải, nên trần 80, số đo ≈ 43).
- "ghi chú 09.1–09.4" là cụm cụt. Viết "bài củng cố trong ghi chú 09.1–09.4".

### L09-5-06 (Tài liệu tham khảo)

- Dòng nối đúng chốt C4. "Giới hạn còn lại" dễ đọc thành giới hạn duy nhất của cả bài, trong khi DQN kép còn bộ ba bất ổn. Sửa, không tăng âm tiết: "REINFORCE còn phương sai lớn; đường cơ sở giảm nó mà giữ tính không chệch."
- Nhỏ: nguồn ghi không đồng dạng. Williams (1992) không có tên bài, "Rainbow." là tên rút gọn. Trang đang ≈ 78/80, nên chỉ thống nhất nếu đo lại còn chỗ.

---

## Đề xuất hình

**Hình neo riêng cho 5-03** (`anchor-max-tongket-slide.svg`, cùng bố cục 1000×650 với hình của 1-04, chữ ≥ 20 px, mọi nhãn ≤ 5 âm tiết nên không tính vào số đếm). Hình không thêm trang mà mang được phần điều kiện và lý do mà chữ trên trang không còn chỗ:
- **Nhánh trái.** Dưới ô "DQN kép", thêm ô "cải tiến: Q-learning kép", nối bằng cạnh ghi "bản học riêng". Gắn hai nhãn dưới ô DQN kép, "cần hai bản độc lập" và "chưa chắc hội tụ". Gắn một nhãn lý do trên cạnh "tách chọn, đánh giá": "nhiễu không vào giá trị".
- **Nối hai nhánh.** Từ "DQN kép", kẻ mũi tên nét đứt sang khối "chính sách đổi đột ngột", ghi "vẫn tham lam" (ghi chú §1.3).
- **Nhánh phải.** Trên cạnh "chính sách tham số hóa", ghi "xác suất đổi liên tục". Trên cạnh "định lý", ghi "không cần biết $p$". Dưới ô REINFORCE, gắn hai nhãn "lượt hiện tại" và "tới điểm dừng". Một mũi tên nét đứt ra mép phải ghi "phương sai lớn", không ghi tên bài sau.
- **Hiện dần.** Khi hiện dần 1 xuất hiện thì nhánh trái được tô, khi hiện dần 2 xuất hiện thì nhánh phải được tô. Hai câu đặt cạnh nhánh tương ứng.
- Alt text mô tả đủ các ô, cạnh và nhãn trên.

Với hình này, sinh viên kể lại được ý đồ, điều kiện và giới hạn của cả bài chỉ từ 5-03. Đây là chỗ chính để kéo "Ý đồ của mạch" và "Trả lời câu hỏi trung tâm" lên mốc 9.

---

## Câu hỏi cho tác giả

1. **Cột "Điều kiện dừng" (NT15) hay cột "Bảo đảm" (TB32) ở 5-02.** Trần 80 không chứa được cả năm cột cộng điều kiện dừng. Tác giả có cho cột "Bảo đảm" thay cột "Điều kiện dừng" ở bài nhiều thuật toán không? Tôi đã trừ điểm vì thiếu cột bảo đảm (sửa được trong luật bằng đề xuất trên). Tôi không trừ vì việc bỏ cột điều kiện dừng.
2. **Nguồn AlphaGo.** Yêu cầu nêu Silver và cộng sự (2016), nhưng ghi chú chỉ dẫn Sutton và Barto (2018, tr. 444–446), và 5-06 không có Silver (2016). Có thêm Silver và cộng sự (2016, *Nature* 529) vào ghi chú, rồi vào 5-06 không?
3. **Khuôn mạch của bài.** Bài toán 2 không có cải tiến trong Bài 09 (đường cơ sở thuộc Bài 10), và được chia thành hai mạch tính chất và thuật toán. Cải tiến của bài toán 1 thì nằm chung mạch 2, không có mạch riêng. Tác giả có coi đây là ngoại lệ có chủ ý của khuôn "tính chất + thuật toán chính, rồi mạch cải tiến" không? Tôi không trừ điểm vì chỗ này.
4. **Trần của tiêu đề "Vấn đề trung tâm", "Câu hỏi tự kiểm tra", "Bài tập về nhà".** Storyboard ghi trần 80 cho cả ba trang, nhưng danh sách trong luật không có ba tiêu đề này. `deck_lint.py` xếp theo tiêu đề hay theo `data-buoc`? Tôi chỉ đề xuất đổi tên, không trừ điểm.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: mục đích của mạch và hai vấn đề đọc được từ 5-01 đến 5-03, ai chọn ai đánh giá đã có ở 5-00; vẫn phải dựa vào kiến thức ngoài trang cho vì sao bản sao trễ chỉ giảm chệch lên, vì sao chính sách khả vi bỏ được đổi đột ngột (5-03), và nghĩa của $\psi_t$, $G_t$ (5-01, 5-02). |
| Trả lời câu hỏi trung tâm | 7,5 | Giữa mốc 7 và 8: nửa mục tiêu đã có điều kiện (độc lập, DQN kép chỉ giảm), nhưng nửa chính sách ở 5-03 thiếu "hiện tại" và không trả lời phần "đổi hành động đột ngột" của câu hỏi. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: thứ tự 5-00 đến 5-06 hợp lý và đã bỏ trang dùng lại 1-04, nhưng 5-02 mở bằng cụm cụt, 5-03 dùng nhãn ngoài danh sách, sơ đồ neo thiếu bước cải tiến, và ở cấp bài Q-learning kép mở từ giới hạn của Q-learning một bảng, phạm vi DQN kép (2-18) còn sau cải tiến. |
| Bảng phương pháp và giới hạn | 7,5 | Giữa mốc 7 và 8: đã có cột "Giới hạn" và đủ ba phương pháp, nhưng bảng 5-02 vẫn thiếu cột "Bảo đảm", và giới hạn của DQN kép không dẫn tới cải tiến kế tiếp (thiếu "bản sao trễ"). |
| Liên kết ví dụ–toán | 7,5 | Giữa mốc 7 và 8: $a^*$ và $\widehat Q^B$ nay ghép được từ 5-00 và 5-03, nhưng $G_t$, $\psi_t$, $\widehat g$, $J$ ở 5-01 và 5-02 vẫn không có nghĩa trên trang, nên ý 3 chưa làm đủ được. |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa mốc 7 và 8: giả thiết các hàng 2 và 4 của 5-01 đã đúng ghi chú, nhưng còn thiếu (G2), còn ghi "$Z=0$" thừa, và không kết quả nào có một chữ "vì" hay một nhãn lý do trên hình. |
| Câu hỏi tự kiểm tra | 8,5 | Giữa mốc 8 và 9: đã có câu khái niệm và câu vận dụng, mỗi câu kiểm một giả thiết, nhưng câu 1 viết "thỏa gần đúng" ngược ghi chú, câu 4 cần (G2) mà trang không có, và câu 3 lặp ý đã có trên 5-01 và 5-02. |
