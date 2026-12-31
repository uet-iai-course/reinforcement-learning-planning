# Nhận xét của Claude CLI (thay Codex): mạch 4 "Học trực tiếp chính sách: REINFORCE", Bài 09 (2027-01-01)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-09-double-dqn-va-gradient-chinh-sach.html` tại `ea96c3e` cộng thay đổi chưa commit; 14 trang (L09-4-00, L09-4-01, L09-4-02, L09-4-03, L09-4-04, L09-4-05, L09-4-06, L09-4-07, L09-4-08, L09-4-09, L09-4-10, L09-4-11, L09-4-12, L09-4-13).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 7,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Học trực tiếp chính sách: REINFORCE" (mạch 4) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-09-double-dqn-va-gradient-chinh-sach.html#/4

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
Ảnh đính kèm là 14 trang của phần này, đúng thứ tự trình chiếu (L09-4-00, L09-4-01, L09-4-02, L09-4-03, L09-4-04, L09-4-05, L09-4-06, L09-4-07, L09-4-08, L09-4-09, L09-4-10, L09-4-11, L09-4-12, L09-4-13), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L09-4-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
## Kể lại như sinh viên

*(Chỉ dựa vào ảnh và chữ trên 14 trang, cộng với những gì các mạch trước đã dạy.)*

### 1. Ý đồ của phần này

Mạch trước cho định lý: gradient của lợi tức kỳ vọng $J$ là kỳ vọng, trên một lượt, của tổng "lợi tức chiết khấu × hàm điểm". Không biết mô hình $p$ thì không tính được kỳ vọng đó. Vì vậy mạch này lấy đúng một lượt do chính sách hiện tại sinh ra để thay cho kỳ vọng, và được thuật toán REINFORCE. Sau đó mạch chỉ ra rằng ước lượng này không chệch nhưng phương sai lớn, hai cách cài đặt phổ biến làm nó chệch, và với bước học Robbins–Monro thì $\theta$ tới một điểm dừng của $J$.

Mạch đi từ "định lý cần một kỳ vọng" (L09-4-01) tới "một lượt không chệch, nhưng một lượt vẫn có thể làm $J$ giảm" (L09-4-13).

- Vì sao cần học trực tiếp chính sách, tức nối kết quả với bài toán 2 (chính sách tham lam chỉ là "luôn chậm" hay "luôn nhanh", nên $J\le 2$): **không rút ra được từ trang chiếu (L09-4-01, L09-4-02, L09-4-07)**. Ở L09-4-02, $J$ lên tới 2,28, nhưng không trang nào của mạch nói con số này vượt trần 2 của mọi chính sách tham lam. Hình $J(\Delta)$ ở L09-4-07 cũng không có vạch $J=2$. Muốn hiểu vì sao REINFORCE giải được bài toán, sinh viên phải tự nhớ L09-1-11.

### 2. Phương pháp và thuật toán

**REINFORCE**

- **Ý tưởng trong một câu.** Chơi hết một lượt theo chính sách hiện tại. Ở mỗi bước, đẩy xác suất của hành động vừa làm lên nếu lợi tức sau bước đó dương, xuống nếu âm. Độ mạnh của cú đẩy tỉ lệ với lợi tức đã chiết khấu về đầu lượt.
- **Các bước, kể bằng lời:**
  1. Khởi tạo tham số.
  2. Sinh một lượt bằng chính sách hiện tại.
  3. Khi lượt kết thúc, tính lợi tức từ mỗi bước, đi ngược từ cuối lên.
  4. Ở mỗi bước, nhân lợi tức (đã chiết khấu về bước 0) với hướng làm tăng xác suất của hành động đã chọn. Cộng tất cả lại thành một vector. Tham số giữ cố định trong suốt lượt.
  5. Đi một bước theo vector đó với bước học $\alpha$, rồi sinh lượt mới.
