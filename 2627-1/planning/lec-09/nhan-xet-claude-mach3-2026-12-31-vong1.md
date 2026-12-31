# Nhận xét của Claude CLI (thay Codex): mạch 3 "Chính sách tham số hóa và định lý gradient chính sách", Bài 09 (2027-01-01)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-09-double-dqn-va-gradient-chinh-sach.html` tại `ea96c3e` cộng thay đổi chưa commit; 16 trang (L09-3-00, L09-3-01, L09-3-02, L09-3-03, L09-3-04, L09-3-05, L09-3-06, L09-3-07, L09-3-08, L09-3-09, L09-3-10, L09-3-11, L09-3-12, L09-3-13, L09-3-14, L09-3-15).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Chính sách tham số hóa và định lý gradient chính sách" (mạch 3) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-09-double-dqn-va-gradient-chinh-sach.html#/3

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

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 16 trang của phần này, đúng thứ tự trình chiếu (L09-3-00, L09-3-01, L09-3-02, L09-3-03, L09-3-04, L09-3-05, L09-3-06, L09-3-07, L09-3-08, L09-3-09, L09-3-10, L09-3-11, L09-3-12, L09-3-13, L09-3-14, L09-3-15), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
Tệp `cac-mach-khac.md` chứa chữ trên mặt trang của các mạch khác trong bài, đúng thứ tự. Sinh viên đã học các mạch trước trước khi đến phần này; dùng tệp này để biết những gì đã được dạy (ký hiệu, ví dụ, số liệu, thuật toán) và vai trò của phần này trong cả bài. Chỉ nhận xét và chấm điểm phần này.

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
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Hiểu trực quan thuật toán; Mạch dẫn dắt; Trực quan hóa; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán. "Ý đồ của mạch" và "Hiểu trực quan thuật toán" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mặt trang (ảnh và chữ trên trang). "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.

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
# Báo cáo góp ý mạch 3: Chính sách tham số hóa và định lý gradient chính sách (L09-3-00 đến L09-3-15)

## Kể lại như sinh viên

*Phần này viết theo vai một sinh viên chỉ đọc 16 trang chiếu, sau khi đã học mạch 1 và mạch 2.*

### 1. Ý đồ của phần này

Ở mạch mở đầu, em thấy chính sách tham lam theo $Q$ trên đặc trưng mức nóng chỉ có hai dạng: "luôn chậm" ($J=2$) hoặc "luôn nhanh" ($J=-\tfrac23$). Nó đổi hành động đột ngột khi $\Delta$ đổi dấu. Trong khi đó, một chính sách ngẫu nhiên đạt $J\approx2{,}28$. Vì vậy mạch này đặt ra việc học thẳng một chính sách khả vi $\pi_\theta$ bằng cách tăng theo gradient của $J$. Muốn vậy phải tính được $\nabla J$ khi tác tử không biết mô hình.

Mạch đi qua các bước sau:
- định nghĩa chính sách tham số hóa và chính sách softmax;
- hàm mục tiêu $J$ và đường $J(\Delta)$;
- cách tính thô bằng sai phân hữu hạn, đắt và nhiễu;
- hàm điểm và kỳ vọng của nó bằng 0;
- xác suất quỹ đạo, rồi định lý gradient chính sách cùng ý tưởng chứng minh;
- kiểm định lý bằng ba cách tính $\nabla J(0)$ trên xe đua.

### 2. Các phương pháp xuất hiện

Mạch này không có listing. REINFORCE nằm ở mạch 4. Em kể các cách tính và mô hình chính sách mà mạch dùng.

**a) Chính sách softmax (L09-3-02, L09-3-03)**
- **Ý tưởng:** mỗi hành động có một điểm sở thích. Lấy mũ rồi chuẩn hóa thì được xác suất.
- **Các bước:**
  - nhân tham số với đặc trưng của cặp trạng thái–hành động để có sở thích;
  - lấy mũ từng sở thích;
  - chia cho tổng các số mũ.
- **Vì sao giải được vấn đề:** xác suất đổi mượt theo tham số (hình L09-3-03), không nhảy bậc như ε-tham lam. Vì vậy có thể lấy đạo hàm.
- **Khác cách trước:** chính sách tham lam chọn hẳn một hành động; softmax giữ mọi hành động với xác suất dương.
- **Chỗ thiếu:** em phải tự tính mới thấy vì sao ở Nóng là $\Lambda(2\Delta)$. Trang không nhắc $o(\mathrm N)=2$, không nhắc $\Delta=\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}}$, và không cho $\Lambda$ một cái tên. Em suy được, nhưng phải lật lại mạch 1.

