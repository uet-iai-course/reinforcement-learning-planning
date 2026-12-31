# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường và lập kế hoạch · Bài 09", Bài 09 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-09-double-dqn-va-gradient-chinh-sach.html` tại `ea96c3e` cộng thay đổi chưa commit; 13 trang (L09-1-01, L09-1-02, L09-1-03, L09-1-04, L09-1-05, L09-1-06, L09-1-07, L09-1-08, L09-1-09, L09-1-10, L09-1-11, L09-1-12, L09-1-13).
- Điểm: Ý đồ của mạch 7,5; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,0; Trực quan hóa 7,5; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 7,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Học tăng cường và lập kế hoạch · Bài 09" (mạch 1) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-09-double-dqn-va-gradient-chinh-sach.html#/1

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
Ảnh đính kèm là 13 trang của phần này, đúng thứ tự trình chiếu (L09-1-01, L09-1-02, L09-1-03, L09-1-04, L09-1-05, L09-1-06, L09-1-07, L09-1-08, L09-1-09, L09-1-10, L09-1-11, L09-1-12, L09-1-13), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L09-1-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
Tôi đã đọc hết 13 ảnh, `mach.md` và `cac-mach-khac.md`. Báo cáo dưới đây chỉ chấm mạch 1.

---

# Báo cáo mạch 1, Bài 09 (L09-1-01 → L09-1-13)

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Bài 08 dạy DQN. DQN dùng phép cực đại trên giá trị ước lượng ở hai chỗ: khi tính mục tiêu và khi chọn hành động. Trên xe đua, phép cực đại ở mục tiêu chọn đúng hành động có giá trị bị báo cao nhất so với giá trị đúng (L09-1-05). Trên CartPole, mạng báo 108,5, vượt cận 100 của mọi lợi tức (L09-1-06). Trên Atari, giá trị tăng vọt đúng lúc điểm giảm (L09-1-07). Phép cực đại ở bước chọn làm chính sách tham lam chỉ còn hai lựa chọn, "luôn chậm" hoặc "luôn nhanh", và nhảy giữa hai lựa chọn này khi $\theta$ đổi rất ít (L09-1-08, L09-1-09). Trong khi đó, một chính sách ngẫu nhiên đạt $J\approx2{,}28$, cao hơn mọi chính sách tham lam (L09-1-11). Từ hai hiện tượng đó, mạch nêu hai bài toán (L09-1-12) và câu hỏi trung tâm (L09-1-13).

Những chỗ không rút ra được từ trang chiếu:
- **L09-1-05:** Mạch nói mục tiêu "chệch lên", nhưng dòng thay số lại cho $y=\tfrac{79}{32}<\tfrac{13}{4}$, tức mục tiêu *thấp hơn* giá trị đúng. Trang không giải thích mâu thuẫn này. Sinh viên dễ kết luận ngược lại rằng mục tiêu chệch xuống.
- **L09-1-05, L09-1-09:** Các giá trị $\theta$ (sau bước 2, 3, 4) lấy từ đâu thì trang không nói. Trang không nhắc Ví dụ 08.11 hay lượt chạy DQN của Bài 08.
- **L09-1-08:** Không nói chính sách tối ưu $\pi_*$ là gì: nhanh ở Mát, chậm ở Nóng. Không nói vì sao nó nằm ngoài lớp tham lam. Đây lại chính là lý do phải học chính sách trực tiếp.
- Chữ "tất định" không xuất hiện trên trang nào. Giới hạn "chính sách tham lam chỉ chọn được chính sách tất định" phải tự suy ra.

### 2. Các phương pháp xuất hiện