- **Vì sao giải được vấn đề.** Vector cộng được đúng bằng đại lượng nằm trong kỳ vọng của định lý, nên trung bình của nó là gradient thật (L09-4-06). Không cần mô hình, không có phép cực đại.
- **Khác phương pháp trước ở đâu.** Theo L09-4-03, REINFORCE giống Monte Carlo ở chỗ chờ hết lượt và dùng lợi tức thực; khác ở hướng cập nhật là hàm điểm, theo chiều tăng $J$. Theo L09-4-13 (d), khác DQN kép ở chỗ không bootstrap và không có cực đại.
- **Những chỗ còn thiếu:**
  - Cách SINH-LƯỢT chọn hành động (phải lấy mẫu, không được argmax) không có trong listing. Ý này chỉ xuất hiện ở trang Cài đặt (L09-4-05). → **không rút ra được từ L09-4-03.**
  - Cách TÍNH-LỢI-TỨC đi ngược ($G_t=R_{t+1}+\gamma G_{t+1}$) không có ở listing hay ở bảng chạy tay. → **không rút ra được từ trang chiếu (L09-4-03, L09-4-04).** Ở L09-4-04, lượt bấm 1 hiện $G_0=\tfrac74$ trong khi các phần thưởng $R_2,R_3,R_4$ chưa hiện.
  - Vì sao bảng chỉ theo dõi $\widehat g_{\mathrm{nh}}-\widehat g_{\mathrm{ch}}$ (với đặc trưng này $\widehat g$ luôn có dạng $(g;-g)$, nên chỉ $\Delta$ đổi). → **không rút ra được từ L09-4-02.**
  - So với sai phân hữu hạn của mạch trước (cần $d+1$ nhóm lượt), REINFORCE lấy cả vector gradient từ một lượt. → **không rút ra được từ trang chiếu.**

**Hai biến thể chệch (L09-4-08)**

- **Bỏ $\gamma^t$:** mọi bước được cân như bước đầu. **Dùng lượt cũ:** lượt sinh ở $\theta=0$ nhưng hàm điểm tính ở $\theta$ mới.
- Vì sao người ta làm vậy (động cơ), vì sao mỗi cách gây chệch (lý do một dòng), và hàng "lượt từ $\theta=0$" chính là "dùng lượt cũ": **không rút ra được từ L09-4-08.**

### 3. Các công thức chính

| Công thức | Kể lại được từ trang | Chỗ không rút ra được |
|---|---|---|
| $\theta\leftarrow\theta+\alpha\widehat g$, $\widehat g=\sum_t\gamma^tG_t\psi_\theta(S_t,A_t)$ (L09-4-01) | $\gamma^tG_t$ là lợi tức từ $t$ chiết khấu về bước 0: dấu quyết định chiều đẩy, độ lớn quyết định lực đẩy. $\psi$ là hướng tăng xác suất của hành động đã làm. Tổng cộng dồn cả lượt với cùng $\theta$. $\alpha$ là bước học. Có dòng thay số ở L09-4-02 và L09-4-04. | Vì sao bước cuối mạnh nhất (−10 kèm mức nóng 2 nhân đôi hàm điểm). Trang chỉ nêu kết quả "mạnh nhất ở bước cuối". |
| HÀM-ĐIỂM của softmax $x(s,a)-\sum_b\pi_\theta(b\mid s)x(s,b)$ (L09-4-03) | Đã học ở L09-3-07. | Bảng $\psi$ tại $\theta=0$ không được nhắc lại, mà chính bảng này cần cho chạy tay. Trang lại nhắc $\Delta,p_{\mathrm M},p_{\mathrm N}$. |
| $\mathbb E[\widehat g]=\nabla J(\theta)$ (L09-4-06) | Kỳ vọng của ước lượng một lượt bằng gradient. Lý do: $\widehat g$ là đại lượng bên trong kỳ vọng của định lý. | **L09-4-06:** $\tfrac{414}{289}$ đến từ đâu, và hai lượt cho $\tfrac12$ và $3$ góp vào trung bình thế nào (xác suất lượt $\tfrac1{128}$, $\tfrac1{16}$). |
| $L(\theta)=-\sum_t\gamma^tG_t\log\pi_\theta$, $-\nabla L=\widehat g$ (L09-4-05) | Dấu trừ để "cực tiểu hóa $L$" thành "tăng $J$". $G_t$ là hằng. | Không có dòng thay số. |
| $\sum_t G_t\psi_t=(\tfrac{81}8;-\tfrac{81}8)$ (L09-4-08) | Thay số được. | **L09-4-08:** vì sao bỏ $\gamma^t$ thì chệch; $(\tfrac{81}8)$ so với $(\tfrac12)$ của L09-4-04 nghĩa là gì. |
| $\sum_k\alpha_k=\infty$, $\sum_k\alpha_k^2<\infty$ (L09-4-09) | Là giả thiết. | **L09-4-09:** mỗi điều kiện làm gì (đi đủ xa; nhiễu tắt dần). Vì sao thí nghiệm dùng $\alpha=\tfrac1{32}$ cố định, vốn trái chính giả thiết đó. |
| $O(Td)$ (L09-4-09) | $T$ bước, $d$ tham số. | "Chỉ dùng một lần" khác bộ nhớ phát lại ở đâu. |
| Độ lệch chuẩn 2,355; 27 % số lượt ngược gradient (L09-4-07) | Chỉ là kết quả. | **L09-4-07:** không có đường tính, không có lượt nào trên hình đi ngược gradient. Ba mũi tên đỏ đều đi sang trái. |