**b) Sai phân hữu hạn (L09-3-05)**
- **Ý tưởng:** nhích từng tọa độ của $\theta$ một chút rồi xem $J$ đổi bao nhiêu.
- **Các bước:** tính $J$ tại $\theta$; với mỗi tọa độ, cộng một bước nhỏ, tính lại $J$, lấy hiệu chia cho bước.
- **Hạn chế:** cần $d+1$ giá trị $J$. Không có mô hình thì mỗi giá trị là trung bình lợi tức của nhiều lượt, và sai số bị khuếch đại.
- **Chỗ thiếu:** hai số $(1{,}4023;\,-1{,}4523)$ không có đường tính, vì trang không cho $J(\epsilon e_k)$. Em cũng không hiểu vì sao hai tọa độ không đối nhau. Điều này **không rút ra được từ trang chiếu (L09-3-05)**.

**c) Hàm điểm, hay mẹo tỉ số khả năng (L09-3-06 đến L09-3-08)**
- **Ý tưởng:** thay đạo hàm của xác suất bằng xác suất nhân với đạo hàm của log xác suất. Nhờ đó gradient của một kỳ vọng lại thành một kỳ vọng.
- **Các bước:**
  - tính hàm điểm của hành động đã làm, tức là đặc trưng của nó trừ đặc trưng trung bình theo chính sách;
  - nhân với đại lượng cần lấy kỳ vọng;
  - lấy trung bình theo mẫu.
- **Vì sao giải được vấn đề:** hàm điểm chỉ cần công thức của chính sách, không cần mô hình.
- **Chỗ thiếu:** L09-3-06 chỉ khẳng định "gradient của kỳ vọng là kỳ vọng". Dòng biến đổi $\nabla\sum_a\pi f=\sum_a\pi\psi f$ và một ví dụ có số **không rút ra được từ trang chiếu (L09-3-06)**. Trường hợp một bước chỉ xuất hiện ở dòng cuối của L09-3-13, không có số.

**d) Định lý gradient chính sách (L09-3-09 đến L09-3-11)**
- **Ý tưởng:** gradient của $J$ là kỳ vọng, trên các lượt do $\pi_\theta$ sinh, của tổng theo từng bước của ba thừa số: chiết khấu, lợi tức sau hành động, hàm điểm.
- **Các bước:**
  - viết xác suất quỹ đạo thành tích của thừa số chính sách và thừa số động lực; lấy log rồi đạo hàm thì động lực biến mất;
  - dùng mẹo tỉ số khả năng, gradient của $J$ thành kỳ vọng của lợi tức nhân tổng hàm điểm;
  - bỏ phần thưởng trước bước $t$, vì nó đã biết khi chọn $A_t$ và hàm điểm có kỳ vọng 0.
- **Vì sao giải được vấn đề:** em đoán là vế phải không còn đạo hàm của $p$, nên ước lượng được từ lượt. Câu này **không rút ra được từ trang chiếu (L09-3-10)**; em phải ghép L09-3-06 với L09-3-09.
- **Thêm một chỗ thiếu:** L09-3-11 dẫn "Mệnh đề 09.16", nhưng trang L09-3-08 không mang số này. Em cũng không thấy ngay $G_{<t}$ đóng vai $c$ của L09-3-08.

**e) Dạng phân bố chiếm dụng (L09-3-12)**
- **Ý tưởng:** thay lợi tức bằng giá trị hành động $q_\pi$, rồi gom theo trạng thái với trọng số là tần suất ghé có chiết khấu.
- **Chỗ thiếu:** ba điều **không rút ra được từ trang chiếu (L09-3-12)**:
  - vì sao được thay $G_t$ bằng $q_\pi$;
  - vì sao có thừa số $\tfrac1{1-\gamma}$;
  - vì sao Quá nhiệt có $\nu=\tfrac1{17}$.

**f) Đạo hàm hệ Bellman (L09-3-13)**
- **Ý tưởng:** đạo hàm nghiệm của hệ Bellman theo $p_{\mathrm M},p_{\mathrm N}$, rồi dùng quy tắc chuỗi.
- **Chỗ thiếu:** hai số $-\tfrac{280}{289}$, $-\tfrac{688}{289}$ **không rút ra được từ trang chiếu (L09-3-13)**. Ở dòng phân bố chiếm dụng, thừa số $\tfrac14$ (Mát) và $\tfrac12$ (Nóng) cũng không có nghĩa trên trang.

