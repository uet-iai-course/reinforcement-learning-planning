# Nhận xét của Claude CLI (thay Codex): mạch 2 "Chệch dương của phép cực đại và DQN kép", Bài 09 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-09-double-dqn-va-gradient-chinh-sach.html` tại `ea96c3e` cộng thay đổi chưa commit; 22 trang (L09-2-00, L09-2-01, L09-2-02, L09-2-03, L09-2-04, L09-2-05, L09-2-06, L09-2-07, L09-2-08, L09-2-09, L09-2-10, L09-2-10b, L09-2-11, L09-2-12, L09-2-13, L09-2-14, L09-2-15, L09-2-16, L09-2-17, L09-2-18, L09-2-19, L09-2-20).
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Chệch dương của phép cực đại và DQN kép" (mạch 2) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-09-double-dqn-va-gradient-chinh-sach.html#/2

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
Ảnh đính kèm là 22 trang của phần này, đúng thứ tự trình chiếu (L09-2-00, L09-2-01, L09-2-02, L09-2-03, L09-2-04, L09-2-05, L09-2-06, L09-2-07, L09-2-08, L09-2-09, L09-2-10, L09-2-10b, L09-2-11, L09-2-12, L09-2-13, L09-2-14, L09-2-15, L09-2-16, L09-2-17, L09-2-18, L09-2-19, L09-2-20), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L09-2-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo góp ý mạch 2: Chệch dương của phép cực đại và DQN kép

## Kể lại như sinh viên

*Mình đóng vai một sinh viên đã học mạch 1 và chỉ đọc 22 trang này.*

### 1. Ý đồ của phần này

Ở mạch 1, mục tiêu DQN lấy cực đại trên giá trị ước lượng. Trên CartPole, mạng báo giá trị 108,5, vượt cả cận 100. Phần này giải thích hiện tượng đó: khi ước lượng có nhiễu, cực đại thường rơi vào ô có nhiễu dương, nên trung bình của nó không nhỏ hơn cực đại đúng. Cách sửa là tách hai vai: một bản chọn hành động, một bản độc lập báo giá trị. Phần này đi từ độ chệch $\beta$ (định nghĩa, số ở Mát và Nóng, chứng minh $\beta\ge0$), qua ước lượng kép, tới DQN kép (mạng trực tuyến chọn, mạng mục tiêu đánh giá). Sau đó là Q-learning kép dạng bảng, và cuối cùng là phạm vi bảo đảm của hai thuật toán.

**Không rút ra được từ trang chiếu:**
- Vì sao mục tiêu nhỏ hơn lại tốt hơn trên ví dụ chung. Ở L09-2-07, mục tiêu đúng là $\tfrac{104}{32}$, DQN cho $\tfrac{79}{32}$, DQN kép cho $\tfrac{76}{32}$, tức DQN kép xa giá trị đúng hơn. L09-2-17 và L09-2-18 lặp lại tình huống này ("DQN kép xa hơn DQN"). Mặt trang không giải thích. Sinh viên chỉ thấy DQN kép tốt hơn trên mô hình nhiễu (L09-2-05) và trên Atari (L09-2-14).
- Vì sao cần Q-learning kép sau DQN kép (L09-2-15). Trang này mở đầu bằng "Q-learning cũng dùng một bảng cho hai vai", không nối với giới hạn "$\theta^-$ là bản chép trễ, không độc lập". Giới hạn đó chỉ xuất hiện ở L09-2-18, tức là sau Q-learning kép.

### 2. Các phương pháp

**Phép cực đại trên một bản (mục tiêu DQN cũ)**
- Ý tưởng: lấy giá trị lớn nhất trong các ước lượng làm giá trị của trạng thái kế.
- Vì sao hỏng: cùng một vector vừa chọn ô lớn nhất vừa báo giá trị của ô đó, nên nhiễu dương được chọn cũng chính là nhiễu được báo. Ở Mát, nhiễu ±1 cho độ chệch $\tfrac5{16}$. Ở Nóng, hai giá trị đúng cách nhau $\tfrac{25}2$, nhiễu không đổi được hành động thắng, nên độ chệch bằng 0. Kể được từ L09-2-02 và L09-2-04.
- **Không rút ra được từ trang chiếu (L09-2-01):** nhiễu $\xi_a$ của DQN đến từ đâu. Trang không nói nó do mẫu ngẫu nhiên, khởi tạo hay sai số xấp xỉ hàm.

