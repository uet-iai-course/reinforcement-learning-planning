# Nhận xét của Claude CLI (thay Codex): mạch 2 "Chệch dương của phép cực đại và DQN kép", Bài 09 (2027-01-01)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-09-double-dqn-va-gradient-chinh-sach.html` tại `ea96c3e` cộng thay đổi chưa commit; 22 trang (L09-2-00, L09-2-01, L09-2-02, L09-2-03, L09-2-04, L09-2-05, L09-2-06, L09-2-07, L09-2-08, L09-2-10, L09-2-10b, L09-2-11, L09-2-12, L09-2-13, L09-2-14, L09-2-09, L09-2-15, L09-2-16, L09-2-17, L09-2-18, L09-2-19, L09-2-20).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach2-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,64).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Chệch dương của phép cực đại và DQN kép" (mạch 2) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-09-double-dqn-va-gradient-chinh-sach.html#/2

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

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 22 trang của phần này, đúng thứ tự trình chiếu (L09-2-00, L09-2-01, L09-2-02, L09-2-03, L09-2-04, L09-2-05, L09-2-06, L09-2-07, L09-2-08, L09-2-10, L09-2-10b, L09-2-11, L09-2-12, L09-2-13, L09-2-14, L09-2-09, L09-2-15, L09-2-16, L09-2-17, L09-2-18, L09-2-19, L09-2-20), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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
# Nhận xét bản sửa mạch 2: Chệch dương của phép cực đại và DQN kép (Bài 09)

## Kể lại như sinh viên

*Mình là sinh viên đã học mạch 1 và chỉ đọc 22 trang này.*

### 1. Ý đồ của phần này

Ở mạch 1, mục tiêu DQN ở Nóng lấy giá trị của nhanh, đúng hành động có sai số dương lớn nhất (+175/16). Trên CartPole, mạng còn báo 108,5, vượt cận 100. Phần này giải thích hiện tượng đó và cách sửa. Khi các ước lượng không chệch nhưng có nhiễu, cực đại thường rơi vào ô có nhiễu dương, nên trung bình của cực đại không nhỏ hơn cực đại đúng ($\beta\ge0$). Cách sửa là tách hai vai: một bản chọn hành động, một bản độc lập báo giá trị. Mạch đi từ $\beta$ (định nghĩa, số ở Mát và Nóng, phi ví dụ, chứng minh) sang ước lượng kép (số, chứng minh), rồi tới DQN kép: ý tưởng, mục tiêu, listing, chạy tay, cài đặt, kết quả Atari, phạm vi bảo đảm. Cuối mạch là Q-learning kép dạng bảng và bảng so sánh phạm vi bảo đảm của hai thuật toán.

**Không rút ra được từ trang chiếu:**
- **L09-2-12, L09-2-17:** "nhỏ hơn" là tốt hay xấu. L09-2-12 kết luận "cả hai tọa độ nhỏ hơn của DQN". L09-2-17 kết luận "Q-learning kép cho giá trị nhỏ hơn: 29/32 < 117/128". Nhưng mọi giá trị trong lượt chạy tay đều nằm dưới $q_*$ ($q_*(\mathrm M,\mathrm{nh})=\tfrac72$, $q_*(\mathrm N,\mathrm{ch})=\tfrac52$), nên "nhỏ hơn" ở đây lại là "xa giá trị đúng hơn". L09-2-07 đã gỡ được nghịch lý này cho một mục tiêu ("chọn đúng chậm, nhưng chậm vẫn bị đánh giá thấp"). Hai trang chạy tay thì chưa.
- **L09-2-14:** con số 93,5 % hay 114,7 % so với cái gì. Trang không nói 100 % là mức người chơi, cũng không ghi nguồn.

### 2. Các phương pháp

**Phép cực đại trên một bản (mục tiêu DQN cũ)**
- Ý tưởng: lấy ước lượng lớn nhất làm giá trị của trạng thái kế.
- Vì sao hỏng: cùng một vector vừa chọn ô lớn nhất vừa báo giá trị của ô đó, nên nhiễu dương được chọn cũng chính là nhiễu được báo. Ở Mát, nhiễu ±1 cho độ chệch 5/16. Ở Nóng, hai giá trị đúng cách nhau 25/2, nhiễu không đổi được hành động thắng, nên độ chệch bằng 0. Kể được từ L09-2-02 và L09-2-04.
- Còn phải đoán (L09-2-01): nhiễu $\xi_a$ của DQN đến từ đâu (mẫu ngẫu nhiên, khởi tạo hay xấp xỉ hàm). Chỗ này nhẹ, vì hình L09-2-02 tự cho mô hình nhiễu.