### 3. Các công thức chính

| Công thức (trang) | Kể lại bằng lời | Chỗ thiếu |
|---|---|---|
| Định nghĩa chính sách tham số hóa (L09-3-01) | Với mỗi trạng thái, một phân phối trên các hành động: tổng bằng 1, mọi xác suất dương, khả vi theo $\theta$. Hành động được rút từ phân phối đó. | đủ |
| Softmax, $h=\theta^\top x$ (L09-3-02) | Tử số làm sở thích lớn thì xác suất lớn; mẫu số chuẩn hóa về tổng 1. | $\Lambda$ không có tên; $\Delta$, $o(s)$ không được nhắc lại |
| Chính sách Gaussian (L09-3-03) | Hành động liên tục quanh trung bình $\mu_\theta(s)$, độ rộng $\sigma$ cố định. | đủ (chỉ một dòng) |
| $J(\theta)=\mathbb E[G_0]$ và hệ Bellman (L09-3-04) | $J$ là lợi tức kỳ vọng từ Mát. Mỗi vế là tổng có trọng số $p$ của "thưởng + chiết khấu × giá trị kế". | đủ; em đọc được $\tfrac14=\gamma\cdot\tfrac12$ nhờ mạch 1 |
| Sai phân hữu hạn (L09-3-05) | Độ dốc của $J$ theo từng tọa độ ≈ thay đổi của $J$ chia cho bước. | các giá trị $J(\epsilon e_k)$ |
| $\psi=\nabla\log\pi$, $\nabla\pi=\pi\psi$ (L09-3-06) | Hàm điểm là gradient của log xác suất. | trang không nói $\psi$ là **hướng làm tăng xác suất của $a$**; câu đó chỉ có ở L09-3-07 |
| Hàm điểm softmax (L09-3-07) | (1) đặc trưng của hành động đã làm trừ (2) đặc trưng trung bình. Bảng có số. | đủ |
| $\mathbb E[c\,\psi]=0$ (L09-3-08) | Trung bình có trọng số của hàm điểm bằng gradient của 1, tức là 0. | **$c$ là gì?** (số vô hướng, được phụ thuộc vào đâu) |
| $p_\theta(\zeta)$, Bổ đề (L09-3-09) | Tích (trạng thái đầu) × (chính sách) × (động lực). Hình tách ba hàng; tích $\tfrac1{128}$, tổng $\psi=(-1;1)$. | đủ |
| Định lý, ba thừa số (L09-3-10) | (1) chiết khấu, (2) lợi tức sau $A_t$, (3) hàm điểm. Có số cho số hạng $t=0$ của lượt 1. | trang không nói tích ba thừa số **làm gì**: đẩy xác suất của $A_t$ lên khi $\gamma^tG_t>0$, xuống khi âm. "(1) chiết khấu" quá cụt; nên ghi "đưa lợi tức về bước 0". |
| $G_0=G_{<t}+\gamma^tG_t$ (L09-3-11) | Lợi tức tách thành phần trước bước $t$ (đã biết) và phần sau (phụ thuộc $A_t$). Hình rất rõ. | nối với L09-3-08 |
| $\nu^\pi_\gamma$ và dạng chiếm dụng (L09-3-12) | Tần suất ghé có chiết khấu, đã chuẩn hóa. Gradient là trung bình theo $\nu$ của $q_\pi\psi$. | thừa số $\tfrac1{1-\gamma}$; lý do thay $G_t$ bằng $q_\pi$ |

---

## Nhận xét chung

**Điểm mạnh**
- Mạch dùng đúng một ví dụ, xe đua với $\gamma=\tfrac12$, xuyên suốt. Các con số khớp nhau. Tôi đã kiểm lại:
  - $J(0)=\tfrac{24}{17}$;
  - $q_\pi$ và $\nu$ ở L09-3-12;
  - $\tfrac{70}{289}+\tfrac{344}{289}=\tfrac{414}{289}$;
  - sai phân hữu hạn lệch $0{,}030$;
  - $\psi(\mathrm M,\mathrm{nh})=(-\tfrac34;\tfrac34)$ ở L09-3-14.
- Ba hình mang ý chính thật sự:
  - L09-3-04: đường $J(\Delta)$ có đỉnh bên trong, nằm trên vạch "luôn chậm";
  - L09-3-09: ba hàng chính sách / động lực / hàm điểm;
  - L09-3-11: dòng thời gian với $H_t$, $G_{<t}$, $\gamma^tG_t$.