---

## Kiểm trình tự NT-RL-14 cho bài toán 2 (mười bước)

| # | Bước | Ở đâu | Đánh giá |
|---|---|---|---|
| 1 | Bài toán | L09-1-12 (mạch 1) | Đạt, ngoài phạm vi chấm. |
| 2 | Ví dụ | xe đua, L09-1-08…11 | Đạt. |
| 3 | Ứng dụng có nguồn | AlphaGo, L09-1-10 | Ngoài phạm vi chấm. Mạch 4 không quay lại ứng dụng này ở phần đánh giá (xem P9). |
| 4 | Tính chất | mạch 3 | Đạt. |
| 5 | Ý tưởng + một cập nhật tính tay | L09-4-01, L09-4-02 | Có. Nhưng không nói vì sao ý tưởng này giải được bài toán 2 (không cực đại, xác suất đổi mượt, vượt trần 2). |
| 6 | "Thuật toán." với listing, hàm con có tên | L09-4-03 | Có. SINH-LƯỢT và TÍNH-LỢI-TỨC chỉ có tên, không có thân. |
| 7 | Chạy tay hiện dần, ngay sau listing | L09-4-04 | Có, đúng vị trí. Thứ tự hiện (từ $t=0$ xuống) ngược chiều tính lợi tức. Cột chưa ghi số dòng listing. |
| 8 | Cài đặt, không mã | L09-4-05 | Có. Còn tên hàm kiểu mã (`sample_action`, …) chưa được giải thích. |
| 9 | Đánh giá (điểm bất động và hội tụ, chệch–phương sai, chi phí) | L09-4-06 → 07 → 08 → 09 | Đủ ý. "Điểm bất động" ($\nabla J=0$, trên xe đua là đỉnh $\Delta\approx-1{,}27$) không được nêu tường minh. Thiếu câu giới hạn mở có gọi tên **đường cơ sở**: trong cả bài, tên này chỉ xuất hiện ở trang Tài liệu tham khảo (L09-5-06). |
| 10 | Cải tiến → bài tập | Cải tiến thuộc Bài 10 (đúng ranh giới). Câu hỏi L09-4-10, bài tập L09-4-11, bài tập tổng hợp có lời giải L09-4-12/13 | Bài tập tổng hợp có lời giải đúng chỗ, ở cuối mạch nội dung cuối. L09-4-10 và L09-4-12 hỏi cùng một tình huống. |

**Điểm trừ "Mạch dẫn dắt" do lệch trình tự hoặc chuyển thiếu lý do:**

- **(a) L09-4-08 vào đột ngột.** "Nhiều cài đặt bỏ $\gamma^t$" không có động cơ. Động cơ tự nhiên nằm ở hai trang khác: phương sai lớn (L09-4-07) và "mỗi lượt chỉ dùng một lần" (L09-4-09). Câu này lại đứng sau L09-4-08.
- **(b) Bước đánh giá thiếu giới hạn mở và tên "đường cơ sở"** (yêu cầu ranh giới với Bài 10).
- **(c) Hai cặp trang trùng vai trò.**
  - L09-4-02 và L09-4-04 có cùng một khuôn bảng. Trang ý tưởng không có điểm nhìn riêng (dấu, độ lớn, tác động lên xác suất).
  - L09-4-10 hỏi đúng tình huống của Bài tập 09.10, nên lời giải câu hỏi làm lộ đáp số (c) của bài tập.
- **(d) Bài tập 09.16 (L09-4-11) đổi sang cách tham số hóa khác** (một đặc trưng trạng thái, hai hành động 0/1) mà không câu nào nối với xe đua.

---

## Kiểm các yêu cầu chung và ranh giới