**Ước lượng kép**
- Ý tưởng: bản A chọn hành động, bản B độc lập báo giá trị của hành động đó.
- Các bước: bản A chỉ ra ô lớn nhất của mình; bản B đọc ước lượng của chính nó tại ô ấy.
- Vì sao được: biết A chọn gì thì B trung bình vẫn bằng giá trị đúng của hành động được chọn, và giá trị này không vượt giá trị tốt nhất.
- Khác phép cực đại: cần hai bản độc lập. Khi B trùng A thì quay lại 61/16. Ở hàng ba của hình, A chọn nhầm chậm nên kết quả chệch xuống (−3/16). Kể được từ L09-2-05 và L09-2-06.

**DQN kép**
- Ý tưởng: giao vai bản A cho mạng trực tuyến, vai bản B cho mạng mục tiêu có sẵn.
- Các bước:
  - chọn hành động ε-tham lam, thực hiện, lưu mẫu, đặt lại quan sát khi hết lượt hay bị cắt;
  - đủ mẫu và đến lượt tối ưu thì rút lô;
  - với mỗi mẫu: kết thúc thì mục tiêu là phần thưởng; chưa kết thúc thì mạng trực tuyến chọn hành động tốt nhất ở quan sát kế, mạng mục tiêu báo giá trị của hành động đó, rồi cộng với phần thưởng sau khi chiết khấu;
  - đi một bước gradient;
  - cứ $C$ lần tối ưu thì chép mạng trực tuyến sang mạng mục tiêu.
- Vì sao giải được bài toán: mục tiêu không vượt mục tiêu DQN (L09-2-09), và trên τ₀ DQN kép chọn đúng chậm thay cho nhanh (L09-2-07).
- Khác DQN: chỉ đổi dòng 2.4.2 và tốn thêm một lần tính xuôi (L09-2-10b, 13, 14).
- Phạm vi: vẫn có thể chệch lên, vì $\theta^-$ là bản chép trễ của $\theta$.
- **Không rút ra được từ trang chiếu (L09-2-11):** vì sao $\theta$ của DQN kép sau $t=4$ đúng bằng $\theta$ của DQN ở Bài 08. Lý do ($\theta^-=\theta_0$ ở $t=2,3$, rồi $\theta^-=\theta$ ở đầu $t=4$) chỉ hiện một nửa, năm trang sau, ở L09-2-09.
- **Không rút ra được từ trang chiếu (L09-2-09):** vì sao "chép trễ" lại dẫn tới chệch lên. Trang có trường hợp $\theta^-=\theta$ cho 79/32 nhưng không nói câu nối: ngay sau đồng bộ, DQN kép chính là DQN; giữa hai lần đồng bộ, $\theta^-$ là $\theta$ cũ nên sai số của hai mạng tương quan với nhau.

**Q-learning kép**
- Ý tưởng: giữ hai bảng; mỗi bước tung đồng xu chọn bảng được cập nhật. Bảng đó chọn hành động ở trạng thái kế, bảng kia báo giá trị.
- Các bước: chọn hành động ε-tham lam theo tổng hai bảng; tung đồng xu; bảng được chọn tìm hành động tốt nhất ở trạng thái kế; bảng kia cho giá trị; cập nhật bảng được chọn, bảng kia giữ nguyên.
- Khác DQN kép: bảng thứ hai học riêng, không phải bản chép trễ (L09-2-15). Đổi lại có bảo đảm hội tụ dạng bảng (L09-2-18).
- **Không rút ra được từ trang chiếu (L09-2-15, L09-2-16):**
  - vì sao đồng xu làm hai bảng "gần độc lập" (mỗi bảng học từ một phần mẫu khác nhau);
  - vì sao chọn hành động theo $Q_1+Q_2$.
- **Không rút ra được từ trang chiếu (L09-2-17):** điểm khác cốt lõi trên ví dụ. Ở τ₁, $Q_2$ chưa học τ₀ nên chọn chậm, và ½ vừa ghi vào $Q_1$ không đi vào mục tiêu; với một bảng thì ½ đi vào ngay. Số có trên trang nhưng không có câu nào nói ra điều đó.