- Trang so sánh ba cách tính (L09-3-13) là một bước kiểm số đẹp cho định lý.
- Phi ví dụ ε-tham lam (L09-3-03) vi phạm đúng một thuộc tính là khả vi. Phi ví dụ chính sách tất định (L09-3-08) vi phạm đúng thuộc tính xác suất dương.
- Có câu "trường hợp riêng" cho softmax (L09-3-02) và cho lượt một bước (L09-3-13).
- Mạch không lấn sang Bài 10: số $c$ ở L09-3-08 không được gọi là "đường cơ sở"; $q_\pi$ ở L09-3-12 không được gọi là critic.

**Điểm yếu chính, nhìn từ sinh viên**
1. Bước then chốt "gradient của kỳ vọng thành kỳ vọng" chỉ được khẳng định (L09-3-06). Ví dụ đơn giản nhất, một bước ở Mát, lại nằm ở dòng cuối của L09-3-13 và không có số.
2. Trang định lý (L09-3-10) không nói kết quả mang lại gì: không còn đạo hàm của $p$, nên ước lượng được bằng lượt của $\pi_\theta$ hiện tại. Mạch kết thúc mà không có câu nối sang "một lượt cho một mẫu".
3. Một số con số và ký hiệu không có đường tính hay chưa có nghĩa: $-\tfrac{280}{289}$, các thừa số $\tfrac14$ và $\tfrac12$, $c$, $\tfrac1{1-\gamma}$, $J(\epsilon e_k)$.
4. Ký hiệu trùng nhau:
   - $p$ là động lực (L09-3-06, L09-3-09), nhưng $p_{\mathrm M},p_{\mathrm N}$ là xác suất chọn nhanh, $p_\theta(\zeta)$ là xác suất quỹ đạo, và $p$ ở L09-3-15 lại là $\pi_\theta(1\mid s)$;
   - $\varepsilon$ của ε-tham lam (L09-3-03) và $\epsilon$ là bước sai phân (L09-3-05) nằm ở hai trang liền nhau.
5. Hình L09-3-03 có một lỗi: chấm đặc tại $\Delta=0$ nằm ở mức 0,9 (chọn nhanh). Điều này trái với quy tắc hòa "đồng hạng, chọn chậm" (L09-1-09) và "hòa: hành động đứng trước" (L09-2-10b).

---

## Kiểm trình tự NT-RL-14 (mười bước) cho Bài 09

| # | Bước | Bài toán 1 (DQN kép) | Bài toán 2 (gradient chính sách) | Ghi chú |
|---|---|---|---|---|
| 1 | Bài toán | L09-1-12 | L09-1-12 | ✓ |
| 2 | Ví dụ | L09-1-05 | L09-1-08, 1-09, 1-11 | ✓ |
| 3 | Ứng dụng có nguồn | L09-1-06, 1-07 | L09-1-10 | Mặt trang không ghi nguồn (van Hasselt và cộng sự 2016; Silver và cộng sự 2016). Silver và cộng sự 2016 không có trong L09-5-06. Ngoài phần chấm. |
| 4 | Tính chất | L09-2-01 đến 2-09 | **L09-3-01 đến 3-13** | ✓ đủ nội dung yêu cầu: softmax, $J$, hàm điểm, định lý, kiểm số |
| 5 | Ý tưởng + một cập nhật tính tay | L09-2-07 | L09-4-01, 4-02 | ✓ |
| 6 | Trang "Thuật toán." có listing | L09-2-10, 2-10b | L09-4-03 | ✓; HÀM-ĐIỂM của listing lấy từ L09-3-07 |
| 7 | Chạy tay hiện dần | L09-2-11, 2-12 | L09-4-04 | ✓ |
| 8 | Cài đặt | L09-2-13 | L09-4-05 | ✓ |
| 9 | Đánh giá | L09-2-14, 2-18 | L09-4-06 đến 4-09 | ✓ |
| 10 | Cải tiến | L09-2-15 đến 2-17 (vòng rút gọn) | không có, đúng ranh giới Bài 10 | ✓ |
| + | Câu hỏi / Bài tập | L09-2-19, 2-20 | **L09-3-14, 3-15**; L09-4-10, 4-11; bài tổng hợp có lời giải ở L09-4-12, 4-13 | ✓ |