- **Trang tiêu đề mạch L09-4-00:** năm cụm, đều là kiến thức thu được sau mạch. Đạt.
- **Giả thiết:**
  - L09-4-06 nêu đúng giả thiết như ghi chú: lượt do $\pi_\theta$ hiện tại sinh, $\theta$ cố định trong lượt.
  - L09-4-09 chỉ ghi Robbins–Monro. Nếu ghi chú còn giả thiết phương sai của $\widehat g$ bị chặn hay gradient của $J$ Lipschitz thì phải lên trang. Cần đối chiếu với ghi chú; tôi không có ghi chú để kiểm.
- **Câu cụt:** L09-4-03 có "khác ở hướng $\psi_\theta$, chiều tăng $J$". L09-4-07 có "27 % số lượt ngược gradient": "số lượt" thực ra là xác suất, "ngược gradient" chưa định nghĩa.
- **Mật độ ký hiệu nội dòng (trần 4, theo đếm của tôi):** L09-4-04 khoảng 6, L09-4-06 khoảng 5–6, L09-4-09 khoảng 6–7. L09-4-07 có hình nên trần 40 âm tiết, mà chữ cộng nhãn hình đang ở khoảng 40–45.
- **Số hiệu trùng:** "Bài tập 09.16" (L09-4-11) trùng số với "Mệnh đề 09.16" ở L09-3-11. Sinh viên dễ lẫn.
- **Trần trang:** deck đang ở 72 trang (13 + 22 + 16 + 14 + 7), đúng trần. Mọi đề xuất dưới đây đều không thêm trang: thay chữ bằng hình, hoặc chuyển chữ giữa các trang.

---

## Góp ý theo trang (ưu tiên giảm dần)

### P1. L09-4-04: chạy tay hiện theo đúng chiều tính và khớp từng dòng listing

- **Thêm một dải hình nhỏ phía trên bảng:** quỹ đạo Mát →(nhanh, +2) Nóng →(chậm, +1) Mát →(nhanh, +2) Nóng →(nhanh, −10) Quá nhiệt.
- **Đổi thứ tự bấm:**
  1. Hiện cột quỹ đạo của cả bốn hàng (dòng 2.1).
  2. Hiện cột $G_t$ **từ dưới lên**, $t=3\to0$. Mỗi ô có mũi tên nhỏ "$G_t=R_{t+1}+\tfrac12G_{t+1}$" (dòng 2.2).
  3. Hiện cột $\psi_t$ (dòng 2.3, HÀM-ĐIỂM).
  4. Hiện tích $\gamma^tG_t\psi_t$ và cột "góp vào".
  5. Hiện $\widehat g$ và $\Delta$.
  6. Hiện dòng 2.4.
- **Ghi "dòng 2.x" lên đầu mỗi cột.**
- **Chuyển $\theta=(\tfrac18;-\tfrac18)$, $p_{\mathrm M}$, $p_{\mathrm N}$ vào một hàng "sau dòng 2.4" của bảng** để giảm ký hiệu nội dòng. Số trong ô bảng không tính.

### P2. L09-4-03: listing đủ thân cho hai hàm con then chốt

- **Gộp CẬP-NHẬT-CHÍNH-SÁCH vào dòng 2.4** ($\theta\leftarrow\theta+\alpha\widehat g$ ▷ tăng gradient) để lấy chỗ.
- **Thêm thân cho hai hàm ở cột phải** (khoảng 13 dòng, dưới trần 14):
  - SINH-LƯỢT($\pi_\theta$): quan sát $S_0$ → lặp tới khi kết thúc: $A_t\sim\pi_\theta(\cdot\mid S_t)$ ▷ lấy mẫu, không argmax; nhận $R_{t+1},S_{t+1}$.
  - TÍNH-LỢI-TỨC: $G\leftarrow0$; với $t=T-1,\dots,0$: $G\leftarrow R_{t+1}+\gamma G$; $G_t\leftarrow G$.
- **Viết lại câu cuối cho đủ nghĩa:** "Giống dự đoán Monte Carlo bằng gradient ở chỗ chờ hết lượt và dùng lợi tức thực. Khác ở chỗ hướng cập nhật là hàm điểm $\psi_\theta$ và bước đi theo chiều tăng $J$."

### P3. L09-4-01 và L09-4-02: nối ý tưởng với bài toán 2 và cho trang ý tưởng một điểm nhìn riêng

