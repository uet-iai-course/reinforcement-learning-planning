# Nhận xét của Claude CLI (thay Codex): mạch 5 "Tổng kết", Bài 09 (2027-01-01)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-09-double-dqn-va-gradient-chinh-sach.html` tại `ea96c3e` cộng thay đổi chưa commit; 7 trang (L09-5-00, L09-5-01, L09-5-02, L09-5-03, L09-5-04, L09-5-05, L09-5-06).
- Điểm: Ý đồ của mạch 8,0; Trả lời câu hỏi trung tâm 7,5; Mạch dẫn dắt 7,0; Bảng phương pháp và giới hạn 7,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 7,5; Câu hỏi tự kiểm tra 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem phần "Tổng kết" (mạch 5) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-09-double-dqn-va-gradient-chinh-sach.html#/5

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
Ảnh đính kèm là 7 trang của phần này, đúng thứ tự trình chiếu (L09-5-00, L09-5-01, L09-5-02, L09-5-03, L09-5-04, L09-5-05, L09-5-06), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L09-5-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Trả lời câu hỏi trung tâm; Mạch dẫn dắt; Bảng phương pháp và giới hạn; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Câu hỏi tự kiểm tra. "Ý đồ của mạch" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mặt trang (ảnh và chữ trên trang). "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.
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
# Báo cáo góp ý: Mạch 5 "Tổng kết" (Bài 09: DQN kép và gradient chính sách)

## Kể lại như sinh viên

*Tôi đóng vai sinh viên, đã học Mạch 1–4 và chỉ đọc mặt trang của L09-5-00 đến L09-5-06.*

### 1. Ý đồ của phần này

Bài có một câu hỏi chung (L09-5-03): học thế nào khi phép cực đại trên giá trị ước lượng gây hai hỏng hóc. Hỏng hóc thứ nhất là mục tiêu bootstrap bị chệch lên. Hỏng hóc thứ hai là chính sách đổi hành động đột ngột. Phần Tổng kết gom lại bốn thứ: mỗi kết quả cần giả thiết nào (L09-5-01), ba thuật toán khác nhau ở quy tắc cập nhật, dữ liệu và giới hạn (L09-5-02), câu trả lời cho câu hỏi chung (L09-5-03), rồi câu hỏi tự kiểm tra, bài tập và tài liệu.

Tôi thấy được mạch đi từ câu hỏi chung tới hai nhánh trả lời. Có một chỗ tôi không rút ra được từ trang chiếu (L09-5-03): bài DQN kép chỉ sửa chỗ cực đại trong mục tiêu, còn chỗ cực đại khi chọn hành động phải nhờ chính sách tham số hóa. Mạch 1 (L09-1-12) có nói ý này, nhưng trang Tổng kết không nói lại.

### 2. Các phương pháp

**Ước lượng kép (khái niệm nền)**
- **Ý tưởng:** một bản ước lượng chọn hành động, một bản khác báo giá trị của hành động đó.
- **Vì sao giải được vấn đề:** trên L09-5-01 tôi đọc được rằng cách này không chệch lên khi hai bản độc lập và bản đánh giá không chệch.