**Chỗ lệch liên quan đến mạch 3** (tính vào "Mạch dẫn dắt"):
- **(a)** Trong khối tính chất, trường hợp đơn giản nhất (lượt một bước) đặt sau định lý tổng quát (cuối L09-3-13). Lẽ ra nó phải là bước trực giác trước định lý, ngay khi giới thiệu hàm điểm (L09-3-06 hoặc L09-3-07).
- **(b)** L09-3-08 ($\mathbb E[\psi]=0$) đứng trước L09-3-09 mà không nói nó dùng vào đâu. Chỗ dùng (L09-3-11) lại dẫn bằng số mệnh đề không có trên L09-3-08.
- **(c)** Mạch không có trạm dừng nối bước 4 sang bước 5. Dòng khóa thứ năm của L09-3-00 ("kỳ vọng trên một lượt") không được nói thành câu ở trang nào trong mạch.
- **(d)** Tính chất (mạch 3) và thuật toán chính (mạch 4) nằm ở hai mạch, trong khi luật ghi "một mạch tính chất + thuật toán chính". Gộp lại sẽ thành một mạch khoảng 30 trang, nên tôi chuyển điểm này thành câu hỏi cho tác giả và không trừ.

**Đối chiếu yêu cầu chung của tác giả**
- **Khung khái niệm:**
  - *Chính sách tham số hóa:* định nghĩa, ví dụ, phi ví dụ, tính chất đều có. Thiếu liên hệ thực tế ngay trong mạch (mạng chính sách AlphaGo chỉ có ở L09-1-10).
  - *Hàm mục tiêu:* phi ví dụ "nhãn $y_i$" vi phạm nhiều thuộc tính cùng lúc (không phải hàm của riêng $\theta$, không là kỳ vọng, không tính từ trạng thái đầu). Nó không phải phi ví dụ "đúng một thuộc tính".
  - *Hàm điểm:* thiếu liên hệ thực tế.
  - *Phân bố chiếm dụng:* thiếu phi ví dụ.
- **Câu đủ nghĩa:**
  - "θ vào $J$ qua chính sách và qua trạng thái." (L09-3-09) quá cụt.
  - "Hành lang ngắn có bốn ô, hai hành động bị đảo ở ô thứ hai." (L09-3-15) nêu một tên không được giải thích: hai hành động nào, phần thưởng ra sao.
- **Tên giải thích ở lần dùng đầu:** $\Lambda$ (hàm logistic), $c$ (L09-3-08), "Mệnh đề 09.16" (L09-3-11), "hành lang ngắn" (L09-3-15).
- **Giả thiết:** L09-3-10 ghi "$\pi_\theta$ softmax tuyến tính", còn L09-5-01 ghi "softmax tuyến tính hay Gaussian σ cố định". Hai trang không khớp nhau.

---

## Đề xuất theo trang, xếp theo mức ưu tiên

Deck đang đúng trần 72 trang (13 + 22 + 16 + 14 + 7). Vì vậy mọi đề xuất dưới đây sửa trong trang có sẵn, không thêm trang.

### Ưu tiên 1: những chỗ sinh viên không kể lại được

**L09-3-07: đưa trường hợp một bước lên làm trực giác của hàm điểm**
- Bỏ dòng "Hạng (2) là gradient của log Σ…": Bài tập 09.13 ở L09-3-15 đã yêu cầu chứng minh đúng điều này.
- Thay bằng công thức hiển thị thứ hai, ngay sau bảng hàm điểm:
  $$\text{Một bước ở Mát: }\nabla\,\mathbb E[R_1]=\sum_a\pi(a\mid\mathrm M)\,r(a)\,\psi(\mathrm M,a)=\tfrac12\cdot1\cdot(\tfrac12;-\tfrac12)+\tfrac12\cdot2\cdot(-\tfrac12;\tfrac12)=(-\tfrac14;\tfrac14)$$
- Thêm một câu đối chiếu: "Trực tiếp: $\mathbb E[R_1]=1+p_{\mathrm M}$, đạo hàm theo $\Delta$ bằng $\tfrac14$; hai cách khớp nhau."
- Dòng cuối L09-3-13 ("Lượt một bước là trường hợp riêng") khi đó trở thành lời gọi lại trang này.