- **L09-4-02: thay dòng "Nhắc lại" về $\Delta,p_{\mathrm M},p_{\mathrm N}$ bằng hình hai cặp cột.**
  - Cặp cột: xác suất chọn nhanh ở Mát và ở Nóng, trước và sau bước: $0{,}50\to0{,}18$ và $0{,}50\to0{,}05$.
  - Bên cạnh là thang $J$: 1,41 → 2,28, kèm vạch nét đứt "luôn chậm: 2, tốt nhất trong các chính sách tham lam".
  - Hình này trả lời thẳng "vì sao REINFORCE giải được bài toán 2".
- **Bổ sung câu "Trực quan." cho đủ lý do:** "Lợi tức âm làm giảm xác suất của hành động đã chọn. Bước cuối mạnh nhất vì $-10$ ở Nóng và mức nóng 2 nhân đôi hàm điểm."
- **Thêm một dòng ngắn:** "Với đặc trưng mức nóng, $\psi$ luôn có dạng $(g;-g)$, nên chỉ $\Delta$ đổi." Dòng này giải thích vì sao bảng chỉ cần cột cuối.
- **Đưa bảng $\psi$ tại $\theta=0$ (Mát $\pm\tfrac12$, Nóng $\pm1$) thành dòng "Nhắc lại:"** ở L09-4-02 hoặc L09-4-04, thay cho nhắc lại $\Delta$.
- **L09-4-01: thêm một nhãn ở khối cập nhật của sơ đồ vòng:** "không cực đại: $\theta$ đổi ít thì xác suất đổi ít". Có thể thêm một dòng so với sai phân hữu hạn: "một lượt cho cả vector gradient, không cần $d+1$ nhóm lượt". Nếu vượt 40 âm tiết thì rút gọn chú thích (1)/(2).

### P4. L09-4-06: vẽ "không chệch" thay vì chỉ nêu số

- **Thêm hình phân phối của $\widehat g_{\mathrm{ch}}$ tại $\theta=0$.**
  - Biểu đồ tần suất trên khoảng 10 000 lượt mô phỏng.
  - Đánh dấu ba lượt đã tính tay: lượt ngắn $\tfrac{13}2$ (xác suất $\tfrac18$), lượt 2 bằng $3$ (xác suất $\tfrac1{16}$), lượt 1 bằng $\tfrac12$ (xác suất $\tfrac1{128}$).
  - Vạch trung bình $\tfrac{414}{289}\approx1{,}43$, dải $\pm2{,}355$, vùng $\widehat g_{\mathrm{ch}}<0$ tô nhạt ghi "27 %".
- **Chuyển hai dòng "độ lệch chuẩn…" và "27 %…" từ L09-4-07 sang đây.** Hình là đường tính của chúng.
- **Thêm "Nhắc lại:"** $\nabla J(0)=(\tfrac{414}{289};-\tfrac{414}{289})$, đã tính bằng đạo hàm hệ Bellman ở mạch trước.

### P5. L09-4-07: mỗi nguồn phương sai gắn với một mũi tên, thêm giới hạn mở

- **Thêm vạch ngang $J=2$** ("luôn chậm") **và điểm đỉnh** 2,29 tại $\Delta\approx-1{,}27$.
- **Gắn lý do vào từng mũi tên:**
  - Lượt ngắn: "−10 chỉ chiết khấu một lần, bước dài, vượt đỉnh".
  - Lượt 1: "bốn hạng bù trừ, bước ngắn".
- **Thêm một mũi tên sang phải để có ví dụ "ngược gradient".** Tôi tính lại được lượt "nhanh bốn lần ở Mát (ba lần ở lại Mát) rồi nhanh ở Nóng": $\widehat g=(-\tfrac{11}8;\tfrac{11}8)$, $\Delta=+\tfrac{11}{16}$, $J$ giảm, xác suất lượt $\tfrac1{512}$. Tác giả cần kiểm lại.
- **Thêm một dòng về nguồn "lợi tức":** "Ở lượt 2, chậm ở Mát tốt hơn nhanh ($q_\pi$: $\tfrac{29}{17}>\tfrac{19}{17}$) nhưng vẫn bị giảm xác suất, vì cả lượt kết thúc xấu."
- **Thêm dòng giới hạn mở:** "Giới hạn mở: phương sai lớn; hướng xử lý có tên **đường cơ sở** (baseline)." Chỉ gọi tên, không giải thích, đúng ranh giới với Bài 10.

