# Nhận xét của Claude CLI (thay Codex): storyboard toàn bài "toàn bài", Bài 09 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-09/storyboard.md` tại `16a5b32` cộng thay đổi chưa commit; 63 trang (L09-2-19, L09-3-15, L09-4-11, L09-4-12, L09-4-13, L09-1-13, L09-5-03, L09-1-03, L09-1-05, L09-2-01, L09-2-06, L09-2-07, L09-1-08, L09-1-11, L09-3-01, L09-3-08, L09-3-14, L09-3-09, L09-3-13, L09-4-01, L09-2-02, L09-2-05, L09-2-11, L09-2-16, L09-2-18, L09-3-02, L09-3-04, L09-3-07, L09-3-10, L09-3-11, L09-4-02, L09-4-04, L09-4-07, L09-4-10, L09-5-06, L09-1-12, L09-1-06, L09-1-09, L09-1-07, L09-1-10, L09-2-14, L09-3-05, L09-2-08, L09-2-09, L09-2-10, L09-2-15, L09-4-03, L09-2-12, L09-4-05, L09-2-13, L09-2-17, L09-4-06, L09-4-09, L09-2-04, L09-1-02, L09-3-03, L09-3-06, L09-3-12, L09-1-04, L09-2-00, L09-3-00, L09-4-00, L09-5-00).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của Bài 09, phần kế hoạch chung (câu hỏi trung tâm, bảng mạch, danh sách trang): tệp `storyboard-chung.md`. Đây là kịch bản lập trước khi dựng trang chiếu. Nhận xét mạch truyện của cả bài: thứ tự các mạch, câu hỏi và đầu ra của từng mạch, liên kết giữa các mạch.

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
Nội dung nguồn là ghi chú bài giảng, tệp `ghi-chu.md`.
Mặt trang và hình dự kiến của mọi mạch (không có ghi chú diễn giả) ở `storyboard-cac-mach.md`; dùng tệp này để kể lại và chấm cả bài.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L09-4-11). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét storyboard Bài 09: DQN kép và gradient chính sách (bản v1, 2026-12-31)

Phạm vi đọc: `storyboard-chung.md` (kế hoạch chung), mục "Mặt trang" và hình dự kiến trong `storyboard-cac-mach.md`, đối chiếu giả thiết và số liệu với `ghi-chu.md`.

---

## Kể lại như sinh viên

*(Chỉ dùng mục "Mặt trang" và hình dự kiến. Chỗ nào trang không cho đủ thì ghi "không rút ra được từ trang chiếu".)*

### 1. Ý đồ của bài

DQN ở Bài 08 dùng phép cực đại trên giá trị do mạng báo ở hai chỗ: trong mục tiêu bootstrap và khi chọn hành động tham lam. Ở chỗ thứ nhất, phép cực đại nhặt đúng ô bị đánh giá cao. Mạng mục tiêu báo $\tfrac{15}{16}$ cho nhanh ở Nóng, trong khi giá trị đúng là $-10$, và trên CartPole giá trị mạng báo ($108{,}5$) vượt cận $100$ của mọi lợi tức. Ở chỗ thứ hai, trên đặc trưng mức nóng, chính sách tham lam chỉ có thể là "luôn chậm" ($J=2$) hoặc "luôn nhanh", trong khi một chính sách ngẫu nhiên đạt $2{,}28$. Bài đi từ hai hiện tượng này tới hai cách sửa:
- tách việc chọn hành động khỏi việc đánh giá nó (ước lượng kép → DQN kép → Q-learning kép);
- bỏ phép cực đại khỏi bước chọn hành động, bằng cách học trực tiếp một chính sách khả vi nhờ định lý gradient chính sách và REINFORCE.

Chỗ không kể lại được:
- **Mâu thuẫn giữa "chệch lên" và con số của ví dụ.** Không rút ra được từ trang chiếu (`L09-1-05`, `L09-2-07`). Ở `L09-1-05` em không biết $\tfrac{79}{32}$ cao hay thấp hơn mục tiêu đúng. Tới `L09-2-07` em thấy cả mục tiêu DQN lẫn mục tiêu DQN kép đều dưới mục tiêu đúng $\tfrac{104}{32}$. Vậy ví dụ chung lại cho một mục tiêu *thấp hơn* giá trị đúng, mà bài gọi đó là "chệch lên". Trang không nói rằng một mẫu chỉ cho thấy phép cực đại chọn ô có sai số dương, còn chiều của độ chệch là chuyện kỳ vọng.
- **Vì sao "đổi hành động đột ngột" có hại cho việc học.** Không rút ra được từ trang chiếu (`L09-1-09`). Trang còn viết "đổi $\theta$ một chút mỗi bước", nhưng bảng cho $\theta_{\mathrm{nh}}$ đi từ $\tfrac{15}{32}$ xuống $-\tfrac{129}{64}$, tức là đổi rất nhiều.

### 2. Từng phương pháp và thuật toán

**Ước lượng kép** (`L09-2-05`, `L09-2-06`)
- *Ý tưởng:* một bản ước lượng chọn hành động, một bản độc lập khác báo giá trị của hành động đó.
- *Các bước:* bản A tìm hành động có giá trị lớn nhất; đọc giá trị của chính hành động đó trong bản B.
- *Vì sao giải được vấn đề:* nhiễu của bản A chỉ quyết định cột nào được đọc, còn số đọc ra không mang nhiễu đó. Nhờ vậy kỳ vọng bằng giá trị đúng của hành động được chọn, và không vượt giá trị đúng lớn nhất. Ở Mát được $\tfrac{53}{16}$ thay cho $\tfrac{61}{16}$.
- *Khác phép cực đại:* phép cực đại là trường hợp riêng khi bản B trùng bản A.
- Kể lại đầy đủ được.

**DQN kép** (`L09-2-07` đến `L09-2-13`)
- *Ý tưởng:* giữ nguyên DQN, chỉ đổi cách tính mục tiêu: mạng trực tuyến chọn hành động ở quan sát kế, mạng mục tiêu đọc giá trị của hành động đó.
- *Các bước:*
  - Mỗi bước môi trường: chọn hành động ε-tham lam theo mạng trực tuyến, lưu mẫu, chuyển sang quan sát kế (hoặc sang lượt mới nếu lượt kết thúc).
  - Đến lượt tối ưu: rút một lô. Với mỗi mẫu, nếu mẫu kết thúc thì mục tiêu bằng phần thưởng; nếu không, mạng trực tuyến chỉ ra hành động tốt nhất ở quan sát kế, mạng mục tiêu đọc giá trị của hành động đó, và mục tiêu bằng phần thưởng cộng $\gamma$ nhân giá trị ấy.
  - Đi một bước gradient, rồi đồng bộ mạng mục tiêu theo lịch.
- *Vì sao giải được vấn đề:* trang chỉ viết "Hai mạng của DQN nhận hai vai". Em đoán mạng trực tuyến là bản A và mạng mục tiêu là bản B, nhưng **không rút ra được từ trang chiếu (`L09-2-07`)**:
  - ánh xạ bản A/bản B sang hai mạng không được viết ra;
  - không có lý do vì sao lấy mạng trực tuyến làm bản A (lý do chi phí chỉ có ở `L09-2-13`, sau listing);
  - không có câu nói hai mạng này *không* độc lập như `L09-2-06` đòi hỏi. Em chỉ biết điều đó ở `L09-2-17`.