**L09-3-10: thêm một dòng "Ý nghĩa:" thay cho dòng "Lượt 1" đang khá dài**
- Đề xuất: "Ý nghĩa: số hạng thứ $t$ đẩy xác suất của $A_t$ lên khi $\gamma^tG_t>0$, xuống khi âm. Vế phải không chứa đạo hàm của $p$, nên ước lượng được bằng lượt do $\pi_\theta$ hiện tại sinh."
- Giữ số hạng $t=0$ và nói hướng của nó: "$G_0=\tfrac74>0$: tăng xác suất nhanh ở Mát."
- Đổi nhãn "(1) chiết khấu" thành "(1) đưa lợi tức về bước 0", cho khớp L09-4-01.
- Sửa giả thiết cho khớp với ghi chú và với L09-5-01 (có hay không có Gaussian).

**L09-3-13: cho mỗi số một nghĩa**
- Dưới dòng phân bố chiếm dụng, ghi chú nhỏ: "$2=\tfrac1{1-\gamma}$; $\tfrac{14}{17}=\nu(\mathrm M)$; $\tfrac{10}{17}=q_\pi(\mathrm M,\mathrm{ch})-q_\pi(\mathrm M,\mathrm{nh})$; $\tfrac14=\pi(\mathrm{ch}\mid s)\,\pi(\mathrm{nh}\mid s)\,o(\mathrm M)$".
- Ở dòng hệ Bellman, ghi: "đạo hàm hai vế hệ Bellman ở trang Hàm mục tiêu".
- Thêm một câu giải thích vì sao bảng chỉ có cột $\partial J/\partial\theta_{\mathrm{ch}}$: "$J$ chỉ phụ thuộc $\Delta$, nên $\partial J/\partial\theta_{\mathrm{nh}}=-\partial J/\partial\theta_{\mathrm{ch}}$."
- **Hình đề xuất,** thay hộp "Trực quan.":
  - hai thanh ngang "đóng góp vào $\partial J/\partial\theta_{\mathrm{ch}}$": Mát $\tfrac{70}{289}$, Nóng $\tfrac{344}{289}$;
  - bên mỗi thanh, ba ô nhỏ cho ba thừa số $\nu$, chênh $q$, $\pi\pi o$:
    - Mát: $\tfrac{14}{17}$ lớn, $\tfrac{10}{17}$ nhỏ;
    - Nóng: $\tfrac{2}{17}$ nhỏ, $\tfrac{172}{17}$ lớn;
  - chú thích: "ít ghé nhưng chênh giá trị lớn".
- **Câu trạm dừng cuối trang**, thay dòng một bước: "Cách thứ hai chỉ cần $q_\pi$ và $\nu$; dạng lợi tức của định lý thay $q_\pi$ bằng $G_t$ quan sát được, nên một lượt cho một mẫu của gradient."

**L09-3-08 và L09-3-11: nối mệnh đề với chỗ dùng**
- L09-3-08: ghi "$c$: số không phụ thuộc hành động $a$ (được phụ thuộc $s$ và quá khứ)". Thêm nhãn "(Mệnh đề 09.16)" vào Kết luận, như mạch 2 đã làm với Mệnh đề 09.2 và 09.4.
- L09-3-11: viết "Mệnh đề trên với $s=S_t$, $c=G_{<t}$, cố định khi biết $H_t$". Số mệnh đề cũng trùng với "Bài tập 09.16" ở mạch 4; nên kiểm lại cách đánh số.

**L09-3-12: thêm một dòng lý do (ý tưởng chứng minh)**
- "Vì $\mathbb E[G_t\mid S_t,A_t]=q_\pi(S_t,A_t)$ và $\psi_t$ cố định khi biết $(S_t,A_t)$; gom các bước theo trạng thái cho $\sum_t\gamma^t\Pr(S_t=s)=\tfrac{\nu(s)}{1-\gamma}$."
- Câu này giải thích luôn thừa số $\tfrac1{1-\gamma}$. Thêm một vế: "Quá nhiệt hút, $q_\pi=0$, không góp vào gradient."

**L09-3-05: cho đường tính**
- Ghi: "$J(0)=\tfrac{24}{17}\approx1{,}4118$; $J(0{,}1e_{\mathrm{ch}})\approx1{,}5520$; $J(0{,}1e_{\mathrm{nh}})\approx1{,}2665$". Tôi đã tính lại hai giá trị này từ hệ Bellman ở L09-3-04.
- Ghi rõ "Ở đây $J$ tính từ hệ Bellman, tức là cần mô hình".
- Đổi ký hiệu bước sai phân (ví dụ $\eta$) để khỏi trùng với $\varepsilon$ của L09-3-03.

### Ưu tiên 2: trực quan hóa và khung khái niệm