### P6. L09-4-08: động cơ, lý do, nhãn phi ví dụ đúng khung, và vẽ trên đường $J$

- **Câu mở:** "Phương sai lớn và mỗi lượt chỉ dùng một lần, nên nhiều cài đặt bỏ $\gamma^t$ hoặc dùng lại lượt cũ. Cả hai làm ước lượng chệch."
  - Dòng chi phí "$O(Td)$, chỉ dùng một lần" chuyển từ L09-4-09 sang đây, làm cầu nối.
- **Đổi nhãn bảng cho đúng khung "phi ví dụ vi phạm đúng một thuộc tính":**
  - "Phi ví dụ 1, bỏ $\gamma^t$: sai công thức của định lý."
  - "Phi ví dụ 2, lượt sinh ở $\theta=0$, hàm điểm tính ở $\theta$ mới: lượt không do $\pi_\theta$ hiện tại sinh."
  - Ghi rõ $\theta=(\tfrac34;-\tfrac34)$ là "$\theta$ sau bước trên lượt 2".
- **Thay bảng bằng mũi tên kỳ vọng trên chính đường $J(\Delta)$ của L09-4-07.**
  - Tại $\Delta=0$: mũi tên đúng dài 1,43, mũi tên bỏ $\gamma^t$ dài 11 (gấp khoảng 7,7 lần).
  - Tại $\Delta=-\tfrac32$: mũi tên đúng chỉ sang phải về đỉnh; hai mũi tên chệch chỉ sang trái, xa đỉnh.
  - Số cụ thể giữ thành nhãn.
- **Nối số lượt 1:** "$(\tfrac{81}8)$ so với $(\tfrac12)$ khi có $\gamma^t$: các bước muộn nặng như bước đầu."

### P7. L09-4-09: hội tụ có trực giác, khớp thí nghiệm với giả thiết

- **Nghĩa của hai điều kiện:** "tổng vô hạn: đi được đủ xa; tổng bình phương hữu hạn: nhiễu tắt dần".
- **Điểm bất động:** "kỳ vọng của bước bằng 0 khi $\nabla J=0$. Trên xe đua, $J$ chỉ phụ thuộc $\Delta$ và có một đỉnh, nên điểm dừng là $\Delta\approx-1{,}27$."
- **Thêm hình đường học:** $J(\theta_k)$ theo lượt $k=1..1000$, $\alpha=\tfrac1{32}$, trung bình nhiều lần chạy kèm dải. Các vạch 1,41 (đầu), 2 (luôn chậm), 2,29 (đỉnh). Chú thích: "$\alpha$ cố định không thỏa Robbins–Monro: $\Delta$ dao động quanh đỉnh, $J$ trung bình 2,24."
- **Nếu ghi chú có:** một dòng ứng dụng nối lại L09-1-10, "mạng chính sách của AlphaGo được chỉnh bằng cập nhật này qua tự chơi, lợi tức ±1 cuối ván (Silver và cộng sự 2016)".
- **Giảm ký hiệu nội dòng** bằng cách chuyển dòng chi phí sang L09-4-08 (xem P6).

### P8. Thứ tự các trang đánh giá (không thêm trang)

Đề xuất: L09-4-06 (không chệch ⇒ điểm bất động) → L09-4-09 (hội tụ) → L09-4-07 (phương sai, giới hạn mở) → L09-4-08 (chi phí, rồi hai biến thể chệch) → L09-4-10.

Thứ tự này theo đúng ngoặc đơn của NT-RL-14 và cho mỗi lần chuyển trang một lý do: phương sai lớn → cần nhiều lượt → muốn dùng lại lượt hay bỏ trọng số → chệch.

### P9. L09-4-10: câu hỏi không trùng bài tập, lời giải có lý do

- **Cách 1, giữ câu hỏi:** sửa lời giải thành "cả ba hạng có $G_t<0$; hạng ở Nóng lớn nhất kéo $\Delta$ giảm thêm, xa đỉnh $-1{,}27$; không chệch chỉ là đúng trung bình".
- **Cách 2, đổi câu hỏi để kiểm một giả thiết:** "Chọn $A_t$ bằng argmax của $\pi_\theta$ thay vì lấy mẫu thì $\widehat g$: A. vẫn không chệch; B. chệch, vì lượt không do $\pi_\theta$ sinh; C. luôn bằng 0." Cách này tránh lộ đáp số của Bài tập 09.10.