| Phương pháp | Kể lại từ mặt trang | Chỗ hổng |
|---|---|---|
| Mục tiêu DQN (nhắc lại) | Ý tưởng: lấy phần thưởng cộng giá trị chiết khấu của hành động tốt nhất ở quan sát kế, theo mạng mục tiêu. Các bước: nhận mẫu chuyển, xem trạng thái kế đã kết thúc chưa, nếu chưa thì hỏi mạng mục tiêu giá trị từng hành động và lấy lớn nhất. | Mục tiêu $y$ dùng làm nhãn hồi quy cho $Q_\theta(O,A)$: không rút ra được từ trang chiếu (L09-1-05), phải nhớ Bài 08. |
| Chính sách tham lam theo $Q_\theta$ | Ở mỗi trạng thái, chọn hành động có giá trị ước lượng lớn hơn. Vì đặc trưng chỉ là mức nóng (luôn dương), hiệu hai giá trị cùng dấu ở cả hai trạng thái, nên chỉ có hai chính sách. | Không nêu vì sao việc "nhảy" là có hại. Sinh viên phải tự nối L09-1-09 (bước 3 chọn nhanh) với cột $J$ ở L09-1-08 ($J$ rơi từ 2 xuống $-\tfrac23$). |
| Tính $J$ của một chính sách bằng hệ Bellman | Viết giá trị Mát, Nóng theo xác suất hành động và đồ thị, rồi giải hệ hai ẩn (L09-1-08, L09-1-11). Kể được đầy đủ. | Dòng $\pi_*$: $\tfrac72$ không có đường tính: không rút ra được từ trang chiếu (L09-1-08). |
| DQN kép | Chỉ có: "chỉ đổi dòng tính mục tiêu" (L09-1-07), cụm "tách chọn khỏi đánh giá" trên bìa (L09-1-01) và nhãn "tách chọn, đánh giá" ở sơ đồ (L09-1-04). | Ý tưởng một mạng chọn, mạng khác đánh giá, và vì sao cách đó chữa được L09-1-05: không rút ra được từ trang chiếu. Ở mạch mở đầu việc này chấp nhận được, nhưng L09-1-05 cũng chưa gợi ý hướng chữa. |
| Gradient chính sách (AlphaGo) | "Gradient chính sách chỉnh nó qua tự chơi" (L09-1-10). | Gradient chính sách làm gì (tăng xác suất các nước của ván thắng): không rút ra được từ trang chiếu. Tên này dùng lần đầu mà không được giải thích. |
| REINFORCE | Chỉ có tên (L09-1-03) và nhãn "lấy mẫu lượt" (L09-1-04). | Ở mạch mở đầu không đòi hơn. |

### 3. Các công thức chính