- *Khác DQN:* chỉ đổi một dòng (`L09-2-10`, dòng tô); trùng DQN ngay sau đồng bộ (`L09-2-09`). Kể lại được.
- *Chạy tay `L09-2-11`:* em theo được hàng 1–4. Ở hàng 5, **không rút ra được** vì sao $\theta_{\mathrm{ch}}$ chỉ cộng $\tfrac18\cdot\tfrac{13}{16}$ còn $\theta_{\mathrm{nh}}$ chỉ cộng $\tfrac18\cdot\tfrac{281}{64}$. Em cũng không biết $\tau'_0$ vào lô từ đâu, và từng hàng ứng với dòng nào của listing. Ở hàng 6, em thấy hai bộ $\theta$ khác nhau nhưng trang không nói khác thế nào là tốt.

**Q-learning kép** (`L09-2-14` đến `L09-2-17`)
- *Ý tưởng:* giữ hai bảng; mỗi bước, đồng xu chọn bảng được cập nhật; bảng đó chọn hành động ở trạng thái kế, bảng kia đánh giá.
- *Các bước:* chọn hành động ε-tham lam theo tổng hai bảng; tung đồng xu; cập nhật bảng được chọn về mục tiêu do bảng còn lại đánh giá.
- *Vì sao giải được vấn đề:* cùng nguyên lý ước lượng kép. Trên lượt 1, hai bảng cho giá trị thấp hơn một bảng ($\tfrac{116}{128}<\tfrac{117}{128}$).
- *Khác Q-learning một bảng:* kể lại được.
- *Khác DQN kép:* **không rút ra được từ trang chiếu (`L09-2-14`)**. Ý "bản thứ hai là một bảng học riêng, không phải bản chép trễ" chỉ đoán được từ bảng `L09-2-17`. Vì sao chọn hành động theo $Q_1+Q_2$ cũng không có trên trang (`L09-2-15`).

**Sai phân hữu hạn** (`L09-3-05`)
- *Ý tưởng:* nhích từng tọa độ của $\theta$ một đoạn $\epsilon$, đo lại $J$, rồi chia hiệu cho $\epsilon$.
- *Giới hạn:* cần $d+1$ giá trị $J$, mỗi giá trị là trung bình trên nhiều lượt, và sai số bị nhân $\tfrac1\epsilon$.
- Kể lại được.

**REINFORCE** (`L09-4-01` đến `L09-4-09`)
- *Ý tưởng:* một lượt do chính sách hiện tại sinh cho một mẫu của gradient; đi một bước lên theo mẫu đó.
- *Các bước:*
  - chạy hết một lượt, mỗi bước rút hành động từ $\pi_\theta$;
  - tính lợi tức ngược từ cuối lượt;
  - ở mỗi bước, nhân hàm điểm của hành động đã làm với $\gamma^t G_t$, rồi cộng lại thành $\widehat g$, tất cả tính tại cùng $\theta$;
  - cộng $\alpha\widehat g$ vào $\theta$, rồi chạy lượt mới.
- *Vì sao giải được vấn đề:* định lý gradient chính sách nói gradient bằng kỳ vọng của đúng tổng ấy, nên tổng trên một lượt là mẫu không chệch (`L09-4-06`). Thuật toán không có phép cực đại ở đâu cả (khóa `L09-4-00`).
- *Khác phương pháp trước:* trang viết "Tương tự Monte Carlo gradient". Em không nhớ Monte Carlo gradient là gì: **không rút ra được từ trang chiếu (`L09-4-01`)**.
- *Trực giác:* `L09-4-02` viết "Lợi tức âm giảm xác suất của hành động đã làm". Nhưng mọi lợi tức của lượt 2 đều âm mà $J$ vẫn tăng từ $1{,}41$ lên $2{,}28$. Vì sao tổng lại kéo xác suất chọn nhanh xuống: **không rút ra được (`L09-4-02`)**.
- *Chạy tay `L09-4-04`:* em ghép được cột $G_t$ với TÍNH-LỢI-TỨC và cột $\psi_t$ với HÀM-ĐIỂM nhờ tên cột. Vòng lặp qua nhiều lượt, với $\theta$ đổi giữa hai lượt, thì chưa được chạy tay.

### 3. Từng công thức chính