### 3. Các công thức chính

- **$\widehat Q_a=q_a+\xi_a$ và $\beta$ (L09-2-01, 02):**
  - (1) là trung bình theo nhiễu của ước lượng lớn nhất, (2) là giá trị đúng lớn nhất; hiệu là phần phép cực đại cộng thêm.
  - Có dòng thay số 61/16 − 7/2 = 5/16. Mục tiêu của τ₁ chệch $\gamma\beta_{\mathrm M}$ vì trạng thái kế là Mát. Kể được.
  - Còn một chỗ đoán nhỏ: giá trị đúng 11/4 ở Mát phải tự suy từ $J(\pi_*)=\tfrac72$ ở L09-1-08.
- **Chứng minh $\beta\ge0$ (L09-2-04):** cực đại không nhỏ hơn ước lượng của một hành động tốt nhất $a^\circ$ cố định; lấy kỳ vọng thì được giá trị đúng. Câu "$a^\circ$ cố định, không phụ thuộc nhiễu" nay đã có. Kể được.
- **$\mathbb E[\widehat Q^B_{a^*}]$ (L09-2-05, 06):** có dòng 3/4·7/2 + 1/4·11/4 = 53/16, cùng chứng minh bằng kỳ vọng có điều kiện. Kể được.
- **Mục tiêu DQN kép (L09-2-08):**
  - (1) phần thưởng;
  - (2) mặt nạ kết thúc, nay có nghĩa trên ví dụ nhờ τ₃ ($Z=1$, $y=-10$);
  - (3) giá trị mạng mục tiêu báo cho $a^*_i$, hành động do mạng trực tuyến chọn.
  - Có dòng thay số 76/32. Kể được.
- **DQN kép ≤ DQN (L09-2-09):** kể được chứng minh, và dòng trường hợp riêng (đầu $t=4$, 79/32) nay tính lại được. Trang chưa nói thẳng rằng "79/32 là mục tiêu DQN"; phải tự so với bảng L09-2-07.
- **Cập nhật $\theta_a\leftarrow\theta_a+\tfrac{\alpha}{|B|}\delta\,o$ (L09-2-12):** kể được, thứ tự bộ $\delta$ nay đã ghi rõ. Không rút ra được kết luận nghĩa là gì (xem mục 1).
- **CẬP-NHẬT-KÉP (L09-2-16, 17):** kể được từ listing và bảng chạy tay.
- **Điểm chuẩn hóa (L09-2-14):** không rút ra được từ trang chiếu.

---

## Đối chiếu với nhận xét lần trước