- **$y=R+\gamma(1-Z)\max_{a'}Q_{\theta^-}(O',a')$ (L09-1-05):** $R$ là phần thưởng. $\gamma$ chiết khấu phần tương lai. $(1-Z)$ tắt phần tương lai khi trạng thái kế kết thúc. $\max$ lấy giá trị lớn nhất mà mạng mục tiêu báo ở quan sát kế. Tất cả kể được. Riêng "sai số" trong câu kết ("ô có sai số dương lớn nhất") chưa được định nghĩa và chưa được tính trên trang. Sinh viên phải tự tính $\tfrac{15}{16}-(-10)$: không rút ra được từ trang chiếu.
- **$G_0<\sum_k0{,}99^k=100<108{,}5$ (L09-1-06):** Lợi tức bị chặn bởi tổng chuỗi hình học, còn ước lượng vượt cận này. Kể được. Tuy vậy, $G_0=99{,}3$ trên hình là lợi tức của lượt nào, và 108,5 do mạng nào, sau bao lâu huấn luyện: không rút ra được từ trang chiếu.
- **$Q_\theta(s,\mathrm{nh})-Q_\theta(s,\mathrm{ch})=o(s)\Delta$ (L09-1-08):** Rút được từ $Q_\theta(o,a)=o\,\theta_a$ ở L09-1-02. Kể được.
- **$J=2+\tfrac12(\tfrac12J+\tfrac12(-10))$ (L09-1-08):** 2 là phần thưởng nhanh ở Mát, $\tfrac12$ đầu là $\gamma$, hai nửa sau là về Mát hoặc sang Nóng, $-10$ là phần thưởng khi ở Nóng chọn nhanh rồi kết thúc. Kể được nhờ đồ thị L09-1-02.
- **Hệ Bellman ở L09-1-11:** Kể được. Nhưng tiêu đề nói "cùng đặc trưng", trong khi trang không cho thấy cặp $(\tfrac14;\tfrac1{10})$ sinh từ mức nóng thế nào: không rút ra được từ trang chiếu.
- **$J(\theta)=\mathbb E_{\pi_\theta}[G_0]$ (L09-1-12):** $J$ là lợi tức kỳ vọng từ đầu lượt, đã gặp ở L09-1-08. Ký hiệu $\pi_\theta$ ("chính sách có tham số $\theta$") và nghĩa của "khả vi" (theo $\theta$) dùng lần đầu mà không được giải thích.

---

## Nhận xét theo trang

**L09-1-01 (bìa).** Phần sau dấu hai chấm, "tách chọn khỏi đánh giá, học trực tiếp chính sách", đã nêu sẵn lời giải của cả hai bài toán. Như vậy là một câu luận điểm, trái yêu cầu của tác giả. Đề xuất chỉ giữ "DQN kép và gradient chính sách".

**L09-1-02 (tiên quyết và quy ước).**
- Trang có khoảng 5–6 ký hiệu nội dòng: $\gamma$, $o(\mathrm M)$, $o(\mathrm N)$, $Q_\theta(o,a)=o\theta_a$, $\theta=(\cdot;\cdot)$, $\pi(a\mid s)=\tfrac12$. Luật cho phép tối đa 4. Số âm tiết khoảng 40–45, sát hoặc vượt trần 40 của trang có hình.
- Cách sửa: chuyển $Q_\theta(o,a)=o\,\theta_a$ thành công thức hiển thị (trang mới có 1). Viết "chính sách đều" bằng lời: "mỗi hành động xác suất một nửa".
- Trang tên "Tiên quyết" nhưng không liệt kê tiên quyết. Đề xuất thêm một dòng: "Tiên quyết: DQN, bộ nhớ phát lại, mạng mục tiêu (Bài 08); hai lượt dưới đây là của Ví dụ 08.11." Hiện mạch 1 không có chỗ nào nhắc Ví dụ 08.11, trái yêu cầu "tiếp nối Ví dụ 08.11".
- Cạnh "Nóng, chậm: về Mát" được tô vàng mà không có lời giải thích. Nên chú thích lý do tô (đây là chuyển $\tau_1$) hoặc bỏ tô.

**L09-1-03 (mục tiêu học tập).** Đạt luật: 5 dòng. Các tên DQN kép, Q-learning kép, softmax, hàm điểm, REINFORCE xuất hiện lần đầu ở đây mà không có tên tiếng Anh hay lời giải thích. Xem mục Câu hỏi cho tác giả.

**L09-1-04 (nội dung).** Câu dẫn "cùng một nguồn" gom hai bài toán rất tốt. Nhưng sơ đồ neo thiếu nút cải tiến Q-learning kép ở nhánh trái, và mục 2 của danh sách cũng không nhắc tên này. Luật yêu cầu sơ đồ neo đi theo chuỗi bài toán → thuật toán chính → cải tiến. Đề xuất thêm nút "cải tiến: Q-learning kép, hai bảng học riêng" dưới nút DQN kép, và sửa mục 2 thành "Chệch dương của phép cực đại, DQN kép và Q-learning kép".

**L09-1-05 (ví dụ của bài toán 1).** Đây là chỗ cần sửa trước hết.
- Câu "Cực đại chọn đúng ô có sai số dương lớn nhất" dễ đọc thành "chọn đúng" theo nghĩa "chọn đúng đắn". Ngay dòng trên lại cho $y<\tfrac{13}4$. Sinh viên không thấy được "chệch lên" trên ví dụ.
- Bảng nên thêm một hàng "sai số = ước lượng − giá trị đúng": chậm $\tfrac34-\tfrac52=-\tfrac74$, nhanh $\tfrac{15}{16}-(-10)=+\tfrac{175}{16}$.
- Nên thay dòng so sánh với $\tfrac{13}4$ bằng một câu giải thích: "Mục tiêu dùng giá trị báo của nhanh ở Nóng, $\tfrac{15}{16}$, trong khi giá trị đúng của nó là $-10$. Mọi ước lượng còn thấp vì mạng mới học ba bước, nên $y$ chưa vượt giá trị đúng. Nhưng ô được chọn luôn là ô bị báo cao nhất so với giá trị đúng."
- Ghi nguồn của $\theta$: "sau bước 4 của Ví dụ 08.11".

**L09-1-06 (CartPole).**
- Không có nguồn: mạng nào, sau bao nhiêu bước, ai chạy.
- $G_0=99{,}3$ đứng trơ trọi. Nếu đó là lợi tức của lượt dài nhất (500 bước) thì nên ghi $G_0=\tfrac{1-0{,}99^{500}}{1-0{,}99}\approx99{,}3$.
- Theo TB25, ví dụ ngoài ví dụ chung chỉ còn một dòng kết quả. Trang này có hình và chuỗi bất đẳng thức, gần với một ví dụ thứ hai. Đề xuất gộp thành một dòng kết quả có nguồn vào trang ứng dụng Atari (xem phần bố cục đề xuất).

**L09-1-07 (ứng dụng Atari).**
- Không ghi nguồn (van Hasselt, Guez và Silver, 2016), trái yêu cầu "ứng dụng thực tế có nguồn".
- Trang không có hình, trong khi nội dung là một quá trình theo thời gian.
- "giá trị DQN báo" nên viết rõ là "giá trị ước lượng của mạng DQN".
- "thử trên 49 trò Atari" là cụm thiếu chủ ngữ.

**L09-1-08 (chính sách tham lam).**
- Trang đưa vào hai phần tử mới cùng lúc là $\Delta$ và $J$, trong khi luật cho tối đa 1.
- Dòng $\pi_*$: $\tfrac72$ không nói $\pi_*$ là "nhanh ở Mát, chậm ở Nóng". Trang cũng không kết luận rằng $\pi_*$ nằm ngoài lớp tham lam vì hai trạng thái cần hai hành động khác nhau, trong khi đặc trưng mức nóng luôn dương.
- Câu "Vì $o(s)>0$…" thiếu một vế: "hiệu cùng dấu ở Mát và Nóng".
- Thiếu chữ "tất định".

**L09-1-09 (đổi đột ngột).**
- "Ba bước DQN cho ba giá trị $\theta$" là câu thiếu bối cảnh: bước của lượt chạy nào?
- Một quá trình nhảy bậc đang được viết bằng bảng. Bảng cũng thiếu hệ quả: $\Delta$ chỉ đổi $\tfrac3{32}$ mà $J$ rơi từ 2 xuống $-\tfrac23$.

**L09-1-10 (ứng dụng AlphaGo).**
- Không có nguồn (Silver và cộng sự, 2016). Nguồn này cũng vắng ở trang Tài liệu tham khảo của bài.
- "Gradient chính sách" dùng lần đầu mà không giải thích.
- "mạng đã khởi tạo nó" nên viết rõ: "mạng học từ ván cờ của người".
- Trang chưa nối với bài toán 2. Nên thêm một câu: "xác suất mỗi nước đổi mượt theo tham số, nên một ván thắng chỉ tăng nhẹ xác suất các nước đã đi".

**L09-1-11 (câu hỏi).** Câu hỏi tốt, tính toán đúng: $9v(\mathrm M)=20+v(\mathrm N)$, $31v(\mathrm N)=9v(\mathrm M)-4$, $J=\tfrac{308}{135}\approx2{,}28$. Hình trục $J$ rất tốt. Chỉ có "cùng đặc trưng" ở tiêu đề là chưa có căn cứ trên trang. Nên thêm nửa câu: "ở Nóng mức nóng gấp đôi, nên xác suất nhanh giảm mạnh hơn ($\tfrac1{10}$ so với $\tfrac14$)".

**L09-1-12 (so sánh hai bài toán).** Câu cuối, "DQN kép vẫn chọn bằng phép cực đại nên $J\le2$", là một cầu nối quý, giải thích vì sao cần bài toán 2 riêng. Nhưng trang này đặt hai phát biểu bài toán *sau* ví dụ và ứng dụng (xem phần kiểm trình tự). $\pi_\theta$ chưa được giải thích.

**L09-1-13 (vấn đề trung tâm).** Đúng NT11.

---

## Kiểm trình tự NT-RL-14 cho cả bài

Theo lời dặn, chỉ các lệch ở mạch 1 tính vào điểm. Các lệch ở mạch khác chỉ ghi để tác giả biết.

| Bước | Bài toán 1 | Bài toán 2 |
|---|---|---|
| 1. Bài toán | L09-1-12, đặt **sau** ví dụ và ứng dụng ✗ | L09-1-12, đặt **sau** ví dụ và ứng dụng ✗ |
| 2. Ví dụ | L09-1-05 ✓, nhưng thiếu dòng "sai số" và nguồn $\theta$ | L09-1-08, -09, -11 ✓ |
| 3. Ứng dụng có nguồn | L09-1-07 (cùng L09-1-06), **thiếu nguồn** ✗ | L09-1-10, **thiếu nguồn** ✗ |
| 4. Tính chất | L09-2-01…06: $\beta\ge0$, $\beta=\tfrac5{16}$, ước lượng kép $-\tfrac3{16}$, phi ví dụ ✓ | Mạch 3: $\pi_\theta$, softmax (trường hợp riêng), $J$, hàm điểm, định lý, kiểm $\tfrac{414}{289}$ ✓ |
| 5. Ý tưởng kèm một cập nhật tính tay | L09-2-07…09 ✓ | L09-4-01, -02 ✓ |
| 6. Listing có hàm con | L09-2-10, -10b ✓ | L09-4-03 ✓ |
| 7. Chạy tay hiện dần | L09-2-11, -12 ✓ | L09-4-04 ✓ |
| 8. Cài đặt | L09-2-13 ✓ | L09-4-05 ✓ (tên hàm `sample_action`… nên kiểm lại với luật "không mã") |
| 9. Đánh giá | L09-2-14 (chi phí, Atari) ✓; phạm vi bảo đảm nằm ở L09-2-18, *sau* phần cải tiến (lệch nhẹ, ngoài mạch 1) | L09-4-06…09 ✓ |
| 10. Cải tiến | Q-learning kép, vòng rút gọn L09-2-15…17 ✓ | Không có, đúng ranh giới với Bài 10. Tên "đường cơ sở" chỉ xuất hiện ở trang Tài liệu tham khảo (L09-5-06); nên đặt ở L09-4-07 hoặc L09-4-09 (ngoài mạch 1) |
| 11. Câu hỏi và bài tập | L09-2-19, -20 ✓ | L09-4-10, -11; bài tập tổng hợp có lời giải ở L09-4-13 ✓ |

**Các điểm trừ "Mạch dẫn dắt" ở mạch 1:**
1. Thứ tự bị đảo thành ví dụ → ứng dụng → bài toán (L09-1-05…L09-1-12), trong khi luật là bài toán → ví dụ → ứng dụng.
2. Không trang nào nói rõ đây là giới hạn mà Bài 08 để lại. L09-1-05 vào thẳng công thức.
3. Hai trang ứng dụng thiếu nguồn (L09-1-07, L09-1-10).
4. Sơ đồ neo thiếu cải tiến (L09-1-04).

---

## Đề xuất bố cục lại (giữ nguyên 13 trang)

Cả bài hiện có 13 + 22 + 16 + 14 + 7 = 72 trang, đúng trần. Vì vậy mỗi trang thêm vào phải đi kèm một trang được gộp hoặc bỏ.

| Trang mới | Nguồn | Nội dung |
|---|---|---|
| L09-1-01 | sửa | Bìa: "DQN kép và gradient chính sách". |
| L09-1-02 | sửa | Thêm dòng tiên quyết và Ví dụ 08.11. Giảm ký hiệu nội dòng như đã nêu. |
| L09-1-03, -04 | sửa -04 | Thêm nút Q-learning kép vào sơ đồ neo và tên vào mục 2. |
| **A. "Bài toán 1: mục tiêu bootstrap không chệch lên"** | mới, lấy hàng 1 của L09-1-12 | Câu dẫn: "Nhắc lại: mục tiêu DQN của Bài 08 lấy cực đại trên giá trị ước lượng của mạng mục tiêu." Công thức $y$. Đầu vào: mẫu chuyển, mạng trực tuyến, mạng mục tiêu. Đầu ra: một mục tiêu không chệch lên khi giá trị ước lượng có sai số. |
| **B. Ví dụ** | L09-1-05 sửa | Bảng có thêm hàng sai số. **Hình:** hai cột chậm, nhanh ở Nóng; trục dọc từ −11 đến 3. Chấm tròn là giá trị đúng ($\tfrac52$, $-10$), chấm thoi là ước lượng của mạng mục tiêu ($\tfrac34$, $\tfrac{15}{16}$). Mũi tên từ tròn đến thoi ghi sai số: $-\tfrac74$ ở chậm, $+\tfrac{175}{16}$ ở nhanh. Thoi cao nhất được viền đậm, ghi "cực đại chọn". Câu dưới hình: "Mục tiêu dùng giá trị của hành động dẫn tới Quá nhiệt; ô được chọn là ô bị báo cao nhất so với giá trị đúng." |
| **C. Ứng dụng: DQN kép trên Atari** | gộp L09-1-06 và -07 | **Hình sơ đồ** (ghi "phỏng theo van Hasselt, Guez và Silver, 2016"): hai khung Asterix, Wizard of Wor. Trục ngang là thời gian huấn luyện. Đường giá trị ước lượng của DQN tăng vọt, đường điểm của DQN rơi cùng lúc, đường giá trị của DQN kép đi ngang. Một dòng kết quả CartPole có nguồn: "mạng báo 108,5, vượt cận $\tfrac1{1-\gamma}=100$ của mọi lợi tức". |
| **D. "Bài toán 2: học trực tiếp chính sách tham số hóa"** | mới, lấy hàng 2 của L09-1-12 | Câu dẫn: "Cực đại còn ở bước chọn hành động; chính sách tham lam là tất định." Nêu $\pi_\theta$ bằng lời ("chính sách có tham số $\theta$, khả vi theo $\theta$"), phần tử mới duy nhất là $J(\theta)=\mathbb E_{\pi_\theta}[G_0]$. Đầu vào và đầu ra như hàng 2. |
| E. L09-1-08 | sửa | Bỏ phần định nghĩa $J$ (đã có ở D), nên chỉ còn một phần tử mới là $\Delta$. Thêm dòng "$\pi_*$: nhanh ở Mát, chậm ở Nóng, $J=\tfrac72$, nằm ngoài lớp tham lam". Để vừa trần âm tiết, rút câu dẫn "Cực đại còn ở bước chọn hành động" (đã chuyển sang D). |
| F. L09-1-09 | sửa | Thay bảng bằng **hình bậc thang**. Trục ngang $\Delta$ từ −2,5 đến 0,5, trục dọc xác suất chọn nhanh (0 hoặc 1), bậc nhảy tại 0. Ba điểm: $t=2$ ($\Delta=0$, $J=2$), $t=3$ ($\Delta=\tfrac3{32}$, $J=-\tfrac23$), $t=4$ ($\Delta=-\tfrac{153}{64}$, $J=2$). Câu kết: "$\Delta$ đổi $\tfrac3{32}$ là đủ đổi hẳn hành động ở cả hai trạng thái." |
| G. L09-1-10 | sửa | Thêm nguồn. **Hình chuỗi:** bàn cờ → mạng → bản đồ xác suất các nước → một ván tự chơi → kết quả thắng hoặc thua → tăng hoặc giảm nhẹ xác suất các nước đã đi. Giải thích "gradient chính sách" trong một vế câu. |
| H. L09-1-11 | sửa | Thêm nửa câu về "cùng đặc trưng". Kéo câu cuối của L09-1-12 vào Lời giải: "DQN kép vẫn chọn bằng cực đại, nên vẫn chỉ đạt $J\le2$." |
| I. L09-1-13 | giữ | |

Tổng: bỏ L09-1-12 (nội dung chia vào A, D, H), gộp L09-1-06 với -07, thêm A và D. Số trang không đổi, vẫn là 13.

---

## Câu hỏi cho tác giả

1. **L09-1-03:** Yêu cầu "mọi tên được giải thích ở lần dùng đầu" va với luật "một dòng mỗi mục tiêu". Tác giả có chấp nhận tên trên trang Mục tiêu là tên báo trước, được giải thích ở mạch tương ứng, hay muốn thêm tên tiếng Anh trong ngoặc (Double DQN, score function)?
2. **Trần 72 trang:** Nếu tác giả muốn giữ cả trang so sánh L09-1-12 lẫn hai trang bài toán A và D, phải bỏ thêm một trang ở mạch khác. Đề xuất ở trên chọn cách bỏ L09-1-12.
3. **Cấu trúc mạch theo NT-RL-14** ("một mạch tính chất + thuật toán chính, rồi một mạch cải tiến"): bài toán 1 gộp cải tiến vào mạch 2, còn bài toán 2 tách tính chất (mạch 3) và thuật toán (mạch 4). Đây có phải quyết định đã chốt không? Tôi không trừ điểm mạch 1 vì điểm này.
4. Nguồn Silver và cộng sự (2016) chưa có ở trang Tài liệu tham khảo (L09-5-06), nằm ngoài mạch này.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 7,5 | Giữa 7 và 8: thấy vì sao cần nhờ CartPole, Atari, cú nhảy của chính sách tham lam và câu hỏi 2,28; nhưng ví dụ ở L09-1-05 cho $y<\tfrac{13}4$ mà không giải thích, còn $\pi_*$ và nguồn $\theta$ phải lấy từ ngoài trang. |
| Hiểu trực quan thuật toán | 7,5 | Giữa 7 và 8: hai bài toán được đặc tả rõ ở L09-1-12, nhưng hướng chữa (một bản chọn, bản khác đánh giá; tăng xác suất của nước đi thắng) chỉ có ở cụm chữ trên bìa và L09-1-10, chưa nối với hiện tượng ở L09-1-05. |
| Mạch dẫn dắt | 7 | Mốc 7: các trang đúng, nhưng thứ tự bị đảo thành ví dụ → ứng dụng → bài toán, không nêu giới hạn Bài 08 khi vào L09-1-05, hai trang ứng dụng thiếu nguồn và sơ đồ neo thiếu cải tiến. |
| Trực quan hóa | 7,5 | Giữa 7 và 8: hình trục số ở L09-1-06 và L09-1-11 mang ý chính, nhưng sai số ở L09-1-05, cú nhảy bậc ở L09-1-09 và hai ứng dụng L09-1-07, L09-1-10 vẫn viết bằng bảng hoặc chữ. |
| Liên kết ví dụ–toán | 7,5 | Giữa 7 và 8: có dòng thay số ở L09-1-05, -08, -11; nhưng "sai số", $\pi_*=\tfrac72$, $G_0=99{,}3$ và 108,5 chưa có nghĩa hay đường tính trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: cận CartPole, lớp chỉ có hai chính sách tham lam và câu hỏi 2,28 đều có dòng lý do; riêng kết quả "cực đại chọn ô sai số dương lớn nhất" chỉ có số, thiếu trực giác vì sao điều đó đẩy mục tiêu lên. |
| Từ lý thuyết đến thuật toán | 7,5 | Giữa 7 và 8: sơ đồ neo và câu "$J\le2$" nối được bài toán với thuật toán, nhưng tính chất ở L09-1-05 chưa dẫn tới ý tách chọn khỏi đánh giá, và L09-1-09 chưa dẫn tới yêu cầu chính sách đổi mượt theo tham số. |
