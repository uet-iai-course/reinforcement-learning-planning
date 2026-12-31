# Nhận xét của Claude CLI (thay Codex): storyboard toàn bài "toàn bài", Bài 09 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-09/storyboard.md` tại `16a5b32` cộng thay đổi chưa commit; 67 trang (L09-2-20, L09-3-15, L09-4-11, L09-4-12, L09-4-13, L09-5-01, L09-5-02, L09-1-13, L09-5-03, L09-1-03, L09-2-14, L09-2-18, L09-1-05, L09-1-06, L09-2-01, L09-2-06, L09-2-07, L09-1-08, L09-1-11, L09-3-01, L09-3-08, L09-3-14, L09-3-09, L09-3-13, L09-4-01, L09-2-02, L09-2-04, L09-2-05, L09-2-11, L09-2-17, L09-2-19, L09-3-02, L09-3-04, L09-3-07, L09-3-10, L09-3-11, L09-4-02, L09-4-04, L09-4-06, L09-4-08, L09-4-10, L09-5-06, L09-1-12, L09-1-09, L09-1-07, L09-1-10, L09-2-15, L09-3-05, L09-2-08, L09-2-09, L09-2-10, L09-2-16, L09-4-03, L09-2-13, L09-4-05, L09-4-09, L09-1-02, L09-2-03, L09-3-03, L09-3-06, L09-3-12, L09-4-07, L09-1-04, L09-2-00, L09-3-00, L09-4-00, L09-5-00).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-toan-bai-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,29).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của Bài 09, phần kế hoạch chung (câu hỏi trung tâm, bảng mạch, danh sách trang): tệp `storyboard-chung.md`. Đây là kịch bản lập trước khi dựng trang chiếu. Nhận xét mạch truyện của cả bài: thứ tự các mạch, câu hỏi và đầu ra của từng mạch, liên kết giữa các mạch.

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
# Nhận xét storyboard Bài 09: DQN kép và gradient chính sách (bản v2, 2026-12-31)

Tôi đã đọc `storyboard-chung.md`, mục "Mặt trang" và hình dự kiến trong `storyboard-cac-mach.md`, và đối chiếu số liệu, giả thiết với `ghi-chu.md`. Tôi tính lại mọi bảng chạy tay: `1-05`, `2-07`, `2-11`, `2-12`, `2-17`, `3-13`, `4-02`, `4-04`, `4-08`, `4-13`. Mọi số đều khớp ghi chú.

---

## Kể lại như sinh viên

*(Chỉ dùng mục "Mặt trang" và hình dự kiến.)*

### 1. Ý đồ của bài

DQN của Bài 08 dùng phép cực đại trên giá trị do mạng báo ở hai chỗ. Chỗ thứ nhất là mục tiêu bootstrap. Ở đó phép cực đại nhặt ô bị báo cao: mạng mục tiêu báo $\tfrac{15}{16}$ cho nhanh ở Nóng, trong khi giá trị đúng là $-10$. Trên CartPole, giá trị mạng báo ($108{,}5$) vượt cận $100$ của mọi lợi tức. Chỗ thứ hai là bước chọn hành động. Trên đặc trưng mức nóng, chính sách tham lam chỉ có "luôn chậm" ($J=2$) hay "luôn nhanh" ($J=-\tfrac23$), và hành động ở Nóng lật khi $\Delta$ đổi dấu. Một chính sách ngẫu nhiên trên cùng đặc trưng thì đạt $\tfrac{308}{135}\approx2{,}28$. Bài đi từ hai hiện tượng này tới hai cách sửa: tách chọn khỏi đánh giá (ước lượng kép → DQN kép → Q-learning kép), và học trực tiếp một chính sách khả vi (định lý gradient chính sách → REINFORCE).

**Chỗ không rút ra được từ trang chiếu:**
- **`L09-1-05`: "chệch lên" mà mục tiêu lại thấp hơn mục tiêu đúng.** Bản v2 hiện thẳng $\tfrac{79}{32}<\tfrac{13}4$ trên trang. Câu chốt "Cực đại chọn ô có sai số dương lớn nhất" lại đọc như một quy tắc chung, và quy tắc đó sai: phép cực đại chọn ước lượng lớn nhất, không chọn sai số lớn nhất. Trang không nói một mẫu chưa cho chiều chệch, còn chiều chệch là chuyện kỳ vọng. Em đọc xong thấy mâu thuẫn rõ hơn bản cũ.
- **`L09-1-09`: vì sao "đổi đột ngột" có hại cho việc học.** Câu đầu sai đã được sửa, và bảng có thêm cột $\Delta$. Câu kết vẫn chỉ tả hiện tượng ("xác suất nhảy giữa 0 và 1"). Ý "$J$ theo $\Delta$ là bậc thang, không có gradient để đi theo" không có trên trang.
- **`L09-1-08`: chữ "tất định".** Yêu cầu của mạch mở đầu là "chỉ chọn được chính sách tất định". Mặt trang không có chữ này, dù mục "Thay đổi sau vòng 1" ghi là đã thêm.

### 2. Từng phương pháp và thuật toán

**Ước lượng kép** (`L09-2-05`, `L09-2-06`)
- *Ý tưởng:* một bản chọn hành động, một bản độc lập khác báo giá trị của hành động đó.
- *Các bước:* bản A tìm hành động có ước lượng lớn nhất, rồi đọc giá trị của chính hành động đó trong bản B.
- *Vì sao giải được vấn đề:* nhiễu của bản A chỉ quyết định cột nào được đọc. Số đọc ra không mang nhiễu đó, nên kỳ vọng bằng giá trị đúng của hành động được chọn, và không vượt giá trị đúng lớn nhất. Ở Mát được $\tfrac{53}{16}$, thay cho $\tfrac{61}{16}$ của phép cực đại.
- *Khác phép cực đại:* phép cực đại là trường hợp riêng $B=A$.
- Kể lại đầy đủ được.