**DQN kép**
- **Ý tưởng:** trong mục tiêu, mạng trực tuyến chọn hành động, mạng mục tiêu đánh giá hành động đó (dòng khóa ở L09-5-00).
- **Các bước:** rút một lô từ bộ nhớ phát lại. Với mỗi mẫu, lấy phần thưởng, cộng giá trị mà mạng mục tiêu báo cho hành động $a^*$ ở quan sát kế (nhân chiết khấu, bỏ hạng này nếu lượt đã kết thúc). Sau đó đi một bước gradient về mục tiêu đó.
- **Không rút ra được từ trang chiếu (L09-5-02):** $a^*$ do mạng nào chọn và chọn bằng phép gì. Công thức trong bảng không ghi $a^*=\arg\max_{a'}Q_\theta(O',a')$. Tôi phải ghép dòng khóa ở L09-5-00 với câu "một bản chọn, bản khác đánh giá" ở L09-5-03 mới đoán được. Mà việc "tách chọn khỏi đánh giá" chính là cốt lõi của thuật toán.
- **Vì sao giải được:** mục tiêu DQN kép không vượt mục tiêu DQN (L09-5-01, hàng 3). Nó chỉ giảm chệch lên vì mạng mục tiêu là bản sao trễ (L09-5-00).
- **Không rút ra được từ trang chiếu (L09-5-03):** câu "DQN kép chỉ giảm có hướng" nghĩa là gì: giảm cái gì, có hướng là sao.
- **Khác DQN:** chỉ đổi chỗ cực đại trong mục tiêu.
- **Không rút ra được từ trang chiếu (L09-5-02):** "vẫn chọn bằng phép cực đại" ở cột Giới hạn nói về hành động $a^*$ trong mục tiêu, hay về hành động tác tử thực hiện. Đọc trang này tôi không phân biệt được.

**Q-learning kép**
- **Ý tưởng:** tung đồng xu chọn bảng được cập nhật. Bảng đó chọn hành động, bảng kia đánh giá (L09-5-02).
- **Các bước:** với mỗi chuyển, tung đồng xu. Bảng trúng chọn hành động tốt nhất ở trạng thái kế, bảng còn lại báo giá trị, rồi chỉ cập nhật bảng trúng.
- **Không rút ra được từ trang chiếu (L09-5-02):** vì sao nó gần với giả thiết "hai bản độc lập" hơn DQN kép, tức là bản thứ hai là một bảng học riêng chứ không phải bản sao trễ. Tôi cũng không biết vì sao nó "có thể chệch xuống".

**REINFORCE**
- **Ý tưởng:** chạy một lượt bằng chính sách hiện tại, rồi đẩy tham số theo hướng hàm điểm, nhân với lợi tức sau mỗi bước.
- **Các bước:** sinh một lượt; tính lợi tức từ mỗi bước; cộng hàm điểm nhân lợi tức chiết khấu qua các bước; đi một bước với bước học $\alpha$.
- **Ký hiệu $\psi_t$:** tôi chỉ biết $\psi_t$ là hàm điểm nhờ câu hỏi 2 ở L09-5-04.
- **Vì sao giải được:** không có phép cực đại, lượt đúng của chính sách hiện tại thì ước lượng không chệch (L09-5-01).
- **Không rút ra được từ trang chiếu (L09-5-03):** vì sao "học trực tiếp $\pi_\theta$ khả vi" chữa được việc chính sách đổi đột ngột, tức là xác suất đổi mượt theo $\theta$. Tôi cũng không thấy REINFORCE hội tụ tới đâu và dưới điều kiện gì.
- **Khác DQN kép:** dùng lợi tức thực của cả lượt và một lượt của chính sách hiện tại, không dùng lô từ bộ nhớ phát lại (đọc được từ cột Dữ liệu dùng ở L09-5-02).

**Giới hạn mở**
- "Phương sai lớn" đọc được ở L09-5-02.
- **Không rút ra được từ trang chiếu (L09-5-06):** "đường cơ sở" là gì, vì sao nó giữ được tính không chệch. Câu này lại nằm ở trang Tài liệu tham khảo.

### 3. Các công thức chính

| Công thức (trang) | Kể lại bằng lời | Chỗ không rút ra được |
|---|---|---|
| $\mathbb E[\max_a\widehat Q_a]\ge\max_a q_a$ (L09-5-01) | Trung bình của cực đại các ước lượng không nhỏ hơn cực đại các giá trị đúng, nên mục tiêu có cực đại bị nâng lên. | Trên trang không nói $\widehat Q_a$ là ước lượng, $q_a$ là giá trị đúng; tôi phải nhớ từ L09-2-01. |
| $\mathbb E[\widehat Q^B_{a^*}]\le\max_a q_a$ (L09-5-01) | Giá trị bản B báo cho hành động được chọn, tính trung bình, không vượt cực đại đúng. | Không rút ra được từ trang chiếu (L09-5-01): $a^*$ do bản A chọn, còn chữ $B$ chỉ đoán được là "bản đánh giá". |
| $Q_{\theta^-}(O',a^*)\le\max_{a'}Q_{\theta^-}(O',a')$ (L09-5-01) | Giá trị mạng mục tiêu tại hành động được chọn không vượt cực đại của chính mạng đó, nên DQN kép không nâng mục tiêu. | Không rút ra được từ trang chiếu (L09-5-01): "cùng $\theta^-$" là cụm cụt. Ý nghĩa của $Z=0$ và $O'$ không được nhắc. |
| $\nabla J=\mathbb E[\sum_t\gamma^tG_t\psi_t]$ (L09-5-01) | Gradient của lợi tức kỳ vọng bằng kỳ vọng trên một lượt: chiết khấu, nhân lợi tức sau bước $t$, nhân hàm điểm. | $J$ không được nhắc là lợi tức kỳ vọng từ trạng thái đầu. |
| $\mathbb E[\widehat g]=\nabla J$ (L09-5-01) | Ước lượng tính từ một lượt đúng bằng gradient khi lấy trung bình. | Không rút ra được từ trang chiếu (L09-5-01, L09-5-02): $\widehat g$ là tổng nào, vì L09-5-02 viết quy tắc cập nhật mà không đặt tên $\widehat g$. |
| $y=R+\gamma(1-Z)Q_{\theta^-}(O',a^*)$ (L09-5-02) | Phần thưởng cộng giá trị chiết khấu mà mạng mục tiêu báo; $(1-Z)$ tắt hạng này khi lượt kết thúc. | Không rút ra được từ trang chiếu (L09-5-02): $a^*$, như đã nêu ở trên. |
| $\theta\leftarrow\theta+\alpha\sum_t\gamma^tG_t\psi_t$ (L09-5-02) | Đi một bước theo tổng các hàm điểm, mỗi hàm điểm nhân lợi tức chiết khấu. | Không thiếu gì. |

Những chỗ cần sửa trước hết:
- $a^*$ chưa có nghĩa trên L09-5-01 và L09-5-02;
- câu "chỉ giảm có hướng" và cơ chế "đổi mượt" trên L09-5-03;
- "đường cơ sở" chưa được giải thích và đang nằm sai chỗ (L09-5-06).

---

## Kiểm trình tự mười bước (NT-RL-14) cho cả bài

| Bước | Bài toán 1 (mục tiêu chệch lên) | Bài toán 2 (học trực tiếp chính sách) |
|---|---|---|
| 1. Bài toán | L09-1-04 chỉ gọi tên; phát biểu đầu vào–đầu ra ở L09-1-12, **sau** ví dụ và ứng dụng. **Lệch.** | Như bài toán 1. **Lệch.** |
| 2. Ví dụ | L09-1-05, L09-1-06 ✓ | L09-1-08, L09-1-09, L09-1-11 ✓ |
| 3. Ứng dụng có nguồn | L09-1-07 ✓; L09-5-06 có van Hasselt và cộng sự 2016 | L09-1-10 ✓, nhưng **L09-5-06 thiếu Silver và cộng sự 2016** |
| 4. Tính chất | L09-2-01 → L09-2-06 ✓ | L09-3-01 → L09-3-13 ✓ |
| 5. Ý tưởng kèm một cập nhật tính tay | L09-2-07, L09-2-08 ✓; sau đó **L09-2-09 "Tính đúng: mục tiêu DQN kép không vượt mục tiêu DQN" chen giữa ý tưởng và listing** | L09-4-01, L09-4-02 ✓ |
| 6. Listing | L09-2-10, L09-2-10b ✓ | L09-4-03 ✓ |
| 7. Chạy tay hiện dần | L09-2-11, L09-2-12 ✓ | L09-4-04 ✓ |
| 8. Cài đặt | L09-2-13 ✓ | L09-4-05 ✓ |
| 9. Đánh giá | L09-2-14 (chi phí, kết quả Atari) ✓; **phạm vi bảo đảm (không hết chệch lên, không bảo đảm hội tụ) ở L09-2-18, sau cải tiến**. **Lệch.** | L09-4-06 → L09-4-09 ✓ |
| 10. Cải tiến | Q-learning kép, L09-2-15 → L09-2-18 ✓ (vòng rút gọn) | Không có, vì thuộc Bài 10 (đúng ranh giới). Giới hạn mở chỉ nêu ở **L09-5-06**. |
| Câu hỏi, bài tập | L09-2-19, L09-2-20 ✓ | L09-3-14, L09-3-15, L09-4-10, L09-4-11; bài tập tổng hợp có lời giải L09-4-12, L09-4-13 ✓ |

Bố cục mạch cũng lệch mẫu NT-RL-14 ("mỗi bài toán một mạch tính chất + thuật toán chính, tiếp theo một mạch cải tiến"). Bài toán 1 dồn cả cải tiến vào Mạch 2, dài 21 trang. Bài toán 2 tách tính chất (Mạch 3) khỏi thuật toán chính (Mạch 4).

Các lệch ở mạch khác chỉ ghi để tác giả biết. Lệch trình tự **lộ ra ngay trong Mạch 5** thì tôi tính vào "Mạch dẫn dắt" của mạch này:
- sơ đồ neo ở L09-5-03 thiếu khâu cải tiến (Q-learning kép);
- giới hạn mở "đường cơ sở" bị đẩy xuống trang Tài liệu tham khảo (L09-5-06), thay vì khép bảng phương pháp hay trang kết luận.

---

## Nhận xét và đề xuất theo trang

### L09-5-00: trang tiêu đề mạch
- Dòng khóa có 5 cụm, nêu kiến thức nắm được ✓. Không có câu luận điểm ✓.
- Góp ý nhỏ: cả 5 cụm đều lặp kiến thức của từng mạch nội dung. Có thể thay một cụm bằng kiến thức riêng của Tổng kết, ví dụ "chọn phương pháp theo dữ liệu dùng và giả thiết", và gộp hai cụm về DQN kép làm một.

### L09-5-01: "Tổng kết các kết quả"

Các vấn đề:
1. **Giả thiết lệch với trang gốc.** Hàng "định lý gradient chính sách" ghi "softmax tuyến tính **hay Gaussian $\sigma$ cố định**". Định lý ở L09-3-10 chỉ ghi "$\pi_\theta$ softmax tuyến tính, đặc trưng bị chặn". Sinh viên gặp một giả thiết mới ngay ở trang tổng kết. Cần sửa cho khớp ghi chú (xem Câu hỏi cho tác giả).
2. **Hàng REINFORCE thiếu giả thiết đã dạy.** L09-4-06 cần "$\theta$ cố định trong cả lượt". L09-4-08 cho thấy bỏ $\gamma^t$ cũng làm ước lượng chệch. Đề xuất ghi: "lượt do $\pi_\theta$ hiện tại sinh, $\theta$ cố định trong lượt; giữ $\gamma^t$; giả thiết của định lý".
3. **Hàng DQN kép.** "cùng $\theta^-$, $Z=0$" là cụm cụt. "bằng nhau khi $\theta^-=\theta$" là điều kiện dấu bằng, không phải giả thiết, và chưa dùng chữ "trường hợp riêng" mà tác giả yêu cầu. Đề xuất:
   - cột Giả thiết: "hai mục tiêu dùng cùng mạng mục tiêu; lượt chưa kết thúc";
   - thêm một câu dưới bảng: "Mục tiêu DQN là trường hợp riêng của mục tiêu DQN kép khi $\theta^-=\theta$."
4. **Thiếu kết quả "kỳ vọng của hàm điểm bằng không"** (L09-3-08). Đây là bổ đề mà câu hỏi 2 ở L09-5-04 cần, và cũng là lý do đường cơ sở giữ được tính không chệch. Kết quả hội tụ (REINFORCE tới điểm dừng; Q-learning kép tới $q_*$) cũng vắng; nên chuyển chúng sang cột "Bảo đảm" của L09-5-02 (xem dưới) để trang này khỏi dài thêm.
5. **Mật độ và bố cục.** Đếm tay được khoảng 85–90 âm tiết, có thể vượt trần 80 (cần kiểm bằng `deck_lint.py`).
   - Cột Công thức hẹp, làm mỗi bất đẳng thức gãy thành hai dòng. Hàng cuối chạm chân trang.
   - Cách sửa: mở rộng cột Công thức, rút cột Giả thiết của hàng định lý xuống còn khoảng "động lực không chứa $\theta$; $\pi_\theta$ softmax tuyến tính; phần thưởng, đặc trưng bị chặn; lượt bị chặn hoặc MDP hữu hạn, $\gamma<1$".
6. **Ký hiệu chưa nhắc.** Thêm một dòng "Ký hiệu: $\widehat Q$: ước lượng, $q$: giá trị đúng; $a^*$: hành động do bản kia chọn; $\widehat g$: tổng $\sum_t\gamma^tG_t\psi_t$ trên một lượt." Phần chữ có thể bù bằng cách rút cột Kết quả xuống 3–4 âm tiết mỗi ô.

### L09-5-02: "So sánh ba thuật toán của bài" (bảng phương pháp)

Đây là lỗi nặng nhất của mạch, xét theo tiêu chí "Bảng phương pháp và giới hạn".
1. **Thiếu cột "Bảo đảm" (TB32).** Cột "Điều kiện dừng" chỉ chép bộ đếm vòng lặp ($T_{\mathrm{env}}$, $K$, $M$), không mang thông tin so sánh. Thay bằng cột "Bảo đảm":
   - DQN kép: "mục tiêu không vượt mục tiêu DQN; không bảo đảm hội tụ";
   - Q-learning kép: "hội tụ tới $q_*$ (dạng bảng, bước học Robbins–Monro)";
   - REINFORCE: "$\widehat g$ không chệch; bước học Robbins–Monro: tới một điểm dừng của $J$".
2. **$a^*$ chưa định nghĩa.** Ô quy tắc của DQN kép cần thêm $a^*=\arg\max_{a'}Q_\theta(O',a')$. Chỉ thêm 1 công thức nội dòng, mà làm hiện ra đúng ý "mạng trực tuyến chọn". Có thể tô màu $\theta$ (chọn) khác $\theta^-$ (đánh giá).
3. **Cột Giới hạn chưa nói giới hạn mở ra gì.** Đề xuất thêm mũi tên "→" trong ô:
   - DQN kép: "bản sao trễ không độc lập → bảng học riêng; hành động thực hiện vẫn chọn bằng cực đại → chính sách tham số hóa";
   - Q-learning kép: "chỉ dạng bảng; có thể chệch xuống";
   - REINFORCE: "phương sai lớn → đường cơ sở" (chuyển từ L09-5-06 về đây; chỉ gọi tên, đúng ranh giới Bài 10).

   Viết "hành động thực hiện" cũng gỡ được chỗ mơ hồ "vẫn chọn bằng phép cực đại".
4. Ô "Dữ liệu dùng" của REINFORCE nên thêm "dùng một lần" để đối lập với bộ nhớ phát lại của DQN kép. Đây là phân biệt cùng chính sách / khác chính sách mà câu hỏi tự kiểm tra có thể khai thác.
5. Thay ký hiệu $\psi_t$ trong ô quy tắc bằng chữ "hàm điểm $\psi_t$". Bỏ cột Điều kiện dừng sẽ dư khoảng 10 âm tiết để bù.

### L09-5-03: "Tổng kết: vấn đề trung tâm"

1. **Câu cụt và nhãn ngoài danh sách.**
   - "DQN kép chỉ giảm có hướng." không đọc được.
   - "Mục tiêu:" và "Chính sách:" dùng như nhãn nhưng không nằm trong danh sách nhãn được phép. "Mục tiêu" còn dễ lẫn với "mục tiêu học tập".

   Đề xuất ba câu, khoảng 54 âm tiết, cộng câu hỏi khoảng 26 âm tiết là vừa trần 80:
   - "Tách chọn khỏi đánh giá thì mục tiêu không chệch lên, nếu hai bản độc lập và bản đánh giá không chệch."
   - "Ở DQN kép, mạng mục tiêu là bản sao trễ, nên mục tiêu chỉ không vượt mục tiêu DQN."
   - "Chính sách khả vi đổi xác suất mượt theo $\theta$; REINFORCE trên lượt của $\pi_\theta$ hiện tại không chệch nhưng phương sai lớn."
2. **Sơ đồ neo chép nguyên L09-1-04 và chưa đúng chuỗi bài toán → thuật toán chính → cải tiến.** Đề xuất vẽ lại, nhãn ô ≤ 5 âm tiết:
   - **Ô gốc** "cực đại trên ước lượng" tách hai nhánh, nhãn cạnh: "chỗ 1: trong mục tiêu" và "chỗ 2: khi chọn hành động". Cách này gắn thẳng với câu hỏi 3 ở L09-5-04.
   - **Nhánh trái:**
     - "bài toán 1: mục tiêu chệch lên"
     - → "tính chất: ước lượng kép", dòng phụ "nếu hai bản độc lập"
     - → "thuật toán chính: DQN kép", dòng phụ "bản sao trễ: chỉ giảm"
     - → "cải tiến: Q-learning kép", dòng phụ "bảng học riêng"
   - **Nhánh phải:**
     - "bài toán 2: chính sách đổi đột ngột"
     - → "khái niệm: chính sách tham số hóa", dòng phụ "softmax: trường hợp riêng"
     - → "tính chất: định lý gradient chính sách"
     - → "thuật toán chính: REINFORCE", dòng phụ "lượt của $\pi_\theta$ hiện tại"
   - **Thay ô "Tổng kết"** (không mang thông tin) bằng hai ô "giới hạn mở", nét đứt:
     - dưới nhánh trái: "vẫn chọn bằng cực đại", có mũi tên chéo sang ô bài toán 2;
     - dưới nhánh phải: "phương sai lớn → đường cơ sở".

   Khi đó hình tự nói lên điều kiện của từng câu trả lời, phần chữ bên cạnh chỉ còn ba câu ở trên.
3. **Thứ tự trong mạch** (góp ý nhỏ): nên đưa trang này lên ngay sau L09-5-00. Sinh viên thấy bức tranh và câu trả lời trước, rồi mới xem chi tiết giả thiết (L09-5-01) và bảng phương pháp (L09-5-02). TB32 cũng liệt kê sơ đồ neo trước bảng.

### L09-5-04: "Tổng kết: câu hỏi tự kiểm tra"
- **Điểm tốt:** câu 1, 2, 3 kiểm đúng một giả thiết hay một phân biệt (độc lập; bỏ lợi tức quá khứ; hai chỗ cực đại). Câu 3 rất tốt cho việc nối hai bài toán.
- **Câu 4** gần như nhắc lại phi ví dụ ở L09-3-03, nên thiếu câu **vận dụng sang tình huống mới**. Đề xuất thay câu 4, hoặc thêm câu 5 vẫn trong trần 4 mục nếu gộp câu 1 vào câu 3, bằng một trong hai câu sau:
  - "Lấy các lượt cũ trong bộ nhớ phát lại để chạy REINFORCE thì ước lượng còn không chệch không? Giả thiết nào bị vi phạm?" (kiểm giả thiết cùng chính sách, nối với L09-4-08);
  - "Hành động là góc lái liên tục: phương pháp nào trong bài dùng được, vì sao?" (DQN kép cần $\arg\max$ trên tập hữu hạn; chính sách Gaussian thuộc lớp chính sách tham số hóa).
- Ghi "(khái niệm)" hoặc "(vận dụng)" ở cuối mỗi câu để sinh viên biết loại câu.

### L09-5-05: "Bài tập về nhà"
- "bài củng cố của ghi chú 09.1–09.4" khó hiểu: 09.1–09.4 là số mục của ghi chú hay số bài tập? Viết rõ: "bài 09.1–09.4 (bài củng cố trong ghi chú bài giảng)".

### L09-5-06: "Tài liệu tham khảo"
1. **Thiếu nguồn ứng dụng AlphaGo:** Silver và cộng sự (2016), *Mastering the game of Go with deep neural networks and tree search*, *Nature*. Ứng dụng này được dùng ở L09-1-10, và tác giả yêu cầu ứng dụng có nguồn.
2. Hessel và cộng sự (2018), *Rainbow*, không được dùng ở trang nào. Bỏ đi, hoặc thêm một cụm giải thích như "(DQN kép là một thành phần)", vì mọi tên phải được giải thích ở lần dùng đầu.
3. Williams (1992) thiếu tên bài, không đồng dạng với các mục khác.
4. **Câu "REINFORCE còn phương sai lớn; đường cơ sở giảm nó mà giữ tính không chệch."** nên chuyển về L09-5-02 hoặc L09-5-03 như đã nêu. "Đường cơ sở" xuất hiện mà không được giải thích (xem Câu hỏi cho tác giả).

---

## Câu hỏi cho tác giả

1. **Giải thích "đường cơ sở" ở lần dùng đầu.** Yêu cầu chung đòi mọi tên được giải thích ở lần dùng đầu, còn ranh giới với Bài 10 chỉ cho "gọi tên". Tôi đề xuất một cụm, không định nghĩa: "(trừ khỏi $G_t$ một số không phụ thuộc hành động; kỳ vọng hàm điểm bằng không nên vẫn không chệch)". Cụm này dựa hoàn toàn vào kết quả đã chứng minh ở L09-3-08. Cụm này có được xem là "định nghĩa lại" thuộc Bài 10 không? Nếu có, điểm trừ về tên chưa giải thích ở L09-5-06 không tính.
2. **Giả thiết của định lý gradient chính sách theo ghi chú** có gồm "chính sách Gaussian, $\sigma$ cố định" không? L09-3-10 và L09-5-01 đang ghi khác nhau; một trong hai trang cần sửa cho khớp ghi chú.
3. **Bố cục mạch của Bài 09** (bài toán 1 dồn cả cải tiến vào Mạch 2; bài toán 2 chia hai mạch tính chất / thuật toán chính) có phải là ngoại lệ đã duyệt so với mẫu NT-RL-14 không? Nếu đã duyệt, phần trừ điểm "Mạch dẫn dắt" vì bố cục mạch nên bỏ.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: sinh viên thấy câu hỏi chung và hai nhánh trả lời, nhưng phải dựa vào trang của mạch khác để hiểu $a^*$, "giảm có hướng" và "đường cơ sở" (L09-5-02, L09-5-03, L09-5-06). |
| Trả lời câu hỏi trung tâm | 7,5 | Chưa tới mốc 8: có điều kiện cho ước lượng kép và REINFORCE, nhưng câu về DQN kép bị cụt, và L09-5-03 không nói vì sao chính sách khả vi hết đổi đột ngột, cũng không nói REINFORCE hội tụ tới đâu. |
| Mạch dẫn dắt | 7 | Mốc 7: các trang đúng, nhưng sơ đồ neo thiếu khâu cải tiến, giới hạn mở nằm lạc ở trang tài liệu, và bài còn lệch trình tự mười bước (bài toán phát biểu sau ví dụ; L09-2-09 chen trước listing; phạm vi DQN kép nằm sau cải tiến). |
| Bảng phương pháp và giới hạn | 7 | Mốc 7: L09-5-02 thiếu cột "Bảo đảm" (thay bằng "Điều kiện dừng"), và giới hạn chưa chỉ ra cải tiến kế tiếp. |
| Liên kết ví dụ–toán | 7,5 | Chưa tới mốc 8: trang định tính, không có số ví dụ là đúng luật, nhưng nhiều ký hiệu trong công thức chính chưa có nghĩa trên trang ($a^*$, $\widehat g$, $Z$, $O'$, $J$). |
| Cân bằng trực giác–chứng minh | 7,5 | Chưa tới mốc 8: kết quả có giả thiết và công thức, nhưng không có câu trực giác nào cho các kết quả (ví dụ "cực đại ưu tiên nhiễu dương"); lý do chỉ xuất hiện dưới dạng câu hỏi ở L09-5-04. |
| Câu hỏi tự kiểm tra | 8 | Mốc 8: ba câu khái niệm kiểm đúng giả thiết và phân biệt, nhưng câu 4 gần như lặp phi ví dụ, chưa có câu vận dụng sang tình huống mới. |