**Ước lượng kép**
- Ý tưởng: bản A chọn hành động, bản B độc lập báo giá trị của hành động đó.
- Các bước: bản A nhìn các ước lượng của mình và chỉ ra hành động lớn nhất; bản B đọc ước lượng của chính nó tại hành động ấy.
- Vì sao được: nhiễu của B không liên quan đến việc A chọn gì, nên trung bình B báo đúng giá trị thật của hành động được chọn, mà giá trị này không vượt giá trị tốt nhất.
- Khác phép cực đại: có hai bản, và sự độc lập là điều kiện bắt buộc. Khi B trùng A thì quay lại $\tfrac{61}{16}$.
- **Không rút ra được từ trang chiếu (L09-2-05):** vì sao kết quả $-\tfrac3{16}$ lại âm. Số có trên hình, nhưng không có câu nào nói rằng ở hàng thứ ba bản A chọn nhầm hành động chậm.

**DQN kép**
- Ý tưởng: giao vai bản A cho mạng trực tuyến và vai bản B cho mạng mục tiêu có sẵn.
- Các bước:
  - chọn hành động ε-tham lam theo mạng trực tuyến, thực hiện, lưu mẫu, đặt lại quan sát khi hết lượt;
  - đủ mẫu và đến lượt tối ưu thì rút một lô;
  - với mỗi mẫu: nếu kết thúc, mục tiêu là phần thưởng; nếu chưa, mạng trực tuyến chọn hành động tốt nhất ở quan sát kế, mạng mục tiêu báo giá trị của hành động đó, rồi cộng phần thưởng với giá trị đã chiết khấu;
  - đi một bước gradient về các mục tiêu;
  - sau mỗi $C$ lần tối ưu thì chép mạng trực tuyến sang mạng mục tiêu.
- Vì sao giải được bài toán: mạng chọn không còn là mạng báo giá trị, nên mục tiêu không bao giờ vượt mục tiêu DQN.
- Khác DQN: chỉ đổi dòng 2.4.2, tốn thêm một lần tính xuôi.
- Phạm vi: không bảo đảm hết chệch lên, vì $\theta^-$ là bản chép trễ của $\theta$.
- **Không rút ra được từ trang chiếu (L09-2-13):** "ba lần tính xuôi" là ba lần nào, lần nào lấy gradient.
- **Không rút ra được từ trang chiếu (L09-2-11):** vì sao $\theta$ sau $t=4$ của DQN kép lại đúng bằng $\theta$ của DQN ở Bài 08.

**Q-learning kép**
- Ý tưởng: giữ hai bảng; mỗi bước tung đồng xu chọn bảng được cập nhật. Bảng đó chọn hành động ở trạng thái kế, bảng kia báo giá trị.
- Các bước: chọn hành động ε-tham lam theo tổng hai bảng; tung đồng xu; bảng được chọn tìm hành động tốt nhất ở trạng thái kế; bảng còn lại cho giá trị của hành động đó; cập nhật bảng được chọn; bảng kia giữ nguyên.
- Khác DQN kép: bản thứ hai là bảng học riêng, không phải bản chép trễ.
- **Không rút ra được từ trang chiếu (L09-2-15, L09-2-16):** vì sao đồng xu giúp hai bảng gần độc lập (mỗi bảng học từ khoảng một nửa số mẫu), và vì sao hành động được chọn theo $Q_1+Q_2$.

### 3. Các công thức chính