**DQN kép** (`L09-2-07` → `L09-2-14`)
- *Ý tưởng:* giữ nguyên DQN; mạng trực tuyến làm bản A, chọn hành động ở $O'$; mạng mục tiêu làm bản B, báo giá trị. Ánh xạ này nay có trên `2-07` và lặp lại ở `2-10`. Đây là chỗ sửa quan trọng nhất của v2.
- *Các bước:*
  - mỗi bước môi trường: chọn hành động ε-tham lam, lưu mẫu, sang quan sát kế (hay đầu lượt mới);
  - đến lượt tối ưu: rút lô; với mỗi mẫu, nếu kết thúc thì mục tiêu là phần thưởng, nếu không thì mạng trực tuyến chọn $a^*$, mạng mục tiêu đọc giá trị của $a^*$;
  - đi một bước gradient, rồi đồng bộ theo lịch.
- *Chạy tay (`2-11`, `2-12`):* cột "Dòng" giúp em nối từng hàng với listing. Có ba chỗ em phải đoán:
  - $\tfrac18=\tfrac\alpha2$ cần $\alpha=\tfrac14$ và lô hai mẫu, nhưng $\alpha=\tfrac14$ không có trên trang nào của DQN kép;
  - "$\tau'_0$ đè $\tau_0$" cần sức chứa $N=4$, mà số này không có trên trang;
  - nhãn "con 2", "con 3" không có lời giải thích.
- *Vì sao giải được vấn đề:* kể được qua ánh xạ A/B. Nhưng ở `2-07`, em thấy mục tiêu DQN kép ($\tfrac{76}{32}$) *xa* mục tiêu đúng ($\tfrac{104}{32}$) hơn DQN ($\tfrac{79}{32}$). Trang không nói DQN kép bỏ đúng ô bị báo cao, còn sai số của ô chậm vẫn giữ nguyên. Em chỉ gỡ được thắc mắc này ở `2-18`.
- *Trường hợp riêng (`2-09`):* trang viết "$\theta^-=\theta$ ở $t=4$", nhưng `2-11` lại ghi "sau $t=4$, $\theta\ne\theta^-$". Lịch đồng bộ ($C=2$, $k_{\mathrm{opt}}$) chỉ xuất hiện ở `2-12`. **Không rút ra được từ trang chiếu (`L09-2-09`)** vì sao ở $t=4$ hai mạng trùng nhau.
- *Khác DQN:* chỉ đổi dòng 2.4.2. Kể lại được.

**Q-learning kép** (`L09-2-15` → `L09-2-18`)
- *Ý tưởng:* hai bảng; một đồng xu chọn bảng được cập nhật; bảng đó chọn hành động ở trạng thái kế, bảng kia đánh giá. Sơ đồ `double-q-cross-slide.svg` kể đúng điều này.
- *Khác DQN kép:* nay có trên trang ("bản thứ hai là một bảng học riêng, không là bản chép trễ").
- *Vì sao chọn hành động theo $Q_1+Q_2$:* **không rút ra được (`L09-2-16`)**.
- *Giới hạn của Q-learning một bảng (`2-15`):* trang cho $y=\tfrac54$ mà không so với số nào. Em hiểu "một bảng làm hai vai", nhưng không thấy chệch lên bằng số.

**Sai phân hữu hạn** (`L09-3-05`): nhích từng tọa độ một đoạn $\epsilon$, đo lại $J$, rồi chia hiệu cho $\epsilon$. Cách này cần $d+1$ giá trị $J$, mỗi giá trị trung bình trên nhiều lượt, và sai số bị nhân $\tfrac1\epsilon$. Kể lại được.

**REINFORCE** (`L09-4-01` → `L09-4-09`)
- *Ý tưởng:* không biết $p$ thì không tính được kỳ vọng của định lý; một lượt của chính sách hiện tại cho một mẫu của gradient, và thuật toán đi một bước theo mẫu đó.
- *Các bước:* sinh một lượt theo $\pi_\theta$; tính lợi tức ngược từ cuối lượt; cộng $\gamma^tG_t\psi_t$ tại cùng $\theta$; cộng $\alpha\widehat g$ vào $\theta$; chạy lượt mới. Sơ đồ vòng và listing khớp nhau.
- *Vì sao giải được vấn đề:* định lý nói gradient là kỳ vọng của đúng tổng ấy (`4-06`), và thuật toán không dùng phép cực đại ở đâu.
- *Trực giác (`4-02`):* cột "góp vào $\widehat g_{\mathrm{nh}}-\widehat g_{\mathrm{ch}}$" trả lời được câu "lợi tức đều âm mà $J$ vẫn tăng". Bước chậm đẩy $\Delta$ lên $\tfrac12$, hai bước nhanh kéo xuống $-\tfrac32$ và $-5$, nên xác suất chọn nhanh giảm. Kể lại được.
- *Khác Monte Carlo gradient:* nay có câu so sánh ở `4-03`. Kể lại được.
- *Vòng lặp nhiều lượt (`4-04`):* bảng chỉ cho $\Delta=-\tfrac14$, không cho $\theta$ mới, không cho thấy lượt kế chạy với $\theta$ mới. Chú thích "▷ cùng θ" và dòng 2.4 của listing chưa được chạy tay. Một phần không rút ra được.

### 3. Từng công thức chính