**L09-3-02: vẽ cơ chế softmax thay cho bảng hai dòng**
- Hình hai khung tại $\theta=(0;-\ln3)$:
  - Mát: sở thích $(0;-\ln3)$ → mũ $(1;\tfrac13)$ → xác suất $(\tfrac34;\tfrac14)$;
  - Nóng: sở thích $(0;-2\ln3)$ → mũ $(1;\tfrac19)$ → xác suất $(\tfrac9{10};\tfrac1{10})$.
- Mỗi khung là ba cột thanh nối bằng mũi tên "mũ" và "chuẩn hóa". Chú thích: "$o(\mathrm N)=2$ nhân đôi sở thích, nên Nóng dùng $\Lambda(2\Delta)$."
- Gộp hai công thức thành một: $\pi_\theta(\mathrm{nh}\mid s)=\Lambda(o(s)\Delta)$, kèm "$\Lambda$: hàm logistic".
- Thêm "Nhắc lại: $\Delta=\theta_{\mathrm{nh}}-\theta_{\mathrm{ch}}$", và nói rõ đây là chính sách ngẫu nhiên của Câu hỏi ở mạch mở đầu, có $J\approx2{,}28$.

**L09-3-03: sửa hình và bổ sung**
- Chuyển chấm đặc tại $\Delta=0$ xuống 0,1 và vòng rỗng lên 0,9, cho đúng quy tắc hòa chọn chậm.
- Dời nhãn "1 − ε/2" xuống đúng vạch 0,9 (hiện đang nằm ở mức 1).
- Thêm một vế liên hệ thực tế: "Gaussian là trường hợp riêng cho hành động liên tục, như góc lái."

**L09-3-04: thay phi ví dụ và nói thành lời điều hình cho thấy**
- Phi ví dụ mới, vi phạm đúng thuộc tính "kỳ vọng": "Lợi tức $G_0$ của một lượt cũng gán một số cho $\theta$ nhưng ngẫu nhiên: ở $\theta=0$, lượt 1 cho $\tfrac74$, lượt 2 cho $-\tfrac12$; $J(0)=\tfrac{24}{17}$." Ví dụ này còn chuẩn bị cho REINFORCE.
- Thêm một câu, để dòng khóa thứ hai có chỗ đứng trong mạch: "Bên trái đỉnh, đường $J$ nằm trên vạch luôn chậm: chính sách ngẫu nhiên vượt mọi chính sách tham lam."
- Tách hai đường dẫn nhãn đang chồng nhau: "Δ = −ln 3" chỉ vào chấm xanh, "đỉnh" chỉ vào chấm đỏ.
- Trang hiện khoảng 43 âm tiết, sát hoặc vượt trần 40. Nên rút câu "Cần một số cho mỗi θ" thành "Hàm mục tiêu (objective) …".

**L09-3-06: gỡ ký hiệu trùng và thêm liên hệ thực tế**
- Viết "Tác tử không biết mô hình $p(s',r\mid s,a)$" để khỏi lẫn với $p_{\mathrm M}$.
- Thêm một dòng liên hệ thực tế: "Mạng chính sách của AlphaGo được khởi tạo bằng cực đại log xác suất nước đi của người, tức là theo tổng hàm điểm; gradient chính sách nhân thêm lợi tức."

**L09-3-07: hình hướng của hàm điểm (tùy chọn)**
- Trên đường $p_{\mathrm M}=\Lambda(\Delta)$, từ $\Delta=0$:
  - mũi tên phải: đi theo $\psi(\mathrm M,\mathrm{nh})$ thì $\Delta$ tăng, $p_{\mathrm M}$ tăng;
  - mũi tên trái: đi theo $\psi(\mathrm M,\mathrm{ch})$ thì ngược lại.
- Câu kèm: "$\psi(\mathrm N,\cdot)$ gấp đôi $\psi(\mathrm M,\cdot)$ vì $o(\mathrm N)=2$."

**L09-3-09: viết lại câu đầu**
- Đề xuất: "θ ảnh hưởng $J$ qua xác suất chọn hành động và qua trạng thái được ghé; phần qua trạng thái cần mô hình $p$. Lấy log tách được hai phần."

**L09-3-14: thêm một câu sau Lời giải**
- "Hành động ít được chọn có hàm điểm lớn hơn ($\tfrac34$ so với $\tfrac12$ ở $\theta=0$)." Câu này chuẩn bị cho phần phương sai ở mạch 4.