- **$\widehat Q_a=q_a+\xi_a$ (L09-2-01):** ước lượng bằng giá trị đúng cộng nhiễu trung bình 0.
- **$\beta$ (L09-2-01):** số hạng (1) là trung bình theo nhiễu của ước lượng lớn nhất, số hạng (2) là giá trị đúng lớn nhất. Hiệu của chúng là phần cực đại "cộng thêm". Có dòng thay số $\tfrac{61}{16}-\tfrac72=\tfrac5{16}$. Kể được.
- **Chứng minh $\beta\ge0$ (L09-2-04):** cực đại không nhỏ hơn ước lượng của một hành động tốt nhất $a^\circ$ cố định; lấy kỳ vọng thì được giá trị đúng. Kể được. Tuy vậy, lý do then chốt là $a^\circ$ không phụ thuộc nhiễu, và câu này không có trên trang.
- **$\mathbb E[\widehat Q^B_{a^*}]$ (L09-2-05, L09-2-06):** biết lựa chọn của A thì B trung bình bằng $q_{a^*}$, rồi $q_{a^*}\le\max q$. Có dòng $\tfrac34\cdot\tfrac72+\tfrac14\cdot\tfrac{11}4=\tfrac{53}{16}$. Kể được.
- **Mục tiêu DQN kép (L09-2-08):**
  - (1) phần thưởng của mẫu;
  - $\gamma$ là chiết khấu (đã biết, không được chú thích);
  - (2) $(1-Z_i)$ xóa phần tương lai khi lượt kết thúc. Ví dụ chỉ có giá trị 1, nên trên ví dụ không thấy số hạng này làm gì;
  - (3) giá trị mạng mục tiêu báo cho $a^*_i$; $a^*_i$ là hành động mạng trực tuyến chọn.
  - Thay số trên $\tau_0$ cho $\tfrac{19}8$. Kể được.