| Trang | Công thức | Em đọc được gì | Chỗ không rút ra được |
|---|---|---|---|
| `1-05` | mục tiêu DQN $y=R+\gamma(1-Z)\max_{a'}Q_{\theta^-}$ | phần thưởng; mặt nạ kết thúc; cực đại trên mạng mục tiêu | $\theta^-$ là gì, chép từ $\theta$ khi nào (chỉ có "đồng bộ mỗi hai bước tối ưu" ở `2-11`, "bản chép trễ" ở `2-17`) |
| `2-01` | $\beta=\mathbb E[\max\widehat Q_a]-\max q_a$ | (1) trung bình của giá trị lớn nhất được báo; (2) giá trị đúng lớn nhất; $\beta>0$ là chệch lên | trong mục tiêu DQN, $\widehat Q_a$ và $q_a$ ứng với $Q_{\theta^-}(O',a)$ và $q_*(O',a)$: trang không viết, em phải suy từ dòng "chệch $\gamma\beta$" ở `2-02` |
| `2-03` | $\beta=\max(0;\tfrac{2c-d}4)$ | khoảng cách giữa hai giá trị và độ lớn nhiễu | không cần chứng minh (là bài tập), nhưng dòng này nằm ở trang phi ví dụ, xa trang Mát–Nóng là nơi nó giải thích được |
| `2-04`, `2-06` | $\beta\ge0$; $\mathbb E[\widehat Q^B_{a^*}]\le\max q_a$ | đọc được từng bước của chuỗi bất đẳng thức | — |
| `2-08` | $y_i=R_i+\gamma(1-Z_i)Q_{\theta^-}(O'_i,a^*_i)$ | (1)(2)(3) đều có nhãn; $\tau_0$ cho $\tfrac{19}8$ | — |
| `2-11` | bước gradient (hàng 5) | — | quy tắc bước gradient của Bài 08 và việc mỗi mẫu chỉ đổi tọa độ của hành động đã làm: không có trên trang |
| `3-02` | softmax, $h=\theta^\top x(s,a)$, $x(s,a)=o(s)e_a$ | $\Lambda$, $p_{\mathrm M}$, $p_{\mathrm N}$ | $e_a$ và $x(s,a)$ chưa được giải thích ở đâu trên mặt trang (`1-08` không có hai ký hiệu này) |
| `3-04` | $J=\mathbb E[G_0]$ và hệ Bellman | đọc được; hệ số $\tfrac14$ là $\gamma\cdot\tfrac12$, suy được từ hình `1-02` | — |
| `3-06` | $\psi=\nabla\log\pi$, $\nabla\pi=\pi\psi$ | ý nghĩa từng tọa độ | vì sao cần $\psi$, và đẳng thức $\nabla\pi=\pi\psi$ để làm gì: chỉ hiểu ra ở `3-11` |
| `3-07` | $\psi=x(s,a)-\sum_b\pi x(s,b)$ | (1) đặc trưng của hành động đã làm; (2) đặc trưng trung bình | — |
| `3-08` | $\mathbb E[c\,\psi]=0$ | chứng minh một dòng | $c$ là gì và sẽ dùng vào việc gì: không nói |
| `3-09` | $p_\theta(\zeta)$, $J=\sum G_0p_\theta$ | hình tách thừa số chính sách và thừa số động lực | — |
| `3-10` | $\nabla J=\mathbb E[\sum\gamma^tG_t\psi_t]$ | (1)(2)(3) đều có nhãn | giả thiết ghi "độ dài lượt bị chặn", nhưng lượt của xe đua dài tùy ý, vậy mà trang thay số ngay trên lượt 1: không rút ra được vì sao định lý dùng được cho xe đua |
| `3-12` | $\nu^\pi_\gamma$, dạng phân bố chiếm dụng | $\nu$ và $q_\pi$ có tên | thừa số $\tfrac1{1-\gamma}$ ở đâu ra |
| `3-13` | ba cách tính $\nabla J(0)$ | hàng sai phân hữu hạn | $\tfrac{280}{289}$, $\tfrac{688}{289}$ (hàng 1); $\tfrac{70}{289}$, $\tfrac{344}{289}$ (hàng 2); $\tfrac{172}{17}$, $\tfrac{10}{17}$ (dòng "Trực quan."): không có đường tính, vì $q_\pi$ tại $\theta=0$ không có trên trang |
| `4-01` | $\theta\leftarrow\theta+\alpha\widehat g$ | (1) trọng số; (2) hàm điểm; dòng thay số ở `4-02` | — |
| `4-05` | $L=-\sum\gamma^tG_t\log\pi$ | — | dấu trừ ở đâu ra và $-\nabla L=\widehat g$: không có trên trang |
| `4-09` | Robbins–Monro | đọc được | lần chạy "1 000 lượt" thiếu điều kiện ($\alpha$, số hạt giống) |

### Cần sửa trước hết, theo thứ tự ảnh hưởng

1. `L09-1-05`, `L09-1-06`, `L09-2-07`: nói rõ một mẫu chỉ cho thấy phép cực đại chọn ô bị đánh giá cao, còn chiều chệch là chuyện kỳ vọng.
2. `L09-2-07`: viết ánh xạ "mạng trực tuyến là bản A, chọn; mạng mục tiêu là bản B, đánh giá; hai mạng không độc lập".
3. `L09-2-11`, `L09-4-04`: gắn mỗi hàng chạy tay với một dòng của listing; ghi luật cập nhật từng tọa độ.
4. `L09-3-10`: chữa mâu thuẫn giữa giả thiết "lượt bị chặn" và xe đua; thêm trực giác của chính định lý.
5. `L09-1-09`: sửa câu "đổi $\theta$ một chút"; nói vì sao bước nhảy có hại cho việc học.
6. `L09-2-14`: nói Q-learning kép khác DQN kép ở đâu.
7. `L09-3-06`: thêm động cơ của hàm điểm.
8. `L09-3-13`: thêm đường tính cho các con số.
9. `L09-4-02`: thêm đóng góp của từng bước vào $\Delta$.

---

## Mạch truyện của cả bài

| Mạch | Câu hỏi của mạch (đọc ra từ trang) | Đầu ra | Nối sang mạch sau | Nhận xét |
|---|---|---|---|---|
| 1. Mở đầu | Phép cực đại của DQN gây hại ở đâu? | hai hiện tượng có số; hai bài toán (`1-12`); câu hỏi trung tâm | `2-01` "DQN lấy cực đại trên giá trị có sai số" | Có đủ hai hiện tượng, hai ứng dụng, câu hỏi. Nhưng trang ứng dụng lộ lời giải trước bài toán, và phát biểu đầu vào/đầu ra đến muộn (`1-12`). |
| 2. Chệch dương và DQN kép | Phép cực đại chệch bao nhiêu? Sửa mục tiêu thế nào mà không thêm mạng? | $\beta\ge0$; ước lượng kép; DQN kép; Q-learning kép; phạm vi | `3-01` "Chính sách tham lam nhảy khi $\Delta$ đổi dấu" | Nối tốt. Mạch dài (20 trang, 36 phút). Đánh giá DQN kép bị tách làm hai, kẹp Q-learning kép ở giữa. |
| 3. Chính sách tham số hóa và định lý | Viết $\nabla J$ thế nào để ước lượng được từ một lượt? Câu này **không có trên trang nào**, chỉ suy được từ dòng cuối `3-05`. | softmax; $J$; hàm điểm; định lý | `4-01` "Lấy mẫu kỳ vọng của định lý bằng một lượt" | 15 trang lý thuyết liền nhau, không có trạm dừng nhắc câu hỏi của mạch. `3-12` là một nhánh rẽ: REINFORCE không dùng dạng phân bố chiếm dụng. |
| 4. REINFORCE | Lấy mẫu định lý thành thuật toán; phải trả giá gì? | REINFORCE; không chệch; phương sai; bỏ $\gamma^t$; hội tụ | `5-00` | Mạch chặt, số liệu tốt. Bài tổng hợp (d) nối lại DQN kép rất hay. |
| 5. Tổng kết | — | hai câu trả lời có điều kiện | — | Bảng phương pháp thiếu cột bảo đảm và giới hạn. Sơ đồ neo thiếu nút cải tiến. |

Thứ tự 1 → 2 → 3 → 4 → 5 hợp lý. Bài toán 1 nối thẳng vào DQN, và động cơ của bài toán 2 ("DQN kép vẫn chọn bằng cực đại", `1-12`) cần bài toán 1 được giải trước. Chỗ yếu nhất về liên kết nằm *trong* mạch 2 (DQN kép → Q-learning kép) và *trong* mạch 3 (từ sai phân hữu hạn sang hàm điểm).

---

## Góp ý theo mạch

### Mạch 1. Mở đầu

- **`L09-1-04` (Nội dung).** Luật đòi "một dòng mỗi mạch", nhưng trang chỉ có hình neo và một câu.
  - Thêm danh sách bốn dòng cạnh hình: "2. Chệch dương của phép cực đại và DQN kép", "3. Chính sách tham số hóa và định lý gradient chính sách", "4. Học trực tiếp chính sách: REINFORCE", "5. Tổng kết". Trang có trần 80 và đang ở khoảng 28.
  - Trên hình, gắn số mạch vào hai nhánh: nhánh trái "2", nhánh phải "3–4".
- **`L09-1-05`.** Không thêm câu được (35/40), nên sửa trong công thức hiển thị (không tính âm tiết):
  - đổi thành $\tC y=\tfrac{79}{32}<\tfrac{13}4=\tA2+\tB{\tfrac12}\tD{v_*(\mathrm N)}$;
  - đổi chú giải "**Nhắc lại:**" thành "$\tC{\theta^-}$: bản chép của $\theta$ ở lần đồng bộ trước · $Z$: cờ kết thúc · $O'$: quan sát kế".

  Như vậy sinh viên thấy ngay hai điều: phép cực đại chọn ô sai, và một mẫu không cho chiều chệch.
- **`L09-1-06`.** Dòng đầu nên là câu của ghi chú: "Một mẫu chưa cho chiều chệch; trên CartPole, giá trị mạng báo vượt mọi lợi tức." Giải thích CartPole ở lần dùng đầu ("bài giữ thăng bằng cột trên xe đẩy"). Bỏ "quan sát đầu $O_0$" vì hình đã có. Phải tách nhãn hình theo mục "Hình cần vẽ", nếu không trang vượt trần (46/40).
- **`L09-1-07`, `L09-1-10` (ứng dụng).** Có hai vấn đề.
  1. Nguồn (tác giả, năm) chỉ có ở ghi chú diễn giả, nên trên mặt trang ứng dụng *không có nguồn*.
  2. `1-07` giới thiệu lời giải ("DQN kép chỉ đổi dòng tính mục tiêu") trước khi bài toán được phát biểu. Nó cũng không cho thấy bài toán xuất hiện ngoài thực tế ra sao.

  Đề xuất cho `1-07`: "Trên Atari, giá trị ước lượng của DQN tăng vọt đúng lúc điểm giảm (Wizard of Wor, Asterix; van Hasselt và cộng sự 2016)". Chuyển câu này từ `2-13` lên đây; `2-13` giữ số liệu.

  Đề xuất cho `1-10`: ghi "(Silver và cộng sự 2016; Sutton và Barto 2018, §16.6)"; giải thích "mạng chính sách: mạng cho phân phối trên nước đi"; nói rõ mối nối với bài toán 2: "học từ các ván do chính nó chơi, không có mô hình của đối thủ".
- **`L09-1-08`.** Thêm chữ "tất định" theo yêu cầu: "chính sách tham lam là tất định, chỉ là “luôn chậm” hay “luôn nhanh”". Khi đó $\pi_*$ (cũng tất định, nhưng ngoài lớp này) cho thấy giới hạn đến từ lớp chính sách, không đến từ tính tất định.
- **`L09-1-09`.** Câu "Ba bước DQN … đổi $\theta$ một chút mỗi bước" sai với chính bảng của trang. Thay bằng: "Ở bước 3, $\Delta$ chỉ bằng $\tfrac3{32}$, nhưng tham lam ở Nóng đã chọn nhanh với xác suất 1." Thêm một câu nói vì sao điều này có hại: "$J$ theo $\Delta$ của chính sách tham lam là bậc thang ($2$ hay $-\tfrac23$), nên không có gradient để đi theo." Câu này rút từ bảng `1-08`. **Hình đề xuất H1** ở cuối mục góp ý.
- **`L09-1-11`.** Lời giải chỉ bác phương án A, và bằng một lý do lệch ("lớp tham lam không chứa $\pi_*$"). Nên viết: "C: $\tfrac{308}{135}>2$. A sai: ngẫu nhiên có thể tốt hơn mọi chính sách tham lam trên cùng đặc trưng. B sai: trộn hai hành động không chỉ cho trung bình của hai chính sách." Đồng thời ghi $v(\mathrm M), v(\mathrm N)$ là giá trị của chính sách này.
- **`L09-1-12`.** Bảng phát biểu bài toán tốt, nhưng đến sau cả ví dụ lẫn ứng dụng (xem phần trình tự). Nếu giữ chỗ hiện tại, nên nối dòng cuối với câu hỏi `1-11`: "… nên vẫn chỉ đạt $J\le2$, dưới $\tfrac{308}{135}$."

### Mạch 2. Chệch dương của phép cực đại và DQN kép

- **`L09-2-01` / `L09-2-02`.** Thiếu ánh xạ sang DQN. Ở `2-02`, thay dòng "Mục tiêu của $\tau_1$ … chệch $\gamma\beta=\tfrac5{32}$" bằng "$\tD{\widehat Q_a}$ đóng vai $\tD{Q_{\tC{\theta^-}}(\mathrm M,a)}$: mục tiêu của $\tau_1$ chệch $\tB\gamma\beta=\tfrac5{32}$." Số âm tiết gần như không đổi.
- **`L09-2-02` / `L09-2-03`.** Công thức $\beta=\max(0;\tfrac{2c-d}4)$ giải thích được vì sao ở Nóng $\beta=0$, nên chỗ của nó là `2-02`.
  - Đưa lên `2-02`, thay câu "Ở Nóng, hai giá trị đúng cách nhau $\tfrac{25}2$ …" bằng "Hai giá trị cách nhau $d$, nhiễu $\pm c$: $\beta=\max(0;\tfrac{2c-d}4)$; Mát $d=\tfrac34$, Nóng $d=\tfrac{25}2$."
  - Khi đó `2-03` chỉ còn một phần tử mới là phi ví dụ, và hết dồn ở 76/80.
- **`L09-2-04`.** Nên có một dòng nối lại thực tế theo khung khái niệm (định nghĩa → … → liên hệ thực tế). Lấy từ ghi chú: "Trong DQN, nhiễu là sai số của mạng mục tiêu, phụ thuộc nhau và không chắc không chệch." Trang là "Tính đúng", 46/50. Nếu không đủ chỗ, chuyển dòng này lên đầu `2-05`.
- **`L09-2-07`.** Đây là chỗ then chốt cho câu hỏi "vì sao DQN kép giải được bài toán". Thay "Hai mạng của DQN nhận hai vai." bằng "Mạng trực tuyến làm bản A, mạng mục tiêu làm bản B." **Hình H2**: đặt nhãn "bản A: chọn" / "bản B: đánh giá" lên hai hàng của `ddqn-example.svg`, cùng màu và cùng vị trí với `double-estimator-mat.svg`. Dòng cuối nên nói rõ: "DQN kép xa đúng hơn: nó bỏ ô bị đánh giá cao, không sửa sai số chung ở Nóng."
- **`L09-2-09` nằm giữa ý tưởng và listing.** Hệ quả này là tính chất của thuật toán (khi nào DQN kép trùng DQN), nên thuộc bước đánh giá. Đề xuất chuyển xuống ngay sau chạy tay `2-11`. Như vậy chạy tay cho thấy "trùng ở $t=4$, tách ở $t=5$" trước, rồi hệ quả khái quát hóa điều đó. Có một lỗi ăn khớp: mục 1.5 của storyboard ghi bảng `2-11` có bước $t=4$ "hai mục tiêu cùng $\tfrac{79}{32}$", nhưng mặt trang `2-11` bắt đầu ở $t=5$.
- **`L09-2-11` (chạy tay).**
  1. Thêm cột "Dòng" ghi số dòng của listing cho từng hàng: MỤC-TIÊU-DQN-KÉP dòng 2 và 3; 2.4.3 cho $\delta$ và bước cập nhật; 2.4.4 cho ĐỒNG-BỘ. Số trong ô không tính âm tiết.
  2. Thêm vào dòng "**Nhắc lại:**" lô $\{\tau_2,\tau'_0\}$ (bộ nhớ $N=4$, $\tau'_0$ ghi đè $\tau_0$) và luật "mỗi mẫu chỉ đổi tọa độ của hành động đã làm, nhân $o$".
  3. Thêm một fragment cuối: "DQN kép cho $\theta_{\mathrm{nh}}$ thấp hơn: ít tin vào nhanh hơn."

  Nếu vượt 40, bỏ "$k_{\mathrm{opt}}=4$: đồng bộ" khỏi hàng 5, vì cột "Dòng" đã chỉ 2.4.4.
- **`L09-2-12` (cài đặt).** Còn tên chưa giải thích: "tính xuôi" (forward pass), `gather`. Thay dòng cụt "Hàm: …" bằng lỗi cài đặt quan trọng nhất của ghi chú, cũng là một phi ví dụ của mục tiêu DQN kép: "Đọc giá trị từ mạng trực tuyến thay cho mạng mục tiêu thì lại thành phép cực đại."
- **`L09-2-13` → `L09-2-14`: chỗ chuyển đột ngột.** Giới hạn của DQN kép ($\theta^-$ là bản chép trễ, không độc lập) chỉ xuất hiện ở `2-17`, *sau* cải tiến. Vì vậy Q-learning kép được dẫn vào từ giới hạn của Q-learning một bảng, không phải từ giới hạn của thuật toán chính.
  - Cắt hàng thứ ba của bảng Atari ở `2-13` (trung vị với lượt bắt đầu từ trạng thái người chơi tạo); đưa vào đó hàng DQN kép của `2-17`: "$\tC{\theta^-}$ là bản chép trễ của $\theta$: không độc lập, không bảo đảm hết chệch lên, không bảo đảm hội tụ."
  - Mở `2-14` bằng: "Bản thứ hai cần học riêng: Q-learning kép giữ hai bảng."
  - `2-17` còn lại đánh giá Q-learning kép và dòng "mục tiêu thấp hơn không chắc đúng hơn".
  - Số trang không đổi. Giải thích luôn "điểm chuẩn hóa theo người chơi" ($100\,\%$ là mức người chơi).
- **`L09-2-14`.** Giới hạn có số của Q-learning một bảng ($\tC y=\tfrac54$) yếu. $\tfrac12$ là giá trị *thấp hơn* $q_*(\mathrm M,\mathrm{nh})=\tfrac72$, nên sinh viên không thấy chệch lên ở đâu. Nên nói đúng điều trang chứng minh được: "Một bảng vừa chọn vừa báo giá trị, đúng tình huống của phép cực đại ở Mát."
- **`L09-2-15`.** Listing nhảy từ dòng 2 sang 2.2 vì giữ số dòng của Q-learning gốc: nên hiện dòng 2.1, hoặc đánh số lại. Thêm vài chữ cho dòng 2.2: "chọn theo $Q_1+Q_2$: dùng hết thông tin của hai bảng". Đây là bước listing duy nhất chưa gắn với lý do nào.
- **`L09-2-17`.** "Hội tụ tới $q_*$ dạng bảng" là một bảo đảm nêu không kèm giả thiết. Ghi chú có điều kiện: MDP hữu hạn, ergodic, cả hai bảng cập nhật vô hạn lần, bước học Robbins–Monro. Sau khi dời hàng DQN kép lên `2-13` (theo trên) sẽ có chỗ ghi ít nhất "khi mọi cặp được cập nhật vô hạn lần, bước học Robbins–Monro". "Bộ ba bất ổn" cũng cần một dòng "**Nhắc lại:**".
- **`L09-2-18`.** Câu hỏi kiểm đúng câu chữ của `2-09`, nên gần như là nhắc lại. Nếu chuyển `2-09` xuống sau chạy tay như trên, câu hỏi nên đổi sang dạng vận dụng: "Với $C=1$, DQN kép và DQN có cho cùng $\theta$ sau bước $t=5$?" (câu tự kiểm 2 của ghi chú). **Hình H3** dùng làm hình lời giải.

### Mạch 3. Chính sách tham số hóa và định lý gradient chính sách

- **`L09-3-02`.** $e_a$ và $x(s,a)$ được dùng lần đầu ở đây mà chưa giải thích; storyboard ghi đã giải thích ở `1-08`, nhưng mặt trang `1-08` không có. Sửa ở `3-02`: "$x(s,a)=o(s)e_a$, $e_a$: vector đơn vị của $a$; sở thích trùng giá trị $Q_\theta$ của Bài 08." Câu này cũng là câu "tương tự … khác ở …" cho lớp chính sách: tham lam chọn sở thích lớn nhất với xác suất 1, softmax với xác suất $\Lambda(o|\Delta|)<1$. Hàng $\theta=(0;-\ln3)$ nên ghi "chính sách của câu hỏi mở đầu". Câu "trường hợp riêng" phải dùng đúng tên: "softmax theo sở thích tuyến tính". Trang đang dồn nhiều phần tử mới (softmax, $h$, $\Lambda$); có thể chuyển công thức $\Lambda$ vào chú giải.
- **`L09-3-03`.** Đặt lại ba mốc $\Delta$ của **H1** lên `softmax-vs-greedy.svg`. Ghi chú có giá trị softmax tại ba mốc: $0{,}5$; $0{,}547$; $0{,}008$. Sinh viên sẽ thấy cùng ba bước của Bài 08, lần này với xác suất đổi mượt. Thêm liên hệ thực tế theo khung khái niệm: "Mạng chính sách của AlphaGo là một $\pi_\theta$: $s$ là thế cờ, $a$ là nước đi."
- **`L09-3-05` → `L09-3-06`: chỗ chuyển thiếu lý do.** Câu "Trong $J$, tác tử chỉ biết công thức của $\pi_\theta$" không nói *cần* gì. Đề xuất:
  - dòng cuối `3-05` là câu hỏi của mạch: "Cần $\nabla J$ dạng kỳ vọng trên một lượt."
  - dòng đầu `3-06`: "Trong $J$, chỉ $\pi_\theta$ chứa $\theta$ và có công thức."
  - thêm vào chú giải của $\nabla\pi=\pi\psi$: "biến gradient của xác suất thành kỳ vọng".
- **`L09-3-08`.** Thêm "$c$: một số không phụ thuộc hành động". Trang `3-11` nên nhắc "$\tA{G_{<t}}$ đóng vai $c$" để sinh viên nối hai trang với nhau.
- **`L09-3-10`.** Có ba việc.
  1. **Giả thiết.** Trang ghi "độ dài lượt bị chặn" rồi thay số trên xe đua, nơi lượt dài tùy ý. Ghi chú nói rõ: xe đua không thỏa $T\le T_{\max}$, và kết luận vẫn đúng với MDP hữu hạn, $\gamma<1$ (Sutton và cộng sự 2000). Sửa giả thiết thành "phần thưởng bị chặn; lượt bị chặn, hoặc MDP hữu hạn với $\gamma<1$". Thêm "miền hỗ trợ không đổi theo $\theta$" (softmax thỏa). Hàng tương ứng ở `5-01` sửa giống hệt.
  2. **Trực giác.** Định lý chưa có trực giác của chính nó; dòng "Trực quan." ở `3-13` nói về đóng góp của Nóng so với Mát. Bỏ dòng thay số $t=0$ của `3-10`, vì nó trùng hàng 0 của `4-04`. Dùng chỗ trống cho: "Trực quan. Mỗi bước tăng xác suất của hành động đã làm, theo lợi tức sau bước đó."
  3. Nếu bỏ dòng thay số, đưa nó thành fragment ở `3-13`, để công thức trung tâm vẫn có dòng thay số.
- **`L09-3-12` và `L09-3-13`.** Hàng 2 và dòng "Trực quan." của `3-13` dùng $q_\pi$ tại $\theta=0$, nhưng giá trị này không có trên trang. Có hai cách:
  - (a) thêm vào `3-12` (31/40) một dòng $\tD{q_\pi}=(\tfrac{29}{17};\tfrac{19}{17};\tfrac2{17};-10)$, rồi viết hàng Nóng của `3-13` dưới dạng $\tfrac4{17}\cdot\tfrac12\bigl(\tfrac2{17}+10\bigr)\cdot2$;
  - (b) nếu tác giả đồng ý, bỏ `3-12` khỏi phần giảng: REINFORCE không dùng dạng này, và `3-13` giữ hai hàng (Bellman, sai phân hữu hạn). Tiết kiệm được một trang cho các đề xuất về trình tự.

  Các đạo hàm riêng $\tfrac{280}{289}$, $\tfrac{688}{289}$ cần ít nhất một dòng đường tính (storyboard tự ghi ở mục 8, điểm 4).

### Mạch 4. Học trực tiếp chính sách: REINFORCE

- **`L09-4-01`.** Thêm "**Nhắc lại:** Monte Carlo gradient (Bài 07) hồi quy giá trị về $G_t$ sau khi hết lượt." Thêm "Không có phép cực đại ở mục tiêu lẫn bước chọn" để nối lại câu hỏi trung tâm.
- **`L09-4-02`.** **Hình H4** (thác nước đóng góp vào $\Delta$) đặt dưới bảng như một fragment. Hình trả lời câu "lợi tức đều âm mà $J$ vẫn tăng".
- **`L09-4-04`.** Bảng gần như lặp `4-02`; chạy tay chưa động tới vòng lặp và tới chú thích "▷ cùng θ" của listing. Đề xuất:
  - thêm cột "Hàm con" (TÍNH-LỢI-TỨC, HÀM-ĐIỂM), đưa từ ghi chú diễn giả lên mặt trang;
  - thêm một fragment cuối: "Lượt kế tiếp chạy với $\theta=(\tfrac18;-\tfrac18)$; mọi $\psi_t$ tính lại tại $\theta$ mới."

  Không cần số mới.
- **`L09-4-05`.** Thêm "$-\nabla L=\widehat g$; giá trị của $L$ không đo chất lượng chính sách" (ghi chú, Nhận xét 09.24).
- **`L09-4-06`.** Phi ví dụ chưa có số. Ghi chú (Tình huống 09.2) có sẵn: tại $\theta=(\tfrac34;-\tfrac34)$, kỳ vọng trên lượt cũ là $\approx1{,}75$ ở tọa độ đầu, còn gradient đúng là $\approx-0{,}094$, tức ngược chiều. **Hình H5**.
- **`L09-4-07`.** "Lượt ngắn" trên hình chưa được định nghĩa trên trang; thêm "lượt ngắn: nhanh ở Mát rồi nhanh ở Nóng". Câu kết luận nên ở dạng so sánh: "độ lệch chuẩn $2{,}355$, gấp $1{,}6$ lần độ lớn $1{,}43$ của gradient". Thay dòng cụt "Nguồn: …" bằng một câu đủ nghĩa.
- **`L09-4-09`.** Ghi điều kiện của lần chạy: "$\alpha=\tfrac1{32}$, trung bình 6 hạt giống, dưới đỉnh $2{,}29$ của lớp".
- **`L09-4-10`.** Lời giải chưa bác phương án B, phương án dễ nhầm nhất. Thêm: "B sai: $\alpha$ nhỏ chỉ làm $J$ tăng theo kỳ vọng; $27\,\%$ số lượt vẫn đi ngược hướng, dù $\alpha$ nhỏ đến đâu."
- **`L09-4-13`.** Hàng (a) viết "$\pm(0{,}1824;\,0{,}8176;\,1{,}9051)$", sinh viên không giải mã được. Viết ba vector riêng: $\psi(\mathrm M,\mathrm{ch})=(0{,}1824;-0{,}1824)$, $\psi(\mathrm M,\mathrm{nh})=(-0{,}8176;0{,}8176)$, $\psi(\mathrm N,\mathrm{nh})=(-1{,}9051;1{,}9051)$. Hàng (d) là liên kết tốt giữa hai nửa bài; nên giữ.

### Mạch 5. Tổng kết

- **`L09-5-02`.** Bảng dùng cột "Điều kiện dừng" (hết $T_{\mathrm{env}}$ bước…), một cột không mang thông tin. Luật đòi các cột **quy tắc cập nhật, dữ liệu dùng, bảo đảm, giới hạn**. Thay "Điều kiện dừng" bằng "Bảo đảm" và "Giới hạn", rồi bỏ dòng "Giới hạn: …" bên dưới để giữ dưới 80.

  | Hàng | Bảo đảm | Giới hạn |
  |---|---|---|
  | DQN kép | hướng giảm chệch do chọn | bản chép trễ; vẫn chọn bằng cực đại (mở bài toán 2) |
  | Q-learning kép | hội tụ dạng bảng, có điều kiện | chỉ dạng bảng; có thể chệch xuống |
  | REINFORCE | không chệch; tới điểm dừng với Robbins–Monro | phương sai lớn; lượt chỉ dùng một lần (mở "đường cơ sở") |

  Mỗi giới hạn khi đó dẫn tới bước kế tiếp.
- **`L09-5-03` / hình neo.** Theo luật, sơ đồ neo là chuỗi "bài toán → thuật toán chính → cải tiến", nhưng `anchor-max-deck.svg` không có Q-learning kép. Thêm nút "Q-learning kép: hai bảng học riêng" dưới DQN kép, và một nút nét đứt "phương sai lớn → đường cơ sở" dưới REINFORCE (không ghi số bài). Câu trả lời về mục tiêu nên nêu đủ điều kiện cho thuật toán thật: "… không chệch lên khi hai bản độc lập; DQN kép dùng bản chép trễ nên chỉ giảm chệch có hướng."
- **`L09-5-04`.** Cả ba câu đều là câu khái niệm. Nên thay hoặc thêm một câu vận dụng kiểm một giả thiết, ví dụ: "Dùng chính sách ε-tham lam theo $Q_\theta$ làm $\pi_\theta$ trong REINFORCE thì bước nào của chứng minh hỏng?" Câu này kiểm tính khả vi và hàm điểm.
- **`L09-5-06`.** "Bài 10: …" ghi số hiệu bài sau trên mặt trang (xem Câu hỏi cho tác giả).

### Hình đề xuất

- **H1, `greedy-jump-delta.svg` (`L09-1-09`, thay hoặc kèm bảng).**
  - Trục ngang $\Delta$ từ $-3$ đến $1$; trục đứng "xác suất chọn nhanh ở Nóng" từ 0 đến 1.
  - Đường bậc thang: 0 khi $\Delta<0$, 1 khi $\Delta>0$, chấm rỗng $\tfrac12$ tại 0 ghi "đồng hạng".
  - Ba chấm đánh dấu: "$t=2$" tại $\Delta=0$; "$t=3$: nhanh" tại $\Delta=\tfrac3{32}$; "$t=4$: chậm" tại $\Delta=-\tfrac{153}{64}\approx-2{,}39$.
  - Một ngoặc nhỏ giữa $0$ và $\tfrac3{32}$ ghi "đổi rất ít".
  - Hai giá trị $\tfrac3{32}$ và $-\tfrac{153}{64}$ là số mới, suy từ các $\theta$ của ghi chú; cần vai kiểm độ chính xác soát lại.
- **H2, sửa `ddqn-example.svg` (`L09-2-07`).** Nhãn hàng "bản A: chọn" (trực tuyến) và "bản B: đánh giá" (mục tiêu), đúng màu và vị trí như `double-estimator-mat.svg`, để sinh viên nhận ra cùng một sơ đồ.
- **H3, `sync-timeline.svg` (lời giải `L09-2-18`, hoặc `L09-2-17`).**
  - Trục $t=1\dots5$, hai làn "$\theta$" và "$\theta^-$".
  - $\theta$ đổi ở mỗi bước tối ưu: $(\tfrac14;\tfrac14)$, $(\tfrac38;\tfrac{15}{32})$, $(\tfrac38;-\tfrac{129}{64})$, $(\tfrac{61}{128};-\tfrac{751}{512})$.
  - $\theta^-$ là bậc thang, chỉ nhảy ở vạch tím "đồng bộ" sau $t=3$ và $t=5$.
  - Nhãn "$t=4$: trùng DQN", "$t=5$: tách".
  - Hình cho thấy "bản chép trễ" và Hệ quả 09.7 cùng lúc. Số lấy từ bảng của Ví dụ 09.6.
- **H4, thác nước đóng góp vào $\Delta$ (`L09-4-02`).**
  - Ba cột có dấu: "$t=0$, chậm ở Mát" $+\tfrac12$; "$t=1$, nhanh ở Mát" $-\tfrac32$; "$t=2$, nhanh ở Nóng" $-5$.
  - Cột tổng $-6$, mũi tên "$\times\alpha$" tới "$\Delta=-\tfrac32$".
  - Số có trong ghi chú, ngay sau Ví dụ 09.11.
- **H5, phi ví dụ trên đường $J$ (`L09-4-06`).**
  - Dùng lại `j-softmax-curve.svg`, đặt điểm $\Delta=-\tfrac32$ (đã qua đỉnh $-1{,}27$).
  - Hai mũi tên ngược nhau: "đúng: về đỉnh" (nhỏ, sang phải) và "lượt cũ: xa đỉnh" (sang trái).
  - Số lấy từ Tình huống 09.2.
- **H6, chấm điểm Atari (`L09-2-13`).**
  - Ba hàng (trung vị, trung bình, trung vị khởi đầu từ người chơi); mỗi hàng hai chấm, DQN màu xám và DQN kép màu đậm: $93{,}5/114{,}7$; $241{,}1/330{,}3$; $47{,}5/88{,}4$.
  - Vạch đứng $100\,\%$ ghi "mức người chơi".
  - Nếu cắt hàng thứ ba theo đề xuất ở mạch 2, hình còn hai hàng.

---

## Kiểm trình tự NT-RL-14 (mười bước)

| Bước | Bài toán 1 → DQN kép → Q-learning kép | Bài toán 2 → REINFORCE |
|---|---|---|
| 1 bài toán | `1-05` hiện tượng; phát biểu đầu vào/đầu ra ở `1-12` ⚠ | `1-08`; phát biểu ở `1-12` ⚠ |
| 2 ví dụ | `1-06` CartPole ✓ | `1-09` ✓ (câu "đổi một chút" sai) |
| 3 ứng dụng có nguồn | `1-07` ⚠ nguồn không trên mặt trang; nêu lời giải, không nêu bài toán | `1-10` ⚠ nguồn không trên mặt trang; tên chưa giải thích |
| 4 tính chất | `2-01`–`2-06` ✓ | `3-01`–`3-13` ✓, nhưng là mạch riêng ⚠ |
| 5 ý tưởng + cập nhật tính tay | `2-07` ✓ (`2-08` định nghĩa; `2-09` tính chất chen vào ⚠) | `4-01`, `4-02` ✓ |
| 6 listing + chạy tay hiện dần | `2-10`, `2-11` ✓ (hàng không gắn dòng listing) | `4-03`, `4-04` ✓ (chỉ một lượt) |
| 7 cài đặt | `2-12` ✓ | `4-05` ✓ |
| 8 đánh giá | `2-13` + `2-17` ⚠ tách đôi, phần phạm vi đứng sau cải tiến | `4-06`–`4-09` ✓ |
| 9 cải tiến | Q-learning kép `2-14`–`2-17`, vòng rút gọn ✓; không thành mạch riêng ⚠; động cơ không đến từ giới hạn của DQN kép ⚠ | không có (đường cơ sở thuộc Bài 10) → Câu hỏi cho tác giả |
| 10 câu hỏi, bài tập | `2-18`, `2-19` ✓ | `3-14`/`3-15`, `4-10`/`4-11`; tổng hợp `4-12`/`4-13` có lời giải, cuối mạch nội dung cuối ✓ |

Storyboard (mục 1.5) đặt lại bước 9 thành "giới hạn có số của công cụ trước". Đó không phải bước 9 của NT-RL-14 (cải tiến); ở bảng trên, các giới hạn ấy được xem là một phần của bước 5.

**Điểm trừ của "Mạch dẫn dắt" do lệch trình tự, cách sửa nằm trong luật:**

1. **Ứng dụng nêu lời giải trước bài toán, và không có nguồn trên trang** (`1-07`, `1-10`). Sửa: ứng dụng cho thấy bài toán xuất hiện ngoài thực tế (giá trị tăng vọt ở Atari; AlphaGo học từ ván tự chơi), kèm tác giả và năm trên mặt trang.
2. **Phát biểu bài toán (`1-12`) đứng sau ví dụ và ứng dụng.** Sửa: chuyển `1-12` lên ngay sau `1-09`, trước `1-07` và `1-10`. Muốn vậy phải đổi chỗ các trang ứng dụng: thứ tự 1-05, 1-06, 1-08, 1-09, 1-12, 1-07, 1-10, 1-11, 1-13. Một cách nhẹ hơn: giữ thứ tự, nhưng mở `1-05` và `1-08` bằng một dòng "Bài toán 1/2: …".
3. **`2-09` nằm giữa ý tưởng và listing.** Sửa: chuyển xuống sau chạy tay `2-11`, làm trang đầu của bước đánh giá.
4. **Đánh giá DQN kép bị tách quanh cải tiến; cải tiến không nảy ra từ giới hạn của thuật toán chính** (`2-13` → `2-14`, `2-17`). Sửa: như mục `2-13`/`2-14` ở trên, số trang không đổi.
5. **Cấu trúc mạch.** Luật viết "mỗi bài toán một mạch 'tính chất + thuật toán chính', tiếp theo một mạch 'cải tiến'". Bài 09 gộp tính chất, thuật toán chính và cải tiến của bài toán 1 vào một mạch, và tách tính chất với thuật toán chính của bài toán 2 thành hai mạch. Cách sửa trong luật:
   - tách `2-14`–`2-17` thành mạch "Cải tiến: Q-learning kép", kèm trang tiêu đề, câu hỏi riêng, và Bài tập 09.12 (Sarsa kỳ vọng kép, đúng chủ đề học kép); mạch 2 nhận một bài tập của ghi chú (09.3 hoặc 09.4);
   - gộp mạch 3 và 4 (bớt một trang tiêu đề), chuyển `3-15` vào bài tập về nhà;
   - số trang giữ ở khoảng 70.

   Cái giá sư phạm là một mạch rất dài (khoảng 60 phút). Vì vậy tác giả nên quyết định (xem câu hỏi 2); điểm trừ ở đây giữ nhẹ.
6. **Trang "Nội dung" không có một dòng mỗi mạch** (`1-04`).
7. **`3-12` không đẩy câu hỏi của mạch 3 thêm bước nào** (tùy chọn bỏ, xem trên).

---

## Kiểm yêu cầu của tác giả và luật mặt trang

- **Bìa:** không có luận điểm ✓; tên dài 20 âm tiết ✓. "tách chọn khỏi đánh giá" hơi cụt với người mới (thiếu tân ngữ), chỉ là góp ý nhỏ.
- **Khóa trang tiêu đề mạch:** đều là kiến thức thu được ✓.
- **Khung khái niệm:**
  - liên hệ thực tế của "độ chệch của phép cực đại" và "chính sách tham số hóa" nằm ở mạch 1, *trước* định nghĩa, và không được nối lại sau tính chất (sửa ở `2-04`, `3-03`);
  - "hàm mục tiêu" không có phi ví dụ trên mặt trang (mục tiêu hồi quy $y_i$ chỉ có ở ghi chú diễn giả);
  - "mục tiêu DQN kép" không có phi ví dụ (đề xuất ở `2-12`).
- **"Trường hợp riêng":** `2-06` ✓, `2-09` ✓. `3-02` cần đúng tên "softmax theo sở thích tuyến tính".
- **Nhãn ngoài danh sách được phép:**
  - "Phi ví dụ:" (`2-03`, `3-03`, `3-08`, `4-06`);
  - "Điều kiện:" (`2-13`); "Nguồn:" (`4-07`); "Hàm:" (`2-12`); "Điều khiển:" / "Học:" (`3-01`);
  - "Kết luận và chứng minh" (`2-06`); "Bổ đề 09.18:" viết nội dòng (`3-09`);
  - "Câu hỏi trung tâm:" (`1-13`, `5-03`).

  Sửa: viết thành câu đủ nghĩa ("Ước lượng tất định … không là ví dụ: nó vi phạm …"), hoặc dùng "**Lưu ý:**", "**Kết luận:**" + "**Chứng minh.**".
- **Cụm cụt:** "Lượt 1, lượt 2:" (`1-02`), "Lượt 1:" (`3-10`, `4-08`), "Trên xe đua:" (`3-05`), "Xe đua:" (`3-12`), và các nhãn ở mục trên.
- **Tên chưa giải thích ở lần dùng đầu:**
  - mạch 1: CartPole (`1-06`); "gradient chính sách", "mạng chính sách" (`1-10`); mạng mục tiêu và đồng bộ (`1-05`);
  - mạch 2: "tính xuôi", `gather` (`2-12`); "điểm chuẩn hóa theo người chơi" (`2-13`); "bộ ba bất ổn" (`2-17`); $U$ trong listing `2-10`;
  - mạch 3–4: $e_a$, $x(s,a)$ (`3-02`); Monte Carlo gradient (`4-01`); "lượt ngắn" (`4-07`).
- **Quá 4 ký hiệu nội dòng:** `2-04`, `2-06`, `3-08`, `1-02`. Sửa: đưa giả thiết vào một công thức hiển thị (mỗi trang được tối đa 2).
- **Quá 1 phần tử mới:** `2-03` (phi ví dụ + $\beta(c,d)$), `3-02`, `3-09`, `3-12`.
- **Giả thiết phải đúng như ghi chú:**
  - `3-10` và `5-01` (lượt bị chặn so với xe đua) cần sửa;
  - `2-17` (hội tụ của Q-learning kép thiếu điều kiện) cần sửa;
  - `2-06` (hai bản độc lập) ✓; `4-06` (lượt do $\pi_\theta$ hiện tại sinh) ✓; phạm vi DQN kép ✓.
- **Ranh giới:** với Bài 08 ✓ (chỉ nhắc lại; `1-05` nên nhắc thêm $\theta^-$). Với Bài 10: chỉ gọi tên "đường cơ sở" ✓, nhưng `5-06` ghi "Bài 10:".
- **Ăn khớp nội bộ storyboard:** mục 1.5 nói `2-11` có bước $t=4$, mặt trang thì không.

---

## Câu hỏi cho tác giả

*(Các điểm dưới đây không tính vào điểm.)*

1. **Bài toán 2 không có bước cải tiến (NT-RL-14, bước 9).** Cải tiến tự nhiên của REINFORCE là đường cơ sở, mà đường cơ sở thuộc Bài 10, và ghi chú không có cải tiến nào khác. Tác giả xác nhận Bài 09 để REINFORCE không có cải tiến, chỉ nêu "phương sai lớn" như một giới hạn mở?
2. **Chia mạch cho bài toán 2.** Tác giả có chấp nhận chia bài toán 2 thành "tính chất" (mạch 3) và "thuật toán chính" (mạch 4), khác câu chữ của NT-RL-14? Nếu không, cách sửa ở điểm trừ 5 ra một mạch khoảng 60 phút.
3. **Dòng nối bài sau ở `5-06`.** Storyboard dẫn NT15 ("dòng nối bài sau"), còn quyết định của điều phối viên cấm nêu tên hay số hiệu bài sau trên mặt trang. Dòng nối có được ghi "Bài 10", hay chỉ giữ liên kết với chữ "Hướng tiếp: đường cơ sở giảm phương sai của gradient chính sách"?
4. **Nhãn "Phi ví dụ:".** Tác giả yêu cầu khung có phi ví dụ, nhưng danh sách nhãn không có "Phi ví dụ:". Có muốn thêm nhãn này vào danh sách? Nếu không, mọi phi ví dụ phải viết thành câu.
5. **"Câu hỏi trung tâm:" hay "Câu hỏi:".** NT11 nói trang "Vấn đề trung tâm" chỉ có hộp "Câu hỏi:". Hai trang `1-13`, `5-03` đang dùng "Câu hỏi trung tâm:". Tác giả có cho phép biến thể này?
6. **Gọi Q-learning kép là "cải tiến".** Về lịch sử, Q-learning kép (2010) có trước DQN kép (2016). Tác giả đồng ý trình bày nó là "cải tiến" theo nghĩa "bản thứ hai học riêng, gần độc lập hơn"? Đây là cách dẫn mà điểm trừ 4 đề xuất.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy rõ vì sao cần hai bài toán (vượt cận 100 trên CartPole; $\tfrac{308}{135}>2$), nhưng vẫn cần kiến thức ngoài trang để hiểu vì sao "đổi đột ngột" có hại (`1-09`) và vì sao một mục tiêu thấp hơn giá trị đúng vẫn minh họa "chệch lên" (`1-05`, `2-07`). |
| Hiểu trực quan thuật toán | 7,5 | Giữa mốc 7 và 8: kể được các bước và lý do của REINFORCE, nhưng lý do của DQN kép thiếu ánh xạ bản A/B và tính không độc lập (`2-07`), chạy tay không gắn dòng listing (`2-11`, `4-04`), và Q-learning kép chưa có điểm khác so với DQN kép (`2-14`). |
| Mạch dẫn dắt | 7 | Mốc 7: các trang đúng, nhưng có chỗ chuyển đột ngột và lệch trình tự: ứng dụng lộ lời giải và thiếu nguồn (`1-07`, `1-10`), đánh giá DQN kép tách quanh cải tiến (`2-13` → `2-14`), sai phân hữu hạn sang hàm điểm thiếu lý do (`3-05` → `3-06`). |
| Trực quan hóa | 8 | Mốc 8: các hình mang ý chính (Mát–Nóng, ước lượng kép, đường $J$, thừa số quỹ đạo, dòng thời gian, ba bước), nhưng bước nhảy tham lam, lịch đồng bộ, đóng góp từng bước và phi ví dụ lượt cũ vẫn viết bằng chữ hoặc bảng. |
| Liên kết ví dụ–toán | 8 | Mốc 8: gần như mọi công thức có dòng thay số trên xe đua, còn ánh xạ $\widehat Q_a\leftrightarrow Q_{\theta^-}$ (`2-01`), bước gradient (`2-11`) và các số của `3-13` (thiếu $q_\pi$) chưa có nghĩa hay đường tính trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: mỗi kết quả chính có dòng chứng minh hoặc ý tưởng chứng minh, nhưng định lý gradient chính sách thiếu trực giác của chính nó (`3-10`), và giả thiết "lượt bị chặn" mâu thuẫn với ví dụ. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: dòng đổi của DQN kép gắn với ước lượng kép; các dòng của REINFORCE gắn với định lý và điều kiện "lượt do $\pi_\theta$ sinh"; chỉ bước chọn theo $Q_1+Q_2$ của Q-learning kép (`2-15`) chưa gắn với tính chất nào. |