**L09-3-15: bỏ chuyện hành lang ngắn**
- Câu (c) chỉ cần đặc trưng, mà đặc trưng của Mát trên xe đua đúng là $(1;0)$, $(0;1)$. Đề xuất viết: "Ở Mát của xe đua, đặt $p=\pi_\theta(\mathrm{ch}\mid\mathrm M)$…" và sửa luôn tệp bài tập.
- Làm vậy giữ đúng một ví dụ cho cả bài (TB25) và bỏ được một tên không giải thích.
- Nên đổi $p$ thành chữ khác để khỏi trùng với động lực.

**Nhỏ**
- Các nhãn "Quy tắc chuỗi:" (L09-3-13) và "Thêm giả thiết:" (L09-3-12) không có trong danh sách nhãn. Có thể viết thành câu, hoặc dùng "Giả thiết:".

---

## Câu hỏi cho tác giả

*Các điểm dưới đây chỉ sửa được bằng cách trái luật cố định, hoặc cần tác giả quyết định. Chúng không tính vào điểm.*

1. **Mật độ:** L09-3-08, L09-3-09, L09-3-10 và L09-3-12 vượt trần "≤ 4 ký hiệu nội dòng". L09-3-12 còn có hai phần tử mới ($\nu$ và dạng định lý mới). Tách trang sẽ vượt trần 72, vì deck đang đúng 72. Tác giả chấp nhận mật độ hiện tại, hay muốn bỏ hoặc gộp trang nào? Một ứng viên là gộp L09-3-12 vào L09-3-13.
2. **Khung mạch:** tính chất của bài toán 2 (mạch 3) và thuật toán chính (mạch 4) đang ở hai mạch, trong khi NT-RL-14 ghi "một mạch tính chất + thuật toán chính". Đây có được coi là biến thể hợp lệ khi gộp sẽ thành một mạch khoảng 30 trang không?
3. **Giả thiết của định lý:** L09-3-10 ghi "softmax tuyến tính", còn L09-5-01 ghi "softmax tuyến tính hay Gaussian σ cố định". Bản nào đúng với ghi chú?
4. **Nhãn "Phi ví dụ:"** không có trong danh sách nhãn được phép, dù khung khái niệm của tác giả đòi phi ví dụ. Xác nhận nhãn này được dùng?
5. **Đánh số:** "Mệnh đề 09.16" (L09-3-11) và "Bài tập 09.16" (L09-4-11) cùng số. Đây là hai dãy đánh số riêng, hay có nhầm số?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: lý do cần thấy rõ từ L09-3-01, 3-05, 3-06, nhưng ý nghĩa "không cần $p$, ước lượng bằng lượt" của định lý phải ghép nhiều trang, và mạch không có trạm dừng nói ra điều đó. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: kể được vì sao hàm điểm và định lý giải được bài toán, nhưng bước then chốt $\nabla\mathbb E=\mathbb E[f\psi]$ chỉ được khẳng định ở L09-3-06, và trường hợp một bước nằm cuối L09-3-13, không có số. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: mỗi trang đẩy câu hỏi thêm một bước, nhưng có hơn một chỗ lệch trình tự hoặc chuyển thiếu lý do: trường hợp một bước đặt sau định lý, L09-3-08 nối với L09-3-11 bằng số không có trên trang, cuối mạch không có câu nối sang lượt mẫu. |
| Trực quan hóa | 8 | Mốc 8: các hình ở L09-3-03, 3-04, 3-09, 3-11 mang ý chính, nhưng cơ chế softmax (L09-3-02) và đóng góp theo trạng thái (L09-3-13) vẫn viết bằng chữ, và hình L09-3-03 sai chấm hòa. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: hầu hết công thức có dòng thay số đúng từ xe đua, nhưng $c$, $\tfrac1{1-\gamma}$, các thừa số $\tfrac14$ và $\tfrac12$, $-\tfrac{280}{289}$ và $J(\epsilon e_k)$ chưa có nghĩa hay đường tính trên trang. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: $\mathbb E[\psi]=0$, Bổ đề và định lý đều có số và dòng chứng minh hoặc hình, còn dạng phân bố chiếm dụng (L09-3-12) thiếu dòng lý do. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: HÀM-ĐIỂM và bước tăng gradient của listing ở mạch 4 gắn với L09-3-07 và L09-3-05, nhưng bước "thay kỳ vọng bằng một lượt", gốc của REINFORCE, chưa được nói trong mạch. |