- **Bất đẳng thức DQN kép ≤ DQN (L09-2-09):** kể được phần chứng minh. Dòng kiểm số "trường hợp riêng $\theta^-=\theta$ ở $t=4$ cho $\tfrac{79}{32}$" thì không kể được: lấy $\theta=(\tfrac38;-\tfrac{129}{64})$ từ L09-2-07 rồi đặt $\theta^-\leftarrow\theta$ sẽ ra $2+\tfrac12\cdot\tfrac34=\tfrac{76}{32}$. Phải hiểu "ở $t=4$" là θ trước cập nhật của bước 4 (vừa chép sang $\theta^-$) thì mới ra $\tfrac{79}{32}$. **Không rút ra được từ trang chiếu (L09-2-09).**
- **Cập nhật $\theta_a\leftarrow\theta_a+\tfrac{\alpha}{|B|}\delta\,o$ (L09-2-12):** kể được. Có một chỗ dễ đọc sai: bộ $\delta=(\tfrac{281}{64};\tfrac{13}{16})$ xếp theo thứ tự mẫu ($\tau_2$, $\tau'_0$), tức là theo (nhanh; chậm). Bộ $\theta$ ngay dưới lại xếp theo (chậm; nhanh).
- **$Q_u\leftarrow Q_u+\alpha[y-Q_u]$, $y=r+\gamma Q_e(s',\arg\max Q_u)$ (L09-2-16):** kể được từ listing, có chạy tay ở L09-2-17.

---

## Kiểm trình tự NT-RL-14 cho Bài toán 1

| # | Bước | Trang | Đánh giá |
|---|---|---|---|
| 1 | Bài toán | L09-1-12 (mạch 1) | Có |
| 2 | Ví dụ | L09-1-05 (mạch 1) | Có |
| 3 | Ứng dụng thực tế có nguồn | L09-1-07, L09-2-14 | **Thiếu nguồn trên mặt L09-2-14** (van Hasselt, Guez, Silver 2016); "điểm chuẩn hóa theo người chơi" không được giải thích |
| 4 | Tính chất của bài toán | L09-2-01 … 06 | Tốt: định nghĩa, số, phi ví dụ, chứng minh, ước lượng kép |
| 5 | Ý tưởng kèm một cập nhật tính tay | L09-2-07, 08 | Có, nhưng hai trang tính **cùng một mục tiêu trên $\tau_0$**, một nơi ghi $\tfrac{76}{32}$, nơi kia ghi $\tfrac{19}8$. Chỉ tính mục tiêu, không tính bước cập nhật $\theta$ |
| 6 | Trang "Thuật toán." | L09-2-10, 10b | Có, hàm con có tên, dòng đổi được tô. **Lệch:** trang tính chất của thuật toán L09-2-09 chen giữa bước 5 và bước 6 |
| 7 | Chạy tay hiện dần | L09-2-11, 12 | Có, hiện dần đúng thứ tự dòng |
| 8 | Cài đặt | L09-2-13 | Có, không mã, nhưng mỏng (không nêu tên ba lần tính xuôi) |
| 9 | Đánh giá | L09-2-14 và L09-2-18 | **Lệch:** đánh giá bị tách đôi. Chi phí và Atari đứng trước cải tiến; phạm vi bảo đảm (không hết chệch lên, không bảo đảm hội tụ) chỉ đến **sau** Q-learning kép. Độ chệch–phương sai của DQN kép và điểm bất động không được nhắc |
| 10 | Cải tiến (vòng rút gọn) | L09-2-15 … 18 | Đủ ý tưởng, listing, chạy tay, đánh giá. **Lệch:** động cơ không xuất phát từ giới hạn của DQN kép |
| — | Câu hỏi và Bài tập | L09-2-19, 20 | Có |

**Khung khái niệm**
- *Độ chệch của phép cực đại:* đủ định nghĩa (01), ví dụ (02), phi ví dụ (03), tính chất (04). Phần liên hệ thực tế không có trong mạch, chỉ có ở CartPole của mạch 1. Phi ví dụ "tất định, chệch xuống 1" bỏ luôn cả nhiễu; dùng "cùng nhiễu ±1, chệch xuống 1" ($\beta=\tfrac5{16}-1=-\tfrac{11}{16}$) thì vi phạm đúng một thuộc tính và đối chiếu thẳng với hàng $-\tfrac18$.
- *Ước lượng kép:* đủ. Phi ví dụ "$\widehat Q^B=\widehat Q^A$" có mặt ở L09-2-06 nhưng ghi nhãn "Trường hợp riêng".
- *Mục tiêu DQN kép:* đủ định nghĩa, ví dụ, tính chất, liên hệ thực tế. Phi ví dụ ("đọc giá trị ở mạng trực tuyến") nằm lẫn trong một gạch đầu dòng cài đặt ở L09-2-13, không có nhãn.
- *Quan hệ "trường hợp riêng":* có ở L09-2-00 và L09-2-09, nhưng dòng kiểm số ở L09-2-09 bị nhập nhằng như đã nêu.

**Ranh giới và giả thiết**
- Đúng ghi chú: Bài 08 chỉ được nhắc lại; không có nội dung của Bài 10; L09-2-06 nêu đủ điều kiện độc lập; L09-2-18 nêu đúng rằng DQN kép không bảo đảm hội tụ và không bảo đảm hết chệch lên.

---

## Vấn đề và đề xuất

### Ưu tiên 1: những chỗ làm sinh viên không tự kể lại được

**1. Mâu thuẫn "nhỏ hơn mà xa giá trị đúng hơn" (L09-2-07, L09-2-17, L09-2-18; tiêu chí Ý đồ của mạch, Liên kết ví dụ–toán).**
Trên ví dụ, cái DQN kép sửa được là **lựa chọn hành động**, không phải độ lớn của mục tiêu. Nên nói đúng điều đó.
- **L09-2-07:** thêm hàng thứ ba "đúng $q_*(\mathrm N,\cdot)$: $\tfrac52$ | $-10$" vào hình (tô xám). Hình sẽ cho thấy DQN chọn ô nhanh, nơi giá trị đúng là $-10$ (sai số dương lớn nhất), còn DQN kép chọn chậm, đúng hành động tốt nhất. Để không vượt trần 40 âm tiết:
  - chuyển "bản A", "bản B" thành nhãn hình cạnh tên hai mạng và bỏ dòng chữ thứ hai;
  - thay bằng câu: "DQN kép chọn chậm, hành động tốt nhất thật; mục tiêu vẫn dưới $\tfrac{104}{32}$ vì cả hai mạng còn đánh giá thấp chậm ($\tfrac34$ so với $\tfrac52$)."
- **L09-2-18:** viết lại dòng cuối: "Ở $\tau'_0$, mạng trực tuyến chọn nhầm chậm ở Mát, như hàng ba của ước lượng kép: DQN kép ($\tfrac{76}{64}$) xa mục tiêu đúng $\tfrac{11}4$ hơn DQN ($\tfrac{79}{64}$)." Câu này nối ví dụ chung với hiện tượng chệch xuống.
- **L09-2-17:** thêm một dòng: "Mọi giá trị còn dưới $q_*$ vì bảng khởi tạo bằng 0; chênh lệch bắt đầu ở $\tau_1$, nơi một bảng lấy $\tfrac12$ vừa ghi từ $\tau_0$."

**2. Dòng kiểm số của trường hợp riêng (L09-2-09; Liên kết ví dụ–toán).**
Sửa thành: "Trường hợp riêng $\theta^-=\theta$: đầu bước $t=4$, θ vừa chép sang $\theta^-$, $\theta=\theta^-=(\tfrac38;\tfrac{15}{32})$, nên hai mục tiêu trên $\tau_0$ cùng bằng $\tfrac{79}{32}$." Câu này cũng trả lời câu hỏi ở L09-2-11. Trong "Nhắc lại" của L09-2-11 thêm: "Đến $t=4$, DQN kép trùng DQN: $\theta^-=\theta_0$ ở $t=2,3$ và $\theta^-=\theta$ ở $t=4$."

**3. Nguồn nhiễu và lý do then chốt của chứng minh (L09-2-01, L09-2-04; Cân bằng trực giác–chứng minh).**
- **L09-2-01:** đổi câu dẫn thành "Mục tiêu DQN lấy cực đại trên giá trị có sai số do mẫu ngẫu nhiên và do mạng."
- **L09-2-04:** thay câu dẫn (đang lặp Kết luận) bằng "Diễn giải: $a^\circ$ chọn theo giá trị đúng nên không phụ thuộc nhiễu; phép cực đại thì chọn theo chính nhiễu." Thêm "(như ở Nóng)" sau điều kiện dấu bằng. Số âm tiết vẫn dưới 50.

**4. Ước lượng kép chệch xuống (L09-2-05).**
- Thêm nhãn hình ở hàng ba: "chọn nhầm → chệch xuống".
- Thay câu dẫn "Trong chứng minh, cùng một vector…" (dễ hiểu nhầm là nói về chứng minh) bằng: "Phép cực đại dùng một vector vừa chọn vừa báo giá trị; ước lượng kép tách hai vai."

**5. Cài đặt (L09-2-13; Hiểu trực quan thuật toán, Trực quan hóa).**
Thay ba gạch đầu dòng bằng một sơ đồ dòng chảy:
- lô $(O,A,R,O',Z)$ đi vào ba khối;
- khối 1: "mạng trực tuyến trên $O$ → $Q_\theta(O,A)$", viền đậm, ghi "lấy gradient";
- khối 2: "mạng trực tuyến trên $O'$ → argmax → $a^*$", nét đứt, ghi "không gradient";
- khối 3: "mạng mục tiêu trên $O'$ → giá trị tại $a^*$", nét đứt, ghi "không gradient";
- khối 2 và 3 gặp nhau ở $y$, rồi tới mất mát $(y-Q)^2$;
- nhãn đỏ: "**Phi ví dụ:** đọc giá trị ở khối 2 thay khối 3 thì lại thành phép cực đại."

**6. Động cơ của Q-learning kép (L09-2-15; Mạch dẫn dắt).**
Câu dẫn mới: "$\theta^-$ là bản chép trễ của $\theta$, nên hai bản không độc lập; Q-learning kép học hai bảng riêng, mỗi bảng từ khoảng một nửa số mẫu." Câu này cũng giải thích vai trò của đồng xu. Ở L09-2-16 thêm chú thích cho dòng 2.2: "▷ dùng thông tin của cả hai bảng".

### Ưu tiên 2: trình tự

**7. Sắp lại phần đánh giá, giữ nguyên 22 trang (deck đang ở trần 72 trang).**
Thứ tự đề xuất: 01–06 → 07, 08 → 10, 10b → 11, 12 → 13 → 14 → trang mới thay cho L09-2-09 → 15, 16, 17 → 18 → 19, 20.
- Trang thay cho L09-2-09 có tên "Tính đúng: phạm vi bảo đảm của DQN kép". Nó gộp:
  - kết quả "mục tiêu DQN kép ≤ mục tiêu DQN" kèm chứng minh và trường hợp riêng đã sửa;
  - hàng DQN kép của L09-2-18: "có thể còn chệch lên vì $\theta^-$ là bản chép trễ; không bảo đảm hội tụ khi có xấp xỉ hàm, bootstrap và học khác chính sách".
- Khi đó giới hạn của DQN kép đứng ngay trước cải tiến và dẫn thẳng vào nó.
- L09-2-18 chỉ còn phần đánh giá một dòng của Q-learning kép, đối chiếu với DQN kép.

**8. Hai trang ý tưởng trùng số (L09-2-07, L09-2-08).**
Ở L09-2-08, viết mục tiêu trên $\tau_0$ cùng dạng với trang trước ($\tfrac{76}{32}$), và dùng nhãn số hạng (2) để thay số trường hợp kết thúc: "(2) mặt nạ kết thúc: $\tau_3$ có $Z=1$, $y=-10$". Như vậy số hạng $(1-Z)$ có nghĩa trên ví dụ.

**9. Ứng dụng có nguồn (L09-2-14).**
- Thêm dòng nguồn "van Hasselt, Guez và Silver (2016)".
- Thêm câu "100 %: mức người chơi; 0 %: chơi ngẫu nhiên" để con số đọc được.
- Nếu còn chỗ, thay bảng bằng hình đường giá trị ước lượng theo thời gian huấn luyện của DQN và DQN kép, có vạch giá trị đúng, trên vài trò như Asterix và Wizard of Wor (hình 3 của bài báo; tác giả cần kiểm số hiệu hình). Hình này là bằng chứng trực tiếp cho Bài toán 1, rõ hơn điểm số.

### Ưu tiên 3: trực quan hóa và tinh chỉnh

**10. Một mã màu cho hai vai (L09-2-05, 07, 11, 15, 17).**
Dùng xanh lục cho "chọn" (bản A, mạng trực tuyến, $Q_u$) và tím cho "đánh giá" (bản B, mạng mục tiêu, $Q_e$). L09-2-05, 07 và 15 đã gần như vậy. Áp màu này cho cột $a^*$ và cho giá trị đánh giá trong hai bảng chạy tay L09-2-11 và L09-2-17, để sinh viên thấy cùng một khung ở cả bốn nơi.

**11. Trực quan cho $\beta$ (L09-2-01).**
Thay dòng "Trực quan. Cực đại ưu tiên nhiễu dương." bằng một sơ đồ không số: hai phân bố ước lượng quanh hai giá trị đúng, và phân bố của cực đại lệch sang phải so với giá trị đúng lớn nhất. Đây chỉ là hình minh họa, không phải ví dụ thứ hai.

**12. Phi ví dụ (L09-2-03).**
- Đổi hàng ba thành "chệch xuống 1, cùng nhiễu | $q_a+\xi_a-1$ | $\tfrac5{16}-1=-\tfrac{11}{16}$" và sửa câu phi ví dụ theo.
- Thêm liên hệ thực tế một dòng ở L09-2-02 hoặc L09-2-04: "Như CartPole: 108,5 vượt cận 100."

**13. Chạy tay cập nhật (L09-2-12).**
- Ghi rõ thứ tự bộ: "$\delta$ theo ($\tau_2$; $\tau'_0$)".
- Viết $\tfrac{61}{128}$ thành $\tfrac{244}{512}$ để so được với DQN.
- Thêm dòng "Kết luận: DQN kép cho cả hai tọa độ nhỏ hơn DQN, $\tfrac{244}{512}<\tfrac{247}{512}$ và $-\tfrac{751}{512}<-\tfrac{745}{512}$."
- Có thể vẽ hai cột $\theta_{\mathrm{ch}}$, $\theta_{\mathrm{nh}}$ trước và sau bước, với mũi tên $+\tfrac18\delta$ tô theo mẫu.

**14. Những chỗ nhỏ khác.**
- **L09-2-02:** "Mục tiêu của $\tau_1$ chệch $\gamma\beta$" cần thêm "vì trạng thái kế là Mát".
- **L09-2-18:**
  - câu dẫn "Hai bản không độc lập." thiếu bối cảnh; sửa thành "Cả hai chỉ xấp xỉ giả thiết hai bản độc lập";
  - hai ô "Không bảo đảm" đang phủ định kép; viết lại thành "có thể còn chệch lên" và "có thể chệch xuống (như $-\tfrac3{16}$ ở Mát)";
  - bỏ "ergodic": chưa giải thích, và "mọi cặp cập nhật vô hạn lần" đã đủ. Việc bỏ cũng bù số âm tiết, vì trang đang sát trần 80.
- **L09-2-17:** thêm cột "Dòng" (2.3; CẬP-NHẬT-KÉP 1, 2) và ghi "lượt 1 cho sẵn" như L09-2-11 đã ghi "lô cho sẵn".
- **L09-2-07:** mục tiêu được minh họa trên $\tau_0$ với hai mạng sau $t=4$, trong khi L09-2-11 nói $\tau_0$ đã bị $\tau'_0$ ghi đè ở bước 5. Nên ghi "mục tiêu minh họa với hai mạng sau $t=4$".
- **L09-2-19:** lời giải mới giải thích vì sao B sai; thêm lý do C sai ("khi $Z=1$ hai mục tiêu cùng bằng $R$, nhưng không cần điều đó để chúng bằng nhau").
- **L09-2-08:** câu dẫn "Chỉ số hạng bootstrap đổi." nên thêm bối cảnh: "So với mục tiêu DQN, chỉ số hạng bootstrap đổi."

---

## Câu hỏi cho tác giả

1. Nhãn "**Phi ví dụ:**" (L09-2-03, và nhãn đề xuất ở L09-2-06, L09-2-13) không có trong danh sách nhãn được phép, nhưng khung khái niệm của tác giả yêu cầu phi ví dụ. Có chính thức thêm "Phi ví dụ:" vào danh sách nhãn không? Nếu không thì nên viết thành câu thường, ví dụ "Ước lượng tất định … vi phạm …". Báo cáo không trừ điểm cho chỗ này.
2. Các chú thích "(Mệnh đề 09.2)" và "(Mệnh đề 09.4)" trỏ tới số mệnh đề trong ghi chú. Tác giả có coi đây là "huy hiệu số" cần bỏ khỏi mặt trang không? Báo cáo không trừ điểm.

Không có điểm trừ nào chỉ sửa được bằng cách trái luật. Mọi đề xuất trên giữ nguyên 22 trang và nằm trong trần âm tiết sau khi thay chữ như đã nêu.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: kể được mục đích và lý do từ L09-2-00 và L09-2-01, nhưng trên ví dụ chung không thấy vì sao mục tiêu thấp hơn là tốt hơn (L09-2-07, L09-2-18), và động cơ của Q-learning kép (L09-2-15) không nối với giới hạn của DQN kép. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: DQN kép kể được bằng lời và khớp listing với chạy tay; còn phải đoán ba lần tính xuôi (L09-2-13), vai trò của đồng xu và của $Q_1+Q_2$ (L09-2-15, L09-2-16). |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: trang tính chất L09-2-09 chen giữa ý tưởng và listing, đánh giá DQN kép bị tách đôi quanh phần cải tiến (L09-2-14 và L09-2-18), L09-2-07 và 08 trùng nhau, chuyển từ L09-2-14 sang L09-2-15 thiếu lý do. |
| Trực quan hóa | 8 | Mốc 8: hình ở L09-2-02, 05, 07, 15 mang ý chính; cấu trúc cài đặt (L09-2-13) và trực quan của $\beta$ (L09-2-01) vẫn chỉ có chữ. |
| Liên kết ví dụ–toán | 7,5 | Giữa mốc 7 và 8: hầu hết công thức có dòng thay số, nhưng dòng kiểm trường hợp riêng ở L09-2-09 dễ tính ra $\tfrac{76}{32}$ thay vì $\tfrac{79}{32}$, số hạng $(1-Z)$ chưa có nghĩa trên ví dụ, và thứ tự bộ $\delta$ ở L09-2-12 dễ đọc nhầm. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: cả ba kết quả có số trên ví dụ và dòng chứng minh; còn thiếu câu "$a^\circ$ không phụ thuộc nhiễu" (L09-2-04) và lời giải thích vì sao ước lượng kép chệch xuống (L09-2-05). |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: dòng 2.4.2 và hàm con được gắn rõ với bản A, bản B; các dòng đồng xu và $Q_1+Q_2$ của Q-learning kép chưa gắn với tính chất nào. |