| Trang | Công thức | Em đọc được gì | Chỗ không rút ra được |
|---|---|---|---|
| `1-05` | $y=R+\gamma(1-Z)\max Q_{\theta^-}$ | phần thưởng; mặt nạ; cực đại trên mạng mục tiêu; dòng thay số $\tfrac{79}{32}$ | $\theta^-$ là bản chép trễ của $\theta$: chỉ đoán được từ "chưa học từ $\tau_3$"; chiều chệch (xem mục 1) |
| `2-01`, `2-02` | $\beta=\mathbb E[\max\widehat Q_a]-\max q_a$ | (1) trung bình của cực đại báo về, (2) cực đại đúng; Mát $\tfrac5{16}$, Nóng $0$ trên hình | $\widehat Q_a$ đóng vai $Q_{\theta^-}(\mathrm M,a)$: suy được từ dòng "$\tau_1$ chệch $\gamma\beta$", với một bước nhảy nhỏ |
| `2-05`, `2-06` | $\mathbb E[\widehat Q^B_{a^*}]\le\max q_a$ | chuỗi đẳng thức, "vì độc lập" | — |
| `2-08` | $y_i=R_i+\gamma(1-Z_i)Q_{\theta^-}(O'_i,a^*_i)$ | ba số hạng có nhãn; $\tfrac{19}8$ trên $\tau_0$ | — |
| `2-12` | bước gradient theo tọa độ | $\theta_a\mathrel{+}=\tfrac18\delta$ | $\alpha=\tfrac14$, $\lvert B\rvert=2$ không có trên trang |
| `3-02` | softmax, $h=\theta^\top x$, $x=o\,e_a$ | $\Lambda$, $p_{\mathrm M}$, $p_{\mathrm N}$, bảng hai $\theta$ | $e_a$ chưa được giải thích (`e_k` chỉ xuất hiện ở `3-05`) |
| `3-04` | $J=\mathbb E[G_0]$, hệ Bellman | hệ số $\tfrac14=\gamma\cdot\tfrac12$ suy được từ hình `1-02` | — |
| `3-06`, `3-07` | $\psi=\nabla\log\pi$; $\psi=x-\sum\pi x$ | vì sao cần $\psi$ ("tổng có trọng số $\pi$ vẫn là kỳ vọng"); (1) đặc trưng của $a$, (2) đặc trưng trung bình | — |
| `3-08`, `3-11` | $\mathbb E[c\psi]=0$; $G_0=G_{<t}+\gamma^tG_t$ | $c$ có nghĩa; $G_{<t}$ đóng vai $c$ | — |
| `3-10` | $\nabla J=\mathbb E[\sum\gamma^tG_t\psi_t]$ | ba nhãn; giả thiết nay có nhánh MDP hữu hạn, $\gamma<1$ | trực giác của chính định lý phải ghép từ `3-06` và `4-02` |
| `3-12` | dạng $\nu^\pi_\gamma$ | bảng $q_\pi$, $\nu$ tại $\theta=0$ | thừa số $\tfrac1{1-\gamma}$ bù cho $(1-\gamma)$ trong $\nu$: suy được, nhưng trang không nói |
| `3-13` | ba cách tính | hàng chiếm dụng tính lại được từ bảng `3-12` | $-\tfrac{280}{289}$, $-\tfrac{688}{289}$ (hàng 1) vẫn không có đường tính |
| `4-01`, `4-02` | $\theta\leftarrow\theta+\alpha\widehat g$ | (1) lợi tức chiết khấu, (2) hướng tăng xác suất; dòng thay số $(3;-3)$ | — |
| `4-05` | $L=-\sum\gamma^tG_t\log\pi$ | $-\nabla L=\widehat g$ | — |
| `4-09` | Robbins–Monro | đọc được | lần chạy dùng $\alpha=\tfrac1{32}$ *cố định*, tức là nằm ngoài giả thiết vừa nêu; trang không nói điều đó |

### Cần sửa trước hết

1. `L09-1-05`, `L09-1-08`, `L09-1-09`: ba câu mà mục "Thay đổi" ghi là đã làm nhưng chưa có trên mặt trang.
2. `L09-2-09` ("ở $t=4$") và `L09-2-11`/`L09-2-12` ($\alpha$, $\lvert B\rvert$, $N$).
3. `L09-2-07`: một câu nói vì sao mục tiêu thấp hơn mà vẫn là cách sửa.
4. `L09-4-04`: chạy tay chưa tới bước cập nhật $\theta$ và lượt kế.
5. `L09-2-16` ($Q_1+Q_2$) và `L09-3-02` ($e_a$).

---

## Đề xuất của lần trước đã được thực hiện đến đâu

| Đề xuất v1 | Trang | Trạng thái | Nhận xét |
|---|---|---|---|
| Danh sách năm mạch trên trang Nội dung | `1-04` | **làm tốt** | danh sách có liên kết, cạnh hình neo |
| Một mẫu chưa cho chiều chệch | `1-05`, `1-06` | **làm một phần, có hại** | thêm "$<\tfrac{13}4$" nhưng thiếu câu giải thích, nên mâu thuẫn lộ hơn; câu chốt khái quát sai (xem trên) |
| Giải thích CartPole | `1-06` | làm tốt | |
| Ứng dụng nêu bài toán ngoài thực tế | `1-07` | làm tốt | câu Asterix và Wizard of Wor đúng ý |
| Nguồn trên mặt trang ứng dụng | `1-07`, `1-10` | **chưa làm** | tác giả và năm vẫn chỉ ở ghi chú diễn giả; xem điểm trừ D1 |
| "tất định" | `1-08` | **mục Thay đổi ghi đã làm; mặt trang chưa có** | |
| Sửa câu "đổi $\theta$ một chút" | `1-09` | làm tốt | câu nối mới và cột $\Delta$ |
| Vì sao bước nhảy có hại | `1-09` | **mục Thay đổi ghi đã làm; mặt trang chưa có** | |
| Ánh xạ bản A/B sang hai mạng | `2-07`, `2-10` | **làm tốt** | lỗ hổng lớn nhất của v1 đã được vá |
| Cột "Dòng" trong chạy tay; quy tắc cập nhật từng tọa độ | `2-11`, `2-12` | làm tốt, còn thiếu số | tách hai trang là hợp lý; thiếu $\alpha$, $\lvert B\rvert$, $N$ |
| Phi ví dụ cài đặt "đọc ở mạng trực tuyến lại thành cực đại" | `2-13` | làm tốt | |
| Đưa "chép trễ" lên trước cải tiến | `2-14` | làm tốt | câu cuối `2-14` dẫn sang `2-15` |
| Q-learning kép khác DQN kép ở đâu | `2-15` | làm tốt | |
| Lý do chọn theo $Q_1+Q_2$; đánh số dòng listing | `2-16` | một phần | đánh số đã sửa; lý do chưa có |
| Giả thiết hội tụ của Q-learning kép | `2-18` | một phần | có "vô hạn lần, Robbins–Monro"; thiếu "MDP hữu hạn, ergodic" của ghi chú |
| Câu hỏi vận dụng $C=1$ | `2-19` | làm tốt | |
| $e_a$, tên đầy đủ "softmax theo sở thích tuyến tính" | `3-02` | **chưa làm** | mục 1.8 ghi đã giải thích $e_a$ ở `3-02`, nhưng mặt trang không có |
| Đặt ba mốc $\Delta$ của Bài 08 lên hình softmax; liên hệ AlphaGo | `3-03` | chưa làm | |
| Lý do chuyển từ sai phân hữu hạn sang hàm điểm | `3-05` → `3-06` | làm tốt | câu "tổng có trọng số $\pi$ vẫn là kỳ vọng" |
| $c$ và nối $G_{<t}$ với $c$ | `3-08`, `3-11` | làm tốt | |
| Giả thiết "lượt bị chặn hoặc MDP hữu hạn, $\gamma<1$" | `3-10`, `5-01` | làm tốt | |
| Trực giác của chính định lý | `3-10` | bác bỏ (trần 40/40) | lý do chấp nhận được; xem đề xuất thay thế ở mạch 3 |
| Bảng $q_\pi$ cho `3-13` | `3-12` | làm tốt | |
| Đường tính của hai đạo hàm theo $p$ | `3-13` | chưa làm | |
| Monte Carlo gradient có nghĩa | `4-03` | làm tốt | |
| Đóng góp của từng bước vào $\Delta$ | `4-02`, `4-04` | **làm tốt** | dạng cột bảng thay cho hình thác nước H4, đủ ý |
| Chạy tay chạm vòng lặp | `4-04` | chưa làm | trang còn ở 18/40 |
| $-\nabla L=\widehat g$; "lượt ngắn"; điều kiện lần chạy | `4-05`, `4-07`, `4-09` | làm tốt | |
| Số cho phi ví dụ lượt cũ | `4-06` | chưa làm | |
| Bác phương án nhiễu hấp dẫn nhất | `4-10` | một phần | câu hỏi mới tốt; lời giải không bác A ("tăng, vì không chệch") |
| Ba hàm điểm có dấu | `4-13` | làm tốt | |
| Cột "Bảo đảm" | `5-02` | bác bỏ (C9: trang 73/80) | **lý do chưa thuyết phục**: thay cột "Điều kiện dừng" bằng "Bảo đảm" thì không thêm cột nào |
| Nút cải tiến trên sơ đồ neo | `5-03` | chưa làm | mục 1.11 còn ghi rõ "không có khối Q-learning kép", trái TB32 |
| Câu vận dụng trong tự kiểm tra | `5-04` | làm tốt | |
| Bỏ "Bài 10" khỏi mặt trang | `5-06` | làm tốt | |
| Đổi chỗ `1-12`, `2-09`; bỏ `3-12` | — | chờ tác giả | xem điểm trừ D2, D3 |

**Lỗi ăn khớp nội bộ storyboard cần sửa:**
- Mục "Thay đổi sau vòng 1" (B, mạch 1) và mục 1.8 ghi các thay đổi ở `1-05`, `1-08`, `1-09`, `3-02` mà mục "Mặt trang" không có. Người dựng deck sẽ dựng theo "Mặt trang", nên các thay đổi này sẽ mất.
- Bảng mạch (mục 2) ghi mạch 2 là 36 phút, mạch 4 là 28 phút; mục 6 ghi 37 và 27.
- Mục 1.5, bước 6, chỉ ghi `2-11`, thiếu `2-12`.
- Mục 1.10: `danh-gia` của `dqn-kep` chỉ có `2-14`, trong khi phạm vi của DQN kép nằm ở `2-18`, trang này lại mang `data-thuat-toan="q-learning-kep"`.

---

## Mạch truyện của cả bài

| Mạch | Câu hỏi (đọc ra từ trang) | Đầu ra | Nối sang mạch sau | Nhận xét |
|---|---|---|---|---|
| 1. Mở đầu | Phép cực đại gây hại ở đâu? | hai hiện tượng có số; $\tfrac{308}{135}>2$; hai bài toán; câu hỏi trung tâm | `1-13` → `2-01` "Mục tiêu DQN chứa cực đại." | Mạch tốt hơn v1. Còn ba chỗ: chiều chệch ở `1-05`; tác hại của bước nhảy ở `1-09`; phát biểu bài toán (`1-12`) đứng sau ví dụ và ứng dụng. |
| 2. Chệch dương và DQN kép | Mục tiêu nào không chệch lên, và DQN kép đạt tới đâu? | $\beta\ge0$; ước lượng kép; DQN kép; Q-learning kép; phạm vi (`2-18`) | `2-20` → `3-01` "Tham lam nhảy khi $\Delta$ đổi dấu." | Mạch chặt hơn: "chép trễ" nay dẫn vào cải tiến. Mạch dài (21 trang, 37 phút). Câu trả lời cho vế "tới đâu" nằm ở `2-18`, sau cải tiến. |
| 3. Chính sách tham số hóa và định lý | Viết $\nabla J$ để ước lượng được từ một lượt? | softmax; $J$; hàm điểm; định lý; kiểm ba cách | `3-15` → `4-01` "Không biết $p$, … một lượt cho một mẫu." | Chỗ chuyển `3-05` → `3-06` đã có lý do. Câu hỏi của mạch vẫn không được nêu thành câu ở đầu mạch; sinh viên chỉ ghép được nó từ `3-05` và `3-06`. |
| 4. REINFORCE | Một lượt cho bước nào; chệch, dao động, tốn kém bao nhiêu? | REINFORCE; không chệch; phương sai; bỏ $\gamma^t$; hội tụ; bài tổng hợp | `4-13` → `5-00` | Mạch mạnh nhất của bài. Chạy tay chưa tới vòng lặp. |
| 5. Tổng kết | — | hai câu trả lời có điều kiện; bảng phương pháp | `5-06` "đường cơ sở" | Bảng phương pháp thiếu "Bảo đảm"; sơ đồ neo thiếu nút cải tiến. |

Thứ tự 1 → 2 → 3 → 4 → 5 hợp lý. Động cơ của bài toán 2 ("DQN kép vẫn chọn bằng phép cực đại", `1-12`) cần bài toán 1 được giải trước. Liên kết hai nửa được khép lại ở câu (d) của bài tổng hợp (`4-13`).

---

## Kiểm trình tự NT-RL-14 (mười bước)

| Bước | Bài toán 1 → DQN kép → Q-learning kép | Bài toán 2 → REINFORCE |
|---|---|---|
| 1 bài toán | `1-05` hiện tượng; đầu vào/đầu ra ở `1-12` ⚠ | `1-08`; `1-12` ⚠ |
| 2 ví dụ | `1-06` ✓ | `1-09` ✓ |
| 3 ứng dụng có nguồn | `1-07` ✓ bài toán; ⚠ nguồn không trên mặt trang | `1-10` ⚠ nguồn; "mạng chính sách" chưa giải thích |
| 4 tính chất | `2-01`–`2-06` ✓ | `3-01`–`3-13` ✓ (mạch riêng ⚠) |
| 5 ý tưởng + cập nhật tính tay | `2-07`, `2-08` ✓; `2-09` (tính chất) chen trước listing ⚠ | `4-01`, `4-02` ✓ |
| 6 listing + chạy tay hiện dần | `2-10` → `2-11`, `2-12` ✓ | `4-03` → `4-04` ✓ (chỉ một lượt) |
| 7 cài đặt | `2-13` ✓ | `4-05` ✓ |
| 8 đánh giá | `2-14` ✓ chi phí, Atari; phạm vi và hội tụ ở `2-18`, sau cải tiến ⚠ | `4-06`–`4-09` ✓ chệch, phương sai, điểm dừng, chi phí |
| 9 cải tiến | Q-learning kép `2-15`–`2-18`, vòng rút gọn ✓; cùng mạch với thuật toán chính ⚠ | không có → Câu hỏi cho tác giả |
| 10 câu hỏi, bài tập | `2-19`, `2-20` ✓ | `3-14`/`3-15`, `4-10`/`4-11`; tổng hợp `4-12`/`4-13`, lời giải cuối mạch nội dung cuối ✓ |

**Điểm trừ của "Mạch dẫn dắt" do lệch trình tự (cách sửa nằm trong luật):**

- **D1. Ứng dụng không có nguồn trên mặt trang** (`1-07`, `1-10`). Cả hai trang còn chỗ:
  - `1-07` (31/40): thêm "(van Hasselt, Guez và Silver 2016)";
  - `1-10` (32/40): thêm "(Sutton và Barto 2018, §16.6)". Đây là nguồn mà ghi chú dùng; chốt C5 không cản.
- **D2. Phát biểu bài toán (`1-12`) đứng sau ví dụ và ứng dụng.** Không cần đổi trang. Câu nối của `1-05` có thể nêu luôn bài toán: thay "Mạng mục tiêu chưa học từ $\tau_3$." bằng "Bài toán 1: một mục tiêu không chệch lên khi giá trị có sai số." `1-08` làm tương tự với bài toán 2. Như vậy bước 1 đứng trước bước 2. `1-12` giữ vai trang so sánh và câu nối hai nửa.
- **D3. `2-09` (tính chất) chen giữa ý tưởng và listing**, mà lại dùng "$t=4$" trước khi lịch đồng bộ xuất hiện. Có hai cách:
  - chuyển `2-09` xuống ngay sau `2-12`, làm trang đầu của bước đánh giá. Khi đó "$t=4$" đã có nghĩa, vì hàng 2.4.4 của `2-12` cho lịch đồng bộ;
  - nếu giữ chỗ cũ, viết "ngay sau một lần đồng bộ, $\theta^-=\theta$" thay cho "ở $t=4$".
- **D4. Đánh giá DQN kép bị tách quanh cải tiến** (`2-14` → `2-15`…`2-18`). Phần "không bảo đảm hết chệch lên, không bảo đảm hội tụ" đứng sau Q-learning kép. Nhẹ hơn v1, vì "chép trễ" đã ở `2-14`. Muốn sửa hẳn thì chuyển hàng DQN kép của bảng `2-18` lên `2-14` (53/80). `2-18` khi đó chỉ còn Q-learning kép và câu "mục tiêu thấp hơn không chắc đúng hơn".
- **D5. Cấu trúc mạch lệch câu chữ NT-RL-14.** Bài toán 1 gộp tính chất, thuật toán chính và cải tiến vào một mạch; bài toán 2 tách tính chất với thuật toán chính thành hai mạch. Cách sửa trong luật: tách `2-15`–`2-18` thành mạch "Cải tiến: Q-learning kép", với câu hỏi riêng và Bài tập 09.12 (Sarsa kỳ vọng kép, hợp chủ đề). Cách này cần một trang tiêu đề và một trang bài tập cho mạch DQN kép, tức là thêm hai trang. Muốn ở trong trần 72 phải bỏ một trang (vd. chuyển bảng $q_\pi$ của `3-12` vào `3-13`, vì số trong ô bảng không tính). Điều phối viên đã chốt giữ năm mạch (C1), nên điểm trừ giữ nhẹ; xem Câu hỏi cho tác giả.
- **D6. Sơ đồ neo không có cải tiến** (`1-04`, `5-03`; mục 1.11). TB32 đòi chuỗi bài toán → thuật toán chính → cải tiến. Thêm nút "Q-learning kép" (4 âm tiết) dưới "DQN kép", nối bằng mũi tên "bản học riêng".

---

## Góp ý theo mạch

### Mạch 1. Mở đầu
- **`1-05`:** thay câu chốt bằng "Cực đại nhặt ô nhanh bị báo cao; một mẫu chưa cho chiều chệch." (khoảng 39/40). Thêm vào chú giải "**Nhắc lại:**" mục "$\tC{\theta^-}$: bản chép $\theta$ ở lần đồng bộ trước". Nếu vượt trần, bỏ câu nối "Mạng mục tiêu chưa học từ $\tau_3$", vì chú giải đã nói điều đó.
- **`1-08`:** đổi thành "Vì $o(s)>0$, chính sách tham lam là tất định: chỉ “luôn chậm” hay “luôn nhanh”." (+3, khoảng 36/40).
- **`1-09`:** đặt hình H1 (xem dưới) cạnh bảng. Câu kết đổi thành "Xác suất chọn nhanh nhảy theo dấu của $\Delta$, nên $J$ của chính sách tham lam là bậc thang: không có gradient để đi theo." (khoảng 40/40; nhãn hình không tính).
- **`1-10`:** giải thích "mạng chính sách: mạng cho xác suất của từng nước đi"; nêu mối nối với bài toán 2: "học từ các ván do chính nó chơi". Nếu chạm trần, bỏ câu "Gradient chính sách chỉnh $\theta$…", vì `3-05` sẽ định nghĩa lại.
- **`1-11`:** lời giải bác được A. Hiểu nhầm của B chỉ còn ở ghi chú diễn giả. Trang ở 30/40, nên thêm được "B sai: chính sách này khác luôn chậm ở cả hai trạng thái."

### Mạch 2. Chệch dương của phép cực đại và DQN kép
- **`2-02`:** thay "Mục tiêu của $\tau_1$ … chệch $\gamma\beta=\tfrac5{32}$" bằng "$\tD{\widehat Q_a}$ đóng vai $\tD{Q_{\tC{\theta^-}}(\mathrm M,a)}$: mục tiêu của $\tau_1$ chệch $\tB\gamma\beta=\tfrac5{32}$." Số âm tiết gần như không đổi. Sinh viên khỏi phải suy ánh xạ.
- **`2-07`:** câu đầu lặp ý câu thứ hai. Thay bằng "DQN kép bỏ ô nhanh bị báo cao; trên mẫu này mục tiêu vẫn dưới giá trị đúng." Câu này chặn trước thắc mắc khi đọc bảng $\tfrac{76}{32}<\tfrac{79}{32}<\tfrac{104}{32}$.
- **`2-09`:** xem D3.
- **`2-11`, `2-12`:**
  - ô hàng 2.2 ghi "bộ nhớ đầy, $N=4$: LƯU-MẪU ghi $\tau'_0$ đè $\tau_0$";
  - "con 2" đổi thành "MỤC-TIÊU dòng 2";
  - "**Nhắc lại:**" của `2-12` đổi thành "$\alpha=\tfrac14$, lô hai mẫu: mỗi mẫu cộng $\tfrac18\delta$ vào tọa độ của hành động, vì $o(\mathrm M)=1$";
  - thêm fragment cuối ở `2-12`: "DQN kép cho $\theta_{\mathrm{nh}}$ thấp hơn DQN: ít tin vào nhanh hơn."
- **`2-13`:** "tính xuôi" đổi thành "tính xuôi (forward pass)". Thay cụm "`gather` trên mạng mục tiêu" bằng câu đủ nghĩa: "mạng mục tiêu chỉ đọc giá trị của $a^*$, không nhận gradient".
- **`2-14`:**
  - "Điều kiện: cùng siêu tham số…" là nhãn ngoài danh sách. Viết thành câu: "Hai thuật toán dùng cùng siêu tham số đã chỉnh cho DQN."
  - "Điểm chuẩn hóa theo người chơi" là tên chưa giải thích (xem Câu hỏi 4).
- **`2-15`:** mục tiêu $\tfrac54$ không chứng tỏ chệch lên. Câu kết nên nói đúng điều trang chứng tỏ: "Một bảng vừa chọn vừa báo giá trị, như phép cực đại ở Mát."
- **`2-16`:** thêm chú thích `▷ dùng thông tin của cả hai bảng` vào dòng 2.2.1. Chữ trong `<pre>` không tính, nên không tốn âm tiết. Đây là bước listing duy nhất chưa gắn với lý do.
- **`2-18`:** thêm "MDP hữu hạn, ergodic" vào ô Q-learning kép (73 → khoảng 78/80), cho đúng giả thiết của ghi chú. "Robbins–Monro" xuất hiện lần đầu ở đây, trước `4-09`. Cần một dòng "**Nhắc lại:**" hoặc một chú giải ngắn.

### Mạch 3. Chính sách tham số hóa và định lý gradient chính sách
- **`3-02`:**
  - thay "$o(\mathrm M)=1$, $o(\mathrm N)=2$" (đã có ở `1-02`) bằng "$e_a$: vector đơn vị của $a$";
  - câu cuối viết đúng tên: "Softmax theo sở thích tuyến tính là trường hợp riêng của chính sách tham số hóa.";
  - người viết đo lại (khoảng 38–40/40). Nếu còn chỗ, thêm "$h(s,a,\theta)$ trùng $\tD{Q_\theta(o,a)}$ của Bài 08". Câu này nối thẳng với chính sách tham lam ở `1-08`.
- **`3-03`:** sửa hình `softmax-vs-greedy-slide.svg` (H1′ dưới đây): đặt ba mốc $\theta$ của Bài 08 lên đường softmax. Sinh viên thấy "đổi đột ngột" của `1-09` được giải quyết ngay trên hình.
- **`3-04`:** "Xe đua, hệ Bellman, $J=v(\mathrm M)$:" là cụm cụt. Viết lại: "Trên xe đua, $J=\tD{v_{\pi_\theta}(\mathrm M)}$ là nghiệm của hệ Bellman:"
- **`3-10`:** "Lượt 1:" là cụm cụt. Dòng "Trực quan." đã bị bác vì trần. Có thể đổi chú giải "(3) hàm điểm" thành "(3) hướng tăng xác suất của $A_t$", đúng như chú giải của `4-01`, và bỏ "Lượt 1:" để bù. Khi đó ba nhãn tự kể được trực giác của định lý.
- **`3-12`:** "Thêm giả thiết: …" viết thành "**Giả thiết:** thêm $\mathcal S$, $\mathcal A$ hữu hạn." Thêm một chú giải: "$\tfrac1{1-\gamma}$ bù cho hệ số $(1-\gamma)$ trong $\nu^\pi_\gamma$" (ghi chú có câu này).
- **`3-13`:** hai đạo hàm theo $p$ cần ít nhất một dòng đường tính, hoặc một chỉ dẫn "lấy đạo hàm hệ Bellman của `3-04` theo $p_{\mathrm M}$, $p_{\mathrm N}$". Không có đường tính thì hàng này là "con số phải tin". Hàng chiếm dụng đã tự kiểm được, nên ít nhất phép so sánh vẫn đứng vững.

### Mạch 4. REINFORCE
- **`4-04` (18/40):** thêm hàng hiện dần 7: "dòng 2.4: $\theta=(\tfrac18;-\tfrac18)$; lượt kế sinh theo $\theta$ này, mọi $\psi_t$ tính lại". Đây là chỗ duy nhất chạy tay chạm tới vòng lặp và chú thích "cùng θ".
- **`4-06`, `4-08`:** `4-06` ở 50/50, nên đưa số của phi ví dụ vào bảng `4-08` (23/40): thêm hàng "lượt cũ của $\theta=0$, giữ $\gamma^t$" tại $(\tfrac34;-\tfrac34)$, tọa độ đầu $\approx1{,}75$, so với $\nabla J\approx-0{,}094$ (Tình huống 09.2). Một bảng khi đó cho cả hai phi ví dụ của "không chệch". Tọa độ thứ hai đối dấu, như mọi $\psi$ trên đặc trưng này.
- **`4-09`:** nói rõ $\alpha=\tfrac1{32}$ là bước học cố định, nằm ngoài giả thiết Robbins–Monro của chính trang. Nếu chạm 50, bỏ "thường là cực đại địa phương".
- **`4-10`:** lời giải nên bác A: "A sai: không chệch nói về kỳ vọng, còn một lượt vẫn có thể đi ngược." Để giữ trần, rút phương án thành "tăng" · "giảm" · "không đổi". Hình lời giải H3 (dưới đây) cho thấy cùng ý mà không tốn âm tiết.

### Mạch 5. Tổng kết
- **`5-02`:** thay cột "Điều kiện dừng" bằng "Bảo đảm": "giảm chệch do chọn, không bảo đảm số" · "hội tụ dạng bảng, có điều kiện" · "không chệch; tới điểm dừng". Số âm tiết gần như không đổi. Giới hạn của Q-learning kép, "chỉ dạng bảng", không mở bước nào. Có thể đổi thành "có thể chệch xuống", cho khớp `2-18`.
- **`5-03`:** sơ đồ neo thêm nút cải tiến (D6) và một nút nét đứt "đường cơ sở" dưới REINFORCE.

### Hình đề xuất

- **H1, `greedy-jump-slide.svg` (`1-09`, cạnh bảng):**
  - trục ngang $\Delta$ từ $-2{,}5$ đến $0{,}5$; trục đứng "xác suất chọn nhanh ở Nóng", từ 0 đến 1;
  - đường bậc thang: 1 khi $\Delta>0$, 0 khi $\Delta<0$, chấm rỗng $\tfrac12$ tại 0 ghi "đồng hạng";
  - ba chấm "$t=2$" ($\Delta=0$), "$t=3$" ($\tfrac3{32}$, ở mức 1), "$t=4$" ($-\tfrac{153}{64}$, ở mức 0);
  - ngoặc giữa $0$ và $\tfrac3{32}$ ghi "đổi rất ít".
- **H1′, sửa `softmax-vs-greedy-slide.svg` (`3-03`):** cùng ba mốc $\Delta$ đặt lên đường softmax, nhãn $0{,}5$; $0{,}547$; $0{,}008$ (ghi chú, đoạn sau Ví dụ 09.3). Trục cần mở tới $-2{,}5$. H1 và H1′ thành một cặp: cùng ba $\theta$, một bên nhảy, một bên mượt.
- **H2, `sync-timeline-slide.svg` (fragment lời giải `2-19`, 32/40):**
  - trục $t=1\dots5$, hai làn "$\theta$" và "$\theta^-$";
  - $\theta$ đổi ở mỗi bước tối ưu;
  - $\theta^-$ là bậc thang, chỉ nhảy ở vạch tím "đồng bộ" sau $t=3$ và $t=5$;
  - nhãn "$t=4$: trùng DQN", "$t=5$: tách"; thêm một làn nét đứt "$C=1$: luôn trùng".
  - Hình gỡ chỗ "ở $t=4$" của `2-09` và minh họa luôn lời giải.
- **H3, lời giải `4-10`:** dùng lại `j-softmax-curve-slide.svg`, đặt điểm $\Delta=-\tfrac32$, cạnh đỉnh $-1{,}27$. Hai mũi tên: "lượt 2" dài sang trái, "kỳ vọng" ngắn sang phải.

---

## Kiểm yêu cầu của tác giả và luật mặt trang

- **Bìa:** không có luận điểm ✓.
- **Khóa trang tiêu đề mạch:** đều là kiến thức thu được ✓.
- **Khung khái niệm:**
  - phi ví dụ có ở `2-03`, `2-06`, `2-09`, `3-03`, `3-04`, `3-08`, `4-06`, `4-08` ✓;
  - liên hệ thực tế của "chính sách tham số hóa" và "độ chệch của phép cực đại" vẫn chỉ ở mạch 1, trước định nghĩa, và không được nối lại sau tính chất (xem `3-03`).
- **"Trường hợp riêng":** `2-06` ✓, `2-09` ✓ (cần sửa "$t=4$"), `3-13` ✓. `3-02` chưa dùng đúng tên "softmax theo sở thích tuyến tính".
- **Nhãn và cụm cụt:**
  - nhãn ngoài danh sách: "Điều kiện:" (`2-14`), "Thêm giả thiết:" (`3-12`), "Quy tắc chuỗi:" (`3-13`);
  - cụm cụt: "Lượt 1:" (`3-10`, `4-08`), "Xe đua, hệ Bellman, …:" (`3-04`);
  - "chính sách đều" (`1-02`) chưa được giải thích.
- **Tên ở lần dùng đầu:** $e_a$ (`3-02`); "tính xuôi", `gather` (`2-13`); "mạng chính sách" (`1-10`); "điểm chuẩn hóa theo người chơi" (`2-14`); "Robbins–Monro" (`2-18`).
- **Giả thiết đúng như ghi chú:**
  - `3-10`, `5-01` ✓; `2-06` (hai bản độc lập) ✓; `4-06` (lượt do $\pi_\theta$ hiện tại sinh) ✓;
  - phạm vi DQN kép ở `2-18` ✓;
  - `2-18` thiếu "MDP hữu hạn, ergodic";
  - `4-09` có lần chạy nằm ngoài giả thiết mà không ghi.
- **Ranh giới:** với Bài 08 ✓. Với Bài 10, chỉ gọi tên "đường cơ sở" ✓.
- **Mật độ:** mười trang ở trần hoặc cách trần một âm tiết. Các đề xuất trên đã ghi số đo ước lượng; người viết đo lại bằng `deck_lint.py`. Vài trang vẫn quá 4 ký hiệu nội dòng (`1-02`, `2-04`, `2-06`, `3-08`).

---

## Câu hỏi cho tác giả

*(Các điểm dưới đây không tính vào điểm.)*

1. **Bài toán 2 không có cải tiến (bước 9).** Cải tiến tự nhiên của REINFORCE là đường cơ sở, mà đường cơ sở thuộc Bài 10. Tác giả xác nhận để REINFORCE không có cải tiến, chỉ nêu "phương sai lớn" như một giới hạn mở?
2. **Cấu trúc mạch (D5).** Giữ năm mạch theo C1, hay tách "Cải tiến: Q-learning kép" thành mạch riêng (thêm hai trang, bỏ một trang)?
3. **Nhãn "Phi ví dụ:".** Khung khái niệm đòi phi ví dụ, nhưng danh sách nhãn được phép không có nhãn này. Thêm "Phi ví dụ:" vào danh sách, hay viết mọi phi ví dụ thành câu?
4. **"Điểm chuẩn hóa theo người chơi" (`2-14`).** Yêu cầu "mọi tên được giải thích" đụng với chốt C5 (không thêm nội dung ngoài ghi chú). Có thêm một câu định nghĩa vào ghi chú để mặt trang được giải thích, hay đổi tiêu đề cột thành "điểm so với người chơi"?
5. **Cột "Điều kiện dừng" (`5-02`).** NT15 có cột này, còn TB32 đòi "bảo đảm". Đề xuất ở trên thay cột này bằng "Bảo đảm". Tác giả có đồng ý bỏ "Điều kiện dừng" khỏi bảng của bài nhiều thuật toán?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy rõ vì sao cần hai bài toán; mục Kể lại vẫn cần kiến thức ngoài trang ở `1-05` (mục tiêu dưới giá trị đúng mà gọi là chệch lên) và `1-09` (vì sao bước nhảy có hại). |
| Hiểu trực quan thuật toán | 8 | Mốc 8: ánh xạ bản A/B (`2-07`) và cột đóng góp (`4-02`) cho biết vì sao hai thuật toán chính chạy được; còn bước cập nhật DQN kép thiếu $\alpha$, $\lvert B\rvert$ (`2-12`), bước chọn theo $Q_1+Q_2$ không có lý do (`2-16`), và vòng lặp REINFORCE chưa được chạy tay (`4-04`). |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: các chỗ chuyển chính đã có lý do; còn lệch trình tự ở `1-12` (bài toán sau ví dụ), `2-09` (tính chất chen trước listing, "$t=4$" chưa có nghĩa), đánh giá DQN kép tách quanh cải tiến, sơ đồ neo thiếu cải tiến, và ba thay đổi ghi trong mục Thay đổi chưa lên mặt trang. |
| Trực quan hóa | 8 | Mốc 8: hình mang ý chính và có thêm hai sơ đồ thuật toán; bước nhảy tham lam (`1-09`), lịch đồng bộ (`2-09`) và phi ví dụ lượt cũ (`4-06`) vẫn viết bằng chữ hoặc bảng. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: gần như mọi số hạng có dòng thay số trên xe đua, và bảng $q_\pi$ làm `3-13` tự kiểm được; còn $\alpha$ ở `2-12`, hai đạo hàm theo $p$ ở `3-13` và $e_a$ ở `3-02` chưa có nghĩa hay đường tính trên trang. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: mỗi kết quả chính có dòng chứng minh hoặc ý tưởng chứng minh, giả thiết đã khớp ví dụ; định lý gradient chính sách vẫn chưa có trực giác của chính nó trên `3-10`, sinh viên phải ghép từ `3-06` và `4-02`. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: dòng đổi của DQN kép gắn với ước lượng kép, các dòng của REINFORCE gắn với định lý và điều kiện "lượt do $\pi_\theta$ sinh"; chỉ dòng 2.2.1 (chọn theo $Q_1+Q_2$) của `2-16` chưa gắn với tính chất nào. |