| # | Đề xuất lần trước | Trạng thái | Nhận xét |
|---|---|---|---|
| 1 | Gỡ mâu thuẫn "nhỏ hơn mà xa giá trị đúng hơn" (07, 17, 18) | Làm một phần | L09-2-07 có câu "chọn đúng chậm, nhưng chậm vẫn bị đánh giá thấp", tốt. L09-2-18 ghi "chọn nhầm chậm", tốt. L09-2-17 chưa có câu nào; nghịch lý chuyển sang L09-2-12 và L09-2-17 |
| 2 | Sửa dòng trường hợp riêng (09); nhắc ở 11 vì sao DQN kép trùng DQN tới $t=4$ | Phần lớn | L09-2-09 đã đúng ("đầu bước $t=4$", $\theta^-=\theta=(\tfrac38;\tfrac{15}{32})$, 79/32). Phần "Nhắc lại" ở L09-2-11 chưa sửa |
| 3 | Nguồn nhiễu (01); lý do then chốt của chứng minh (04) | Làm một phần | L09-2-04 có "$a^\circ$ cố định, không phụ thuộc nhiễu" và "như ở Nóng". L09-2-01 chưa nêu nguồn nhiễu |
| 4 | Ước lượng kép chệch xuống (05) | Đã làm | Có "Hàng ba: bản A chọn nhầm chậm"; câu dẫn đã sửa |
| 5 | Cài đặt: ba lần tính xuôi, phi ví dụ (13) | Đã làm | Dùng bảng Mạng/Đầu vào/Kết quả/Gradient thay cho sơ đồ, đọc rõ; phi ví dụ có nhãn |
| 6 | Động cơ Q-learning kép, vai trò đồng xu, chú thích $Q_1+Q_2$ (15, 16) | Làm một phần | L09-2-09 kết bằng "chép trễ", L09-2-15 kết bằng "học riêng, không là bản chép trễ", nên chỗ nối đã có. Vai trò đồng xu và $Q_1+Q_2$ vẫn chưa có |
| 7 | Dời trang phạm vi bảo đảm của DQN kép ra sau cài đặt, trước cải tiến | Phần lớn | L09-2-09 nay đứng sau L09-2-14, đổi tên "Tính đúng: phạm vi bảo đảm của DQN kép", kết bằng giới hạn. Ý "không bảo đảm hội tụ" vẫn chỉ có ở L09-2-18, sau cải tiến |
| 8 | Hai trang ý tưởng trùng số; nghĩa của $(1-Z)$ (08) | Đã làm | Cùng dạng 76/32; thêm τ₃ với $Z=1$ |
| 9 | Nguồn và cách đọc số Atari (14) | Chưa làm | Chỉ thêm "cùng siêu tham số đã chỉnh cho DQN". Vẫn chưa có nguồn và chưa giải thích "điểm chuẩn hóa" |
| 10 | Một mã màu cho hai vai | Làm một phần | L09-2-05, 07, 15 nhất quán (chọn: xanh, đánh giá: tím). Cột $a^*$ trong hai bảng chạy tay chưa theo mã màu |
| 11 | Hình trực quan cho $\beta$ (01) | Chưa làm | Chấp nhận được, vì L09-2-02 đã mang trực giác bằng số |
| 12 | Phi ví dụ chỉ đổi một yếu tố; liên hệ CartPole (03) | Chưa làm | Xem đề xuất 9 bên dưới |
| 13 | Chạy tay cập nhật (12) | Đã làm | Có nhãn $\delta_{\tau_2}$, $\delta_{\tau'_0}$; 61/128 = 244/512; có dòng Kết luận. Kết luận chưa có diễn giải |
| 14 | Các chỗ nhỏ | Làm một phần | Đã làm: câu dẫn L09-2-08; cột "Có bảo đảm / Có thể xảy ra" ở L09-2-18; τ₁ ghi rõ trạng thái kế M. Chưa làm: "ergodic"; câu dẫn L09-2-18 (vẫn cụt); cột Dòng ở L09-2-17; mốc "sau $t=4$" ở L09-2-07; lý do phương án C sai ở L09-2-19 |

Nhìn chung, bản sửa xử lý tốt các lỗi cấu trúc: trình tự đánh giá, dòng kiểm trường hợp riêng, ý nghĩa của $(1-Z)$, trang cài đặt. Phần còn thiếu nằm ở **diễn giải số trên ví dụ** (L09-2-12, 17), ở **lý do của các bước trong Q-learning kép** (đồng xu, $Q_1+Q_2$) và ở **nguồn của ứng dụng** (L09-2-14).

---

## Kiểm trình tự NT-RL-14 cho Bài toán 1

| # | Bước | Trang | Đánh giá |
|---|---|---|---|
| 1 | Bài toán | L09-1-12 | Có |
| 2 | Ví dụ | L09-1-05 | Có |
| 3 | Ứng dụng thực tế có nguồn | L09-1-07, L09-2-14 | **Thiếu nguồn** trên mặt L09-2-14 (van Hasselt, Guez và Silver 2016); con số % chưa đọc được |
| 4 | Tính chất của bài toán | L09-2-01 … 06 | Tốt |
| 5 | Ý tưởng kèm một cập nhật tính tay | L09-2-07, 08 | Có. Chỉ tính mục tiêu, chưa đi tới bước $\theta$; chấp nhận được |
| 6 | Trang "Thuật toán." | L09-2-10, 10b | Có, hàm con có tên, dòng đổi được tô. Lỗi chen trang lần trước đã hết |
| 7 | Chạy tay hiện dần | L09-2-11, 12 | Có, hiện dần đúng thứ tự dòng. Điểm xuất phát ($\theta$ sau $t=4$) chưa có lý do |
| 8 | Cài đặt | L09-2-13 | Có, không mã. Thiếu lưu ý về cờ cắt ngắn $U$ |
| 9 | Đánh giá | L09-2-14, L09-2-09 | Liền mạch: chi phí, Atari, phạm vi. Ý "không bảo đảm hội tụ" chỉ nằm ở L09-2-18, sau cải tiến (lệch nhẹ) |
| 10 | Cải tiến (vòng rút gọn) | L09-2-15 … 18 | Đủ bốn phần; động cơ đã nối với "chép trễ" |
| — | Câu hỏi, Bài tập | L09-2-19, 20 | Có; lời giải bài tập không lên mặt trang |

**Khung khái niệm**
- *Độ chệch của phép cực đại:* định nghĩa (01), ví dụ (02), phi ví dụ (03), tính chất (04). Liên hệ thực tế vẫn chỉ nằm ở mạch 1 (CartPole), trong mạch không nhắc lại.
- *Ước lượng kép:* đủ. Phi ví dụ $\widehat Q^B=\widehat Q^A$ ở L09-2-06 được ghi là "Trường hợp riêng", đồng thời đúng là vi phạm giả thiết độc lập, nên hợp lý.
- *Mục tiêu DQN kép:* đủ. Phi ví dụ có nhãn ở L09-2-13.
- *Quan hệ "trường hợp riêng":* có ở L09-2-00 và L09-2-09. Ở L09-2-09 câu chưa nói vế nào là trường hợp riêng của vế nào (xem đề xuất 4).

**Ranh giới và giả thiết:** đúng ghi chú.
- Bài 08 chỉ được nhắc lại; không có nội dung của Bài 10.
- L09-2-06 nêu đủ điều kiện độc lập.
- L09-2-09 và L09-2-18 nói rõ DQN kép có thể còn chệch lên và không có bảo đảm hội tụ.

---

## Vấn đề còn lại và đề xuất

### Ưu tiên 1: những chỗ sinh viên không tự kể lại được

**1. Kết luận "nhỏ hơn" ở hai trang chạy tay chưa có nghĩa (L09-2-12, L09-2-17, L09-2-18; tiêu chí Ý đồ của mạch, Liên kết ví dụ–toán).**
- **L09-2-12:** thay dòng Kết luận bằng: "Kết luận: $\theta_{\mathrm{nh}}$ tăng ít hơn DQN, vì mục tiêu của $\tau_2$ không còn lấy $\tfrac{15}{16}$ bị thổi phồng của nhanh ở Nóng."
  - Câu này nối thẳng với L09-1-05 (sai số +175/16) và nói được DQN kép sửa cái gì trên ví dụ.
  - Số âm tiết: thêm khoảng 9, trang vẫn dưới 40.
- **L09-2-17:** thay câu cuối bằng: "Ở $\tau_1$, $Q_2$ chưa học $\tau_0$ nên chọn chậm: $\tfrac12$ của $Q_1$ không vào mục tiêu."
  - Đây là cơ chế cốt lõi, và bảng đã có đủ số để thấy nó.
  - Trang hiện khoảng 33 âm tiết; câu mới dài hơn câu cũ khoảng 7, vẫn trong trần.
- **L09-2-18** (trang "So sánh", trần 80, còn chỗ): thêm "Mọi số của ví dụ còn dưới $q_*$ vì khởi tạo bằng 0; tách hai vai chỉ bỏ phần chệch do phép cực đại." Câu này giải thích một lần cho cả L09-2-07, 12 và 17.

**2. Vì sao DQN kép trùng DQN tới hết $t=4$ (L09-2-11; Liên kết ví dụ–toán, Mạch dẫn dắt).**
- Đổi "Nhắc lại: sau $t=4$, …" thành "Nhắc lại: đến hết $t=4$, DQN kép trùng DQN ($\theta^-=\theta_0$, rồi $\theta^-=\theta$):".
- Bỏ "như lượt 2" ở dòng 2.1 để giữ trần 40.

**3. Lý do của đồng xu và của $Q_1+Q_2$ (L09-2-15, L09-2-16; Hiểu trực quan thuật toán, Từ lý thuyết đến thuật toán).**
- **L09-2-15:**
  - gộp hai câu đầu thành một: "Q-learning: một bảng vừa chọn vừa báo $\tfrac12$ vừa ghi từ $\tau_0$." (bớt khoảng 12 âm tiết);
  - dùng chỗ trống thêm nhãn hình dưới đồng xu: "mỗi bảng học từ khoảng nửa số mẫu, nên sai số hai bảng gần độc lập".
  - Như vậy dòng 2.3 của listing gắn được với giả thiết độc lập ở L09-2-06.
- **L09-2-16:** thêm chú thích trong khối mã dưới dòng 2.2: "▷ dùng mẫu đã học của cả hai bảng". Cột trái lên 12 dòng, vẫn ≤ 14.

**4. Cơ chế "chép trễ thì còn chệch lên" (L09-2-09; Cân bằng trực giác–chứng minh, Ý đồ của mạch).**
Trang đang ở khoảng 49/50 âm tiết, nên chỉ thay chữ, không thêm chữ.
- Đổi "Trường hợp riêng $\theta^-=\theta$ (đầu bước $t=4$), trên $\tau_0$:" thành "Trường hợp riêng $\theta^-=\theta$ (đầu $t=4$): mục tiêu DQN kép là mục tiêu DQN:". Câu này cũng đáp đúng yêu cầu chữ "trường hợp riêng" của tác giả.
- Đổi câu cuối thành "Giữa hai lần đồng bộ, $\theta^-$ là $\theta$ cũ: hai mạng tương quan, nên còn chệch lên."

**5. Nguồn và cách đọc số Atari (L09-2-14; Mạch dẫn dắt, bước 3 của NT-RL-14; Liên kết ví dụ–toán).**
Trang "So sánh" có trần 80 và hiện mới khoảng 30 âm tiết. Thêm:
- "Nguồn: van Hasselt, Guez và Silver (2016)."
- "100 %: mức người chơi; 0 %: chơi ngẫu nhiên."

### Ưu tiên 2: trình tự và trực quan hóa

**6. Hình cho "chép trễ" và "gần độc lập" (L09-2-18; Trực quan hóa).**
Thêm vào trang so sánh (trần 80 khi có hình) một hình hai hàng, chung trục bước $t=2,3,4,5$:
- *Hàng DQN kép:* đường $\theta$ đổi ở mỗi bước; đường $\theta^-$ dạng bậc thang, nhảy lên trùng $\theta$ khi $k_{\mathrm{opt}}=2$ và $k_{\mathrm{opt}}=4$. Ghi chú tại đầu $t=4$: "$\theta^-=\theta$: DQN kép = DQN".
- *Hàng Q-learning kép:* dãy đồng xu $Q_1,Q_2,Q_1,Q_2$; ô của bảng được cập nhật tô vàng, bảng kia xám, kèm chữ "giữ nguyên".
- Chú thích: "chép trễ: hai bản trùng nhau ngay sau đồng bộ · đồng xu: hai bản học từ mẫu khác nhau".

Hình này thay câu dẫn cụt "Hai bản chỉ gần độc lập." Nếu chưa vẽ thì ít nhất sửa câu dẫn thành "Cả hai chỉ xấp xỉ giả thiết độc lập của ước lượng kép."

**7. Ô "Có thể xảy ra" của DQN kép thiếu "chệch xuống" (L09-2-18; Liên kết ví dụ–toán).** Câu dưới bảng minh họa đúng DQN kép chệch xuống ở τ′₀, nhưng ô của DQN kép chỉ ghi "còn chệch lên; không hội tụ". Sửa ô thành "còn chệch lên hoặc chệch xuống; có thể không hội tụ (bộ ba bất ổn)".

**8. Lưu ý cài đặt về cắt ngắn (L09-2-13; Hiểu trực quan thuật toán).** Listing lưu cờ $U$ nhưng hàm con chỉ nhận $z$. Thêm một dòng: "Cắt ngắn ($U=1$, $Z=0$) vẫn bootstrap; chỉ $Z=1$ bỏ số hạng tương lai." Thêm khoảng 15 âm tiết, trang vẫn dưới 40.

### Ưu tiên 3: tinh chỉnh

**9. Phi ví dụ L09-2-03.** Hàng "tất định, chệch xuống 1" đổi cùng lúc hai thứ so với hàng 1 (bỏ nhiễu và dời 1), nên sinh viên không biết $\beta<0$ đến từ yếu tố nào. Gợi ý: thêm "cùng nhiễu, chệch xuống 1" ($\beta=\tfrac5{16}-1=-\tfrac{11}{16}$), hoặc giữ hàng cũ nhưng thêm câu "không nhiễu thì cực đại chỉ còn dời đều".

**10. Liên hệ thực tế cho $\beta$ (L09-2-02 hoặc L09-2-04).** Thêm một vế ngắn: "như CartPole: 108,5 vượt cận 100".

**11. Nhãn cột ở hình L09-2-05.** Đổi "kỳ vọng bản B" thành "kỳ vọng bản B = $q$ của hành động được chọn" (khoảng 7 âm tiết, trang vẫn dưới 40). Hình khi đó đọc thẳng thành bước giữa của chứng minh ở L09-2-06.

**12. L09-2-07.** Thêm "sau $t=4$" vào nhãn hai mạng để khớp với L09-2-11. Câu dẫn đầu trang lặp "Trực quan." của L09-2-08, có thể bỏ để lấy chỗ.

**13. L09-2-01.** Nêu nguồn nhiễu ngay trong câu dẫn: "… lấy cực đại trên các ước lượng có sai số (do mẫu và do mạng)".

**14. L09-2-19.** Lời giải nêu thêm vì sao C sai: "khi $Z=1$ hai mục tiêu cùng bằng $R$, nhưng không cần điều kiện đó".

**15. L09-2-06.** Trang có khoảng 12 công thức nội dòng, vượt xa mức "≤ 4 ký hiệu nội dòng". Có thể chuyển câu "vì độc lập: …" thành chú thích (1), (2) dưới công thức hiển thị.

**16. L09-2-16.** Chữ ký Q-LEARNING-KÉP(γ, K, L) không có α, ε, trong khi "Đầu vào" có. Nên thống nhất.

---

## Câu hỏi cho tác giả

1. Nhãn "**Phi ví dụ:**" (L09-2-03, L09-2-13) vẫn không có trong danh sách nhãn được phép, dù khung khái niệm của tác giả đòi phi ví dụ. Có thêm chính thức vào danh sách không? Báo cáo không trừ điểm.
2. "(Mệnh đề 09.2)" còn ở L09-2-04, trong khi "(Mệnh đề 09.4)" ở L09-2-06 đã bỏ. Tác giả muốn giữ hay bỏ các tham chiếu số mệnh đề? Dù chọn cách nào, nên thống nhất trong cả mạch.
3. Ở L09-2-18, giả thiết "ergodic" có đúng là giả thiết trong ghi chú cho định lý hội tụ của Q-learning kép không? Nếu có thì cần giải thích ở lần dùng đầu; nếu không thì bỏ, vì "hai bảng cập nhật vô hạn lần ở mọi cặp" đã đủ.

Không có điểm trừ nào chỉ sửa được bằng cách trái luật. Mọi đề xuất trên giữ nguyên 22 trang, và chữ thêm vào đều được bù bằng chữ bỏ đi như đã ghi.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích và lý do kể được từ L09-2-00 tới L09-2-09, và chỗ nối sang Q-learning kép đã có; còn phải đoán vì sao kết quả "nhỏ hơn" ở L09-2-12 và L09-2-17 là tốt, và con số Atari ở L09-2-14 nghĩa là gì. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: DQN kép kể được bằng lời, khớp listing và chạy tay; còn thiếu lý do của đồng xu và của $Q_1+Q_2$ (L09-2-15, 16), và cơ chế cốt lõi ở τ₁ không được nói ra (L09-2-17). |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: trình tự mười bước đã đúng, phần đánh giá liền mạch; còn thiếu nguồn ứng dụng (L09-2-14), điểm xuất phát chạy tay chưa có lý do (L09-2-11), và ý "không bảo đảm hội tụ" chỉ đến sau cải tiến. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: hình ở L09-2-02, 05, 07, 15 và bảng ở L09-2-13 mang ý chính; quá trình "chép trễ" và "gần độc lập" (L09-2-09, 18) vẫn chỉ có chữ. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: mọi công thức chính có dòng thay số và $(1-Z)$ đã có nghĩa; còn $\theta$ sau $t=4$ (L09-2-11), ý nghĩa của "nhỏ hơn" (L09-2-12, 17) và % Atari (L09-2-14) chưa đọc được từ trang. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: ba kết quả chính đều có số trên ví dụ và dòng chứng minh, và lý do "$a^\circ$ không phụ thuộc nhiễu" đã lên trang; góp ý còn lại về cơ chế chép trễ chỉ là tinh chỉnh. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: dòng 2.4.2 và hàm con được gắn rõ với bản A, bản B; dòng đồng xu và dòng $Q_1+Q_2$ của Q-learning kép chưa gắn với giả thiết độc lập. |