### P10. L09-4-11: nối bài tập với ví dụ chung

Thêm một dòng: "Xe đua là trường hợp riêng: $d=1$, $x(s)=o(s)$, tham số là $\Delta$, $A=1$ là nhanh; khi đó $P=\Lambda(o(s)\Delta)$, đúng $p_{\mathrm M}=\Lambda(\Delta)$, $p_{\mathrm N}=\Lambda(2\Delta)$."

Dòng này giữ được một cách tham số hóa và dùng đúng chữ "trường hợp riêng". Nếu tệp bài tập có bài làm trên xe đua (09.14 hay 09.11) thì có thể thay bằng bài đó.

### P11. L09-4-05 và L09-4-13: tinh chỉnh

- **L09-4-05:**
  - Thay "argmax làm mất tính không chệch" bằng "argmax cho chính sách tất định: lượt không còn do $\pi_\theta$ sinh, trái giả thiết của trang tính đúng".
  - Bỏ hoặc giải thích các tên `sample_action`, `compute_returns`, `reinforce_loss`.
  - Thêm một dòng kiểm: "lượt 1 tại $\theta=0$: $-\nabla L=(\tfrac12;-\tfrac12)$, đúng $\widehat g$ của trang chạy tay".
- **L09-4-13, câu (c):** thêm "$\Delta\approx-4{,}45$, xa hơn đỉnh $-1{,}27$" để nối với hình ở L09-4-07.

---

## Câu hỏi cho tác giả

1. **Hàm mất mát thay thế (L09-4-05):** có tính là "khái niệm mới" phải đi đủ khung định nghĩa → ví dụ → phi ví dụ → tính chất → liên hệ thực tế không? Nếu có, deck đang ở trần 72 trang nên phải bỏ một trang khác. Tôi chưa trừ điểm vì chỗ này.
2. **Tên hàm kiểu mã trong dòng chữ** ở trang Cài đặt có bị tính là "đoạn mã" hay "mã nội bộ" không?
3. **Nhãn "Phi ví dụ:"** dùng xuyên suốt deck nhưng không có trong danh sách nhãn được phép. Có bổ sung nó vào danh sách không?
4. **Thứ tự trong ngoặc của bước đánh giá** (điểm bất động và hội tụ → chệch–phương sai → chi phí) là bắt buộc hay chỉ là danh mục? Tôi chỉ ghi lệch thứ tự như góp ý, không trừ riêng.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy việc của mạch (một lượt thay kỳ vọng) và vì sao cần. Nhưng muốn nối kết quả với bài toán 2 (vượt trần 2 của chính sách tham lam), sinh viên phải nhớ L09-1-11, vì L09-4-02 và L09-4-07 không nói. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: ý tưởng và lý do không chệch kể được. Nhưng SINH-LƯỢT (lấy mẫu) và TÍNH-LỢI-TỨC (đi ngược) chỉ có tên ở L09-4-03, và L09-4-04 hiện $G_0$ trước các phần thưởng sau. |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: các trang đúng trình tự NT-RL-14. Còn L09-4-08 vào đột ngột, thiếu giới hạn mở và tên "đường cơ sở", L09-4-02/04 và L09-4-10/12 trùng vai trò, bài tập 09.16 không nối với xe đua. |
| Trực quan hóa | 7,5 | Giữa mốc 7 và 8: sơ đồ vòng (L09-4-01) và đường $J(\Delta)$ (L09-4-07) mang ý chính. Nhưng chạy tay, không chệch, chệch và hội tụ vẫn chỉ là bảng hoặc chữ, hình $J$ thiếu vạch trần 2. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: công thức $\widehat g$ có dòng thay số đầy đủ trên hai lượt. Còn $\tfrac{414}{289}$, 2,355, 27 % và hai điều kiện Robbins–Monro chưa có đường tính hay nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: tính không chệch có số và dòng chứng minh, phương sai có hình. Nhưng hội tụ thiếu trực giác (điểm dừng là đỉnh $-1{,}27$, $\alpha$ cố định trái giả thiết), và hai cách gây chệch chỉ có số, không có lý do. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: dòng 2.3 và chú thích "cùng θ" gắn với định lý và giả thiết. Nhưng yêu cầu lấy mẫu của dòng 2.1 (lượt do $\pi_\theta$ sinh) chỉ thấy ở trang Cài đặt, không có trong listing. |
