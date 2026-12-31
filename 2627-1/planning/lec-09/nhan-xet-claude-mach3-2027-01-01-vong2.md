# Nhận xét của Claude CLI (thay Codex): mạch 3 "Chính sách tham số hóa và định lý gradient chính sách", Bài 09 (2027-01-01)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-09-double-dqn-va-gradient-chinh-sach.html` tại `ea96c3e` cộng thay đổi chưa commit; 16 trang (L09-3-00, L09-3-01, L09-3-02, L09-3-03, L09-3-04, L09-3-05, L09-3-06, L09-3-07, L09-3-08, L09-3-09, L09-3-10, L09-3-11, L09-3-12, L09-3-13, L09-3-14, L09-3-15).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach3-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,29).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Chính sách tham số hóa và định lý gradient chính sách" (mạch 3) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-09-double-dqn-va-gradient-chinh-sach.html#/3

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
# Nhận xét mạch 3 sau chỉnh sửa: "Chính sách tham số hóa và định lý gradient chính sách" (L09-3-00 đến L09-3-15)

## Kể lại như sinh viên

*Vai một sinh viên chỉ đọc 16 trang chiếu, đã học mạch 1 và mạch 2.*

### 1. Ý đồ của phần này

Ở mạch mở đầu, chính sách tham lam theo $Q$ trên mức nóng chỉ có hai dạng: "luôn chậm" ($J=2$) và "luôn nhanh" ($J=-\tfrac23$). Nó nhảy hành động khi $\Delta$ đổi dấu (L09-3-01), trong khi một chính sách ngẫu nhiên vượt cả hai (L09-3-04). Vì vậy mạch đặt việc học thẳng một chính sách khả vi $\pi_\theta$ bằng tăng gradient của $J$. Muốn làm vậy phải có $\nabla J$. Sai phân hữu hạn thì đắt và nhiễu (L09-3-05), còn tác tử không biết mô hình (L09-3-06).

Mạch đi theo thứ tự: định nghĩa chính sách tham số hóa, softmax, hàm mục tiêu, sai phân hữu hạn, hàm điểm và trường hợp một bước, kỳ vọng của hàm điểm bằng 0, xác suất quỹ đạo, định lý cùng ý tưởng chứng minh, dạng phân bố chiếm dụng, rồi so ba cách tính $\nabla J(0)$. Mạch kết bằng câu "mỗi lượt do $\pi_\theta$ sinh cho một mẫu" (L09-3-13).

### 2. Các phương pháp xuất hiện

Mạch không có listing; REINFORCE nằm ở mạch 4. Dưới đây là các cách tính và mô hình chính sách mà mạch dùng.

**a) Chính sách softmax (L09-3-02, L09-3-03)**
- **Ý tưởng:** mỗi hành động có một sở thích; lấy mũ rồi chuẩn hóa thì được xác suất.
- **Các bước:** nhân tham số với đặc trưng để có sở thích; lấy mũ từng sở thích; chia cho tổng.
- **Vì sao giải được vấn đề:** xác suất đổi mượt theo $\Delta$ (đường xanh ở L09-3-03), không nhảy bậc như ε-tham lam, nên lấy đạo hàm được.
- **Khác cách trước:** chính sách tham lam dồn hết xác suất vào một hành động; softmax giữ mọi xác suất dương.
- **Đã đủ:** trang nay nhắc lại $o(\mathrm M)=1$, $o(\mathrm N)=2$, $\Delta$, và gọi tên $\Lambda$ là hàm logistic. Em tự kể được vì sao Nóng dùng $\Lambda(2\Delta)$.
- **Còn phải đoán:** vì sao bảng chọn $\theta=(0;-\ln3)$. Em chỉ nhận ra đó là chính sách của Câu hỏi L09-1-11 nhờ nhớ hai số $\tfrac14$ và $\tfrac1{10}$.

**b) Sai phân hữu hạn (L09-3-05)**
- **Ý tưởng:** nhích từng tọa độ của $\theta$ một chút rồi đo $J$ đổi bao nhiêu.
- **Các bước:** tính $J$ tại $\theta$; với mỗi tọa độ, cộng một bước nhỏ, tính lại $J$, lấy hiệu chia cho bước.
- **Hạn chế:** cần $d+1$ giá trị $J$; không có mô hình thì mỗi giá trị là trung bình nhiều lượt, và sai số bị nhân $\tfrac1\epsilon$.
- **Đã đủ:** đường tính có đủ ba giá trị $J$.
- **Còn phải đoán:**
  - Các giá trị $J$ ấy tính từ hệ Bellman, tức là có dùng mô hình, ngược với câu cuối trang "không có mô hình". Trang không nói điều này.
  - Vì sao hai tọa độ $(1{,}4023;\,-1{,}4523)$ không đối nhau. Điều này **không rút ra được từ trang chiếu (L09-3-05)**.

**c) Hàm điểm và "gradient của kỳ vọng thành kỳ vọng" (L09-3-06 đến L09-3-08)**
- **Ý tưởng:** đạo hàm của xác suất bằng xác suất nhân hàm điểm. Nhờ vậy gradient của một trung bình theo $\pi_\theta$ lại là một trung bình theo $\pi_\theta$, ước lượng được bằng mẫu.
- **Các bước:**
  - tính hàm điểm của hành động, tức đặc trưng của nó trừ đặc trưng trung bình theo chính sách;
  - nhân với đại lượng $f$ của hành động đó;
  - lấy trung bình theo xác suất chọn.
- **Vì sao giải được vấn đề:** chỉ cần công thức của $\pi_\theta$, không cần mô hình.
- **Đã đủ:**
  - dòng biến đổi hai bậc ở L09-3-06;
  - ví dụ một bước ở Mát (L09-3-07) cho $(-\tfrac14;\tfrac14)$, khớp với đạo hàm trực tiếp của $1+p_{\mathrm M}$. Đây là chỗ em hiểu rõ nhất.
- **Còn phải đoán:** câu "ψ đẩy xác suất về hành động đã làm" (L09-3-07) chưa nối với số. Em phải tự suy rằng $\psi(\mathrm M,\mathrm{nh})=(-\tfrac12;\tfrac12)$ làm $\Delta$ tăng, nên làm $p_{\mathrm M}$ tăng.

**d) Định lý gradient chính sách (L09-3-09 đến L09-3-11)**
- **Ý tưởng:** gradient của $J$ là trung bình, trên các lượt do $\pi_\theta$ sinh, của tổng theo bước của "chiết khấu × lợi tức sau hành động × hàm điểm".
- **Các bước:**
  - xác suất quỹ đạo là tích của các thừa số chính sách và các thừa số động lực (hình ba hàng ở L09-3-09). Lấy log rồi đạo hàm thì động lực biến mất, còn lại tổng hàm điểm;
  - mẹo tỉ số khả năng biến $\nabla J$ thành trung bình của $G_0$ nhân tổng hàm điểm;
  - tách $G_0$ thành phần trước bước $t$ và $\gamma^tG_t$ (hình dòng thời gian ở L09-3-11). Phần trước bước $t$ đã biết khi biết lịch sử, và đóng vai $c$ của Mệnh đề 09.16, nên kỳ vọng của nó nhân hàm điểm bằng 0.
- **Vì sao giải được vấn đề:** vế phải không còn đạo hàm của động lực, nên một lượt cho một mẫu. Em chỉ đọc được ý này ở câu "mỗi lượt do $\pi_\theta$ sinh cho một mẫu" (L09-3-13), sau hai trang khác. Trên chính L09-3-10, tích ba thừa số **làm gì** (đẩy xác suất của $A_t$ lên khi $G_t>0$, xuống khi $G_t<0$) **không rút ra được từ trang chiếu (L09-3-10)**. Nhãn "(1) chiết khấu" cũng không nói vì sao có $\gamma^t$; em phải lật sang hình ở L09-3-11.
- **Chỗ chuyển thiếu lý do:** từ L09-3-08 (một trạng thái) sang L09-3-09 (cả quỹ đạo), trang không nói vì sao cần xác suất quỹ đạo: trên cả lượt, $\theta$ còn đổi các trạng thái được ghé.

**e) Dạng phân bố chiếm dụng (L09-3-12)**
- **Ý tưởng:** thay $G_t$ bằng kỳ vọng của nó là $q_\pi(S_t,A_t)$, rồi gom các bước theo trạng thái, với trọng số là tần suất ghé có chiết khấu.
- **Đã đủ:** câu đầu nay cho lý do thay $G_t$ bằng $q_\pi$.
- **Không rút ra được từ trang chiếu (L09-3-12):**
  - vì sao có thừa số $\tfrac1{1-\gamma}$;
  - vì sao Quá nhiệt có $\nu=\tfrac1{17}$;
  - $\pi$ trong $q_\pi$, $\nu^\pi_\gamma$ chính là $\pi_\theta$ (em đoán).

**f) Đạo hàm hệ Bellman và bảng so sánh (L09-3-13)**
- **Ý tưởng:** đạo hàm nghiệm hệ Bellman theo $p_{\mathrm M}$, $p_{\mathrm N}$, rồi dùng quy tắc chuỗi qua $\Lambda$.
- **Không rút ra được từ trang chiếu (L09-3-13):**
  - hai số $-\tfrac{280}{289}$ và $-\tfrac{688}{289}$;
  - ở dòng phân bố chiếm dụng, các thừa số $2$, $\tfrac14$ (Mát) và $\tfrac12$ (Nóng). Em đoán được $2=\tfrac1{1-\gamma}$, còn $\tfrac14$, $\tfrac12$ thì không.
- **Đọc được:** câu "Trực quan." cho biết $\tfrac{10}{17}$ và $\tfrac{172}{17}$ là chênh giá trị. Em kiểm được từ bảng L09-3-12: $\tfrac{29}{17}-\tfrac{19}{17}$ và $\tfrac2{17}-(-10)$.

### 3. Các công thức chính

| Công thức (trang) | Kể lại bằng lời | Chỗ thiếu |
|---|---|---|
| Định nghĩa chính sách tham số hóa (L09-3-01) | Ở mỗi trạng thái là một phân phối trên hành động: tổng bằng 1, mọi xác suất dương, khả vi theo $\theta$; hành động được rút từ phân phối đó. | đủ |
| Softmax, $h=\theta^\top x$, $p_{\mathrm M}=\Lambda(\Delta)$, $p_{\mathrm N}=\Lambda(2\Delta)$ (L09-3-02) | Sở thích lớn thì xác suất lớn; mẫu số chuẩn hóa. Ở Nóng, mức nóng 2 nhân đôi hiệu sở thích. | đủ |
| Gaussian (L09-3-03) | Hành động liên tục quanh trung bình $\mu_\theta(s)$, độ rộng cố định. | không có liên hệ thực tế (góc lái), dù L09-5-04 hỏi đúng điều này |
| $J=\mathbb E[G_0]$ và hệ Bellman (L09-3-04) | $J$ là lợi tức kỳ vọng từ Mát; mỗi vế là trung bình theo $p$ của "thưởng + chiết khấu × giá trị kế". | đủ |
| Sai phân hữu hạn (L09-3-05) | Độ dốc theo một tọa độ xấp xỉ bằng thay đổi của $J$ chia cho bước. | $J$ ở đây tính bằng mô hình; vì sao hai tọa độ không đối nhau |
| $\psi=\nabla\log\pi$ và $\nabla\sum\pi f=\mathbb E[\psi f]$ (L09-3-06) | Hàm điểm là gradient của log xác suất; nhờ nó, gradient của trung bình thành trung bình của "hàm điểm × $f$". | đủ |
| Hàm điểm softmax và một bước ở Mát (L09-3-07) | (1) đặc trưng của $a$ trừ (2) đặc trưng trung bình. Một bước: $\tfrac12\cdot1\cdot\psi_{\mathrm{ch}}+\tfrac12\cdot2\cdot\psi_{\mathrm{nh}}=\nabla(1+p_{\mathrm M})$. | "đẩy xác suất về hành động đã làm" chưa nối với hướng của $\Delta$ |
| $\mathbb E[c\,\psi]=0$ (L09-3-08) | Trung bình có trọng số của hàm điểm là gradient của tổng xác suất, tức gradient của 1, bằng 0. | đủ; $c$ nay được nói là "không phụ thuộc hành động" |
| $p_\theta(\zeta)$ và Bổ đề (L09-3-09) | Tích của (trạng thái đầu) × (chính sách) × (động lực); log của tích là tổng, động lực không chứa $\theta$. Hình cho tích $\tfrac1{128}$ và tổng $\psi=(-1;1)$. | lý do cần xét cả quỹ đạo |
| Định lý, ba thừa số (L09-3-10) | (1) $\gamma^t$, (2) lợi tức sau $A_t$, (3) hàm điểm. | tích ba thừa số làm gì; trang không có dòng thay số nào (bản trước có số hạng $t=0$ của lượt 1, nay đã bỏ) |
| $G_0=G_{<t}+\gamma^tG_t$ (L09-3-11) | Phần đã biết trước bước $t$ và phần phụ thuộc $A_t$; phần đã biết là $c$ của Mệnh đề 09.16. | đủ |
| $\nu^\pi_\gamma$ và dạng chiếm dụng (L09-3-12) | Tần suất ghé có chiết khấu, đã chuẩn hóa; gradient là trung bình theo $\nu$ và $\pi$ của $q_\pi\psi$. | $\tfrac1{1-\gamma}$; $\nu(\text{Quá nhiệt})=\tfrac1{17}$ |
| Ba cách tính (L09-3-13) | Hai cách chính xác cho $\tfrac{414}{289}$; sai phân hữu hạn lệch 0,030. | $-\tfrac{280}{289}$, $-\tfrac{688}{289}$, $\tfrac14$, $\tfrac12$ |

Tôi đã kiểm lại các số sau và tất cả đều đúng:
- $J(0)=\tfrac{24}{17}$, $v(\mathrm N)=-\tfrac{84}{17}$;
- $\nu=(\tfrac{14}{17},\tfrac2{17},\tfrac1{17})$;
- $\partial J/\partial p_{\mathrm M}=-2\cdot\tfrac{14}{17}\cdot\tfrac{10}{17}=-\tfrac{280}{289}$ và $\partial J/\partial p_{\mathrm N}=-2\cdot\tfrac2{17}\cdot\tfrac{172}{17}=-\tfrac{688}{289}$;
- tích $\tfrac1{128}$ và tổng $\psi=(-1;1)$ ở L09-3-09;
- đáp án B ở L09-3-14.

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trạng thái | Nhận xét |
|---|---|---|
| L09-3-07: đưa trường hợp một bước lên làm trực giác, bỏ dòng "Hạng (2)…" | **Đã làm, tốt** | Có dòng thay số và đối chiếu $\nabla(1+p_{\mathrm M})$. Dòng cuối L09-3-13 vẫn nhắc lại mà không gọi lại trang này. |
| L09-3-06: thêm dòng biến đổi $\nabla\sum\pi f=\sum\pi\psi f$ | **Đã làm, tốt** | Bước then chốt nay có đường đi rõ. |
| L09-3-10: thêm "Ý nghĩa:", đổi nhãn "(1) chiết khấu", giữ số hạng $t=0$ | **Chưa làm**; số hạng $t=0$ còn **bị bỏ** | Đây là chỗ yếu nhất còn lại. |
| L09-3-10: giả thiết khớp L09-5-01 | **Đã làm** | Nay ghi "softmax tuyến tính hoặc Gaussian σ cố định". |
| L09-3-13: cho mỗi số một nghĩa; hình thanh đóng góp; câu trạm dừng | **Làm một phần** | Có câu "Dạng lợi tức dùng $G_t$ thay $q_\pi$: mỗi lượt… cho một mẫu". Các thừa số $2$, $\tfrac14$, $\tfrac12$, $-\tfrac{280}{289}$ vẫn chưa có nghĩa; chưa có hình. |
| L09-3-08 và L09-3-11: gắn số Mệnh đề, nói rõ $c$ | **Đã làm, khá** | Có "(Mệnh đề 09.16)" ở cả hai trang; giả thiết có "$c$ không phụ thuộc hành động". L09-3-08 chưa nói nó sẽ được dùng ở đâu. |
| L09-3-12: thêm dòng lý do và $\tfrac1{1-\gamma}$ | **Làm một phần** | Có lý do thay $G_t$ bằng $q_\pi$; chưa có bước gom theo trạng thái, nên chưa có $\tfrac1{1-\gamma}$ và $\tfrac1{17}$. |
| L09-3-05: cho các giá trị $J(\epsilon e_k)$ | **Đã làm** | Chưa nói các giá trị này dùng mô hình; vẫn dùng $\epsilon$, dễ lẫn với $\varepsilon$ ở L09-3-03. |
| L09-3-02: nhắc $\Delta$, $o$, gọi tên $\Lambda$ | **Đã làm** | Hình cơ chế softmax chưa có. |
| L09-3-03: sửa chấm hòa, dời nhãn $1-\varepsilon/2$ | **Đã làm, đúng** | Chấm đặc ở 0,1, vòng rỗng ở 0,9, khớp quy tắc "đồng hạng, chọn chậm". Liên hệ thực tế cho Gaussian chưa có. |
| L09-3-04: nói thành lời "softmax vượt mọi chính sách tham lam"; tách nhãn | **Đã làm** | Phi ví dụ $y_i$ vẫn giữ (vi phạm nhiều thuộc tính cùng lúc). |
| L09-3-09: viết lại câu cụt "θ vào J qua…" | **Bỏ câu thay vì viết lại** | Hết cụm cụt, nhưng mất lý do chuyển từ một trạng thái sang cả quỹ đạo. |
| L09-3-14: thêm câu "hành động ít được chọn có hàm điểm lớn hơn" | **Chưa làm** | Tiêu đề hứa bài học này nhưng mặt trang không nói ra. |
| L09-3-15: thay "hành lang ngắn" bằng Mát của xe đua | **Chưa làm** | Vẫn là một ví dụ thứ hai có tính tay, và tên "hành lang ngắn" không được giải thích. |
| Nhãn ngoài danh sách ("Quy tắc chuỗi:", "Thêm giả thiết:") | **Đã làm** | Nay là câu thường. |

Tóm lại: các chỗ "không rút ra được" lớn nhất của bản trước đã được sửa tốt, gồm bước $\nabla\mathbb E=\mathbb E[\psi f]$, trường hợp một bước, đường tính sai phân hữu hạn, lỗi hình và giả thiết lệch. Còn lại là nhóm "mỗi số có một nghĩa" ở L09-3-12 và L09-3-13, cùng ý nghĩa của định lý ở L09-3-10.

---

## Nhận xét chung

**Điểm mạnh**
- Thứ tự trong khối tính chất nay hợp lý: một bước (L09-3-07) đứng trước một trạng thái với $\mathbb E[\psi]=0$ (L09-3-08), rồi mới tới cả lượt (L09-3-09 đến L09-3-11).
- Ba hình mang ý chính: đường $J(\Delta)$ có đỉnh trên vạch "luôn chậm" (L09-3-04), ba hàng chính sách / động lực / hàm điểm (L09-3-09), dòng thời gian $H_t$, $G_{<t}$, $\gamma^tG_t$ (L09-3-11).
- Một ví dụ xe đua xuyên suốt, các số khớp nhau trên mọi trang.
- Phi ví dụ ε-tham lam (L09-3-03) và chính sách tất định (L09-3-08) mỗi cái vi phạm đúng một thuộc tính.
- Mạch không lấn sang Bài 10: $c$ không bị gọi là đường cơ sở, $q_\pi$ không bị gọi là critic.

**Điểm yếu còn lại**
1. L09-3-10 chỉ nêu tên ba thừa số, không nói tích của chúng làm gì và đem lại gì, và không còn dòng thay số nào.
2. L09-3-13 và L09-3-12 còn các số không có nghĩa trên trang: $2$, $\tfrac14$, $\tfrac12$, $-\tfrac{280}{289}$, $-\tfrac{688}{289}$, $\tfrac1{1-\gamma}$, $\tfrac1{17}$. Điều đáng tiếc là hai cách chính xác thực ra dùng **cùng những thừa số**: $-\tfrac{280}{289}=-2\cdot\tfrac{14}{17}\cdot\tfrac{10}{17}$. Trang bỏ lỡ chính điểm cho thấy vì sao hai cách khớp nhau.
3. Chỗ chuyển L09-3-08 → L09-3-09 mất lý do sau khi câu cụt bị bỏ.
4. Ký hiệu trùng:
   - L09-3-13 có cả "mô hình $p$" và "$\partial J/\partial p_{\mathrm M}$" trên cùng một bảng;
   - L09-3-15 lại dùng $p=\pi_\theta(1\mid s)$;
   - $\epsilon$ (bước sai phân, L09-3-05) đứng sát $\varepsilon$ (ε-tham lam, L09-3-03).
5. L09-3-15 vẫn dùng "hành lang ngắn", trong khi câu (c) chỉ cần đặc trưng $(1;0)$, $(0;1)$, đúng là đặc trưng của Mát.

---

## Kiểm trình tự NT-RL-14 cho Bài 09

| # | Bước | Bài toán 1 (DQN kép) | Bài toán 2 (gradient chính sách) | Ghi chú |
|---|---|---|---|---|
| 1 | Bài toán | L09-1-12 | L09-1-12 | ✓ |
| 2 | Ví dụ | L09-1-05 | L09-1-08, 1-09, 1-11 | ✓ |
| 3 | Ứng dụng có nguồn | L09-1-06, 1-07 | L09-1-10 | Mặt trang mạch 1 không ghi nguồn; L09-5-06 chưa có Silver và cộng sự 2016. Ngoài phần chấm. |
| 4 | Tính chất | L09-2-01 đến 2-09 | **L09-3-01 đến 3-13** | ✓ đủ: softmax, $J$, hàm điểm, định lý với giả thiết đúng, kiểm số |
| 5 | Ý tưởng + một cập nhật tính tay | L09-2-07 | L09-4-01, 4-02 | ✓ |
| 6 | Trang "Thuật toán." | L09-2-10, 2-10b | L09-4-03 | ✓; HÀM-ĐIỂM lấy từ L09-3-07 |
| 7 | Chạy tay hiện dần | L09-2-11, 2-12 | L09-4-04 | ✓ |
| 8 | Cài đặt | L09-2-13 | L09-4-05 | ✓ |
| 9 | Đánh giá | L09-2-14, 2-09, 2-18 | L09-4-06 đến 4-09 | ✓ |
| 10 | Cải tiến | L09-2-15 đến 2-17 | không có, đúng ranh giới Bài 10 | ✓ |
| + | Câu hỏi / Bài tập | L09-2-19, 2-20 | **L09-3-14, 3-15**; L09-4-10, 4-11; bài tổng hợp có lời giải ở L09-4-12, 4-13 | ✓ |

**Chỗ lệch trong mạch 3 (tính vào "Mạch dẫn dắt")**
- Chỗ lệch (a) của bản trước, trường hợp một bước đặt sau định lý, **đã sửa**.
- **(b)** L09-3-08 không nói nó chuẩn bị cho bước nào. L09-3-11 có gọi ngược lại, nhưng sinh viên đọc L09-3-08 chưa thấy vì sao cần nó.
- **(c)** L09-3-08 → L09-3-09 thiếu câu chuyển (xem điểm yếu 3).
- **(d)** Trạm dừng nối bước 4 sang bước 5 có ở L09-3-13, nhưng chỉ là dòng thứ hai trong ba dòng cuối. Mạch lại kết bằng dòng "Lượt một bước là trường hợp riêng", một ý đã có ở L09-3-07, nên câu nối sang REINFORCE bị chìm.
- **(e)** Bài tập L09-3-15 đưa vào ví dụ thứ hai có tính tay, trái TB25.

**Đối chiếu yêu cầu chung của tác giả**
- Dòng khóa L09-3-00: năm cụm đều là kiến thức thu được, và nay mỗi cụm đều có chỗ đứng trong mạch (cụm 2 ở L09-3-04, cụm 5 ở L09-3-13). ✓
- "Trường hợp riêng": có ở L09-3-02 (softmax) và L09-3-13 (lượt một bước). ✓
- Khung khái niệm:
  - *Hàm mục tiêu:* phi ví dụ "nhãn $y_i$" vi phạm nhiều thuộc tính cùng lúc (không là kỳ vọng, không tính từ trạng thái đầu, có bootstrap).
  - *Chính sách tham số hóa, hàm điểm:* thiếu liên hệ thực tế ngay trong mạch.
  - *Phân bố chiếm dụng:* thiếu phi ví dụ. Có thể chấp nhận vì đây là khái niệm phụ.
- Tên chưa giải thích: "hành lang ngắn" (L09-3-15); $\pi$ trong $q_\pi$, $\nu^\pi_\gamma$ (L09-3-12).
- Ranh giới Bài 08 và Bài 10: đúng. Giả thiết "lượt do $\pi_\theta$ sinh" có ở L09-3-13. ✓

---

## Đề xuất theo trang, xếp theo ưu tiên

Deck đang đúng trần 72 trang (13 + 22 + 16 + 14 + 7), nên mọi đề xuất sửa trong trang có sẵn.

### Ưu tiên 1: chỗ sinh viên chưa tự kể lại được

**L09-3-13: cho thấy hai cách chính xác dùng cùng thừa số** (Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh)
- Dòng đạo hàm hệ Bellman: viết $-\tfrac{280}{289}=-2\cdot\tfrac{14}{17}\cdot\tfrac{10}{17}$ và $-\tfrac{688}{289}=-2\cdot\tfrac2{17}\cdot\tfrac{172}{17}$. Thêm một vế: "$\partial J/\partial p_s=\tfrac{\nu(s)}{1-\gamma}\,(q(s,\mathrm{nh})-q(s,\mathrm{ch}))$: (lượt ghé $s$ có chiết khấu) × (lợi thế của nhanh)".
- Dòng phân bố chiếm dụng: ghi một lần thứ tự thừa số "$\tfrac1{1-\gamma}\cdot\nu(s)\cdot$ chênh $q\cdot\pi(\mathrm{ch}\mid s)\pi(\mathrm{nh}\mid s)\,o(s)$", để $\tfrac14=\tfrac12\cdot\tfrac12\cdot1$ và $\tfrac12=\tfrac12\cdot\tfrac12\cdot2$ có nghĩa.
- **Hình đề xuất,** thay hộp "Trực quan.":
  - hai thanh ngang "đóng góp vào $\partial J/\partial\theta_{\mathrm{ch}}$": Mát $\tfrac{70}{289}$, Nóng $\tfrac{344}{289}$;
  - cạnh mỗi thanh, ba ô thừa số: Mát có $\nu=\tfrac{14}{17}$ (ô to), chênh $q=\tfrac{10}{17}$ (ô nhỏ), $\pi\pi o=\tfrac14$; Nóng có $\tfrac2{17}$ (ô nhỏ), $\tfrac{172}{17}$ (ô to), $\tfrac12$;
  - chú thích: "ít ghé nhưng chênh giá trị lớn".
- Đổi thứ tự hai dòng cuối để mạch kết bằng trạm dừng: "Lượt một bước (trang Hàm điểm của softmax) là trường hợp riêng." rồi "Dạng lợi tức không chứa đạo hàm của mô hình: mỗi lượt do $\pi_\theta$ sinh cho một mẫu của $\nabla J$."
- Thêm một vế: "$J$ chỉ phụ thuộc $\Delta$, nên $\partial J/\partial\theta_{\mathrm{nh}}=-\partial J/\partial\theta_{\mathrm{ch}}$; sai phân một phía lệch vì $J$ cong." Vế này trả lời câu hỏi còn treo ở L09-3-05.
- Ở cột "Cần biết", viết "mô hình chuyển" thay cho "mô hình $p$", để khỏi lẫn với $p_{\mathrm M}$ ngay bên cạnh.

**L09-3-10: nói tích ba thừa số làm gì** (Hiểu trực quan thuật toán; Liên kết ví dụ–toán)
- Thay bảng chú giải ba cột bằng một dòng, có cùng hoặc ít âm tiết hơn: "(1)(2) lợi tức sau $A_t$, đưa về bước 0 · (3) hướng tăng $\pi_\theta(A_t\mid S_t)$". Như vậy khớp đúng chú giải ở L09-4-01.
- Đặt lại một ví dụ số ngắn, có thể ngay dưới công thức: "Lượt 1, $t=0$: $\tfrac74\cdot(-\tfrac12;\tfrac12)$, $G_0>0$ nên tăng xác suất nhanh ở Mát."
- Theo đếm tay của tôi, trang đang quanh 45 âm tiết (giả thiết khoảng 37, cộng bảng chú giải). Cần chạy `deck_lint.py`. Đổi bảng thành một dòng chú giải sẽ giữ trang dưới trần.

**L09-3-12: thêm bước gom theo trạng thái** (Cân bằng trực giác–chứng minh; Liên kết ví dụ–toán)
- Đổi câu đầu thành hai nhịp:
  - định nghĩa $\nu$ trước, ghi "$\pi=\pi_\theta$";
  - sau đó: "Thay $G_t$ bằng $q_\pi(S_t,A_t)$ rồi gom các bước theo trạng thái: $\sum_t\gamma^t\Pr(S_t=s)=\tfrac{\nu(s)}{1-\gamma}$." Câu này giải thích luôn thừa số $\tfrac1{1-\gamma}$.
- Thêm một vế dưới bảng: "Quá nhiệt là trạng thái hút, giữ phần còn lại $1-\tfrac{14}{17}-\tfrac2{17}=\tfrac1{17}$; $q_\pi=0$ nên không góp vào gradient."
- Nếu còn chỗ, có thể thay chữ bằng hình nhỏ: ba cột $t=0,1,2$ xuất phát từ Mát, với $\Pr(S_t)$ lần lượt là $(1;0;0)$, $(\tfrac34;\tfrac14;0)$, $(\tfrac{10}{16};\tfrac4{16};\tfrac2{16})$; trọng số $1,\tfrac12,\tfrac14$; mũi tên "cộng, nhân $1-\gamma$" dẫn tới $(\tfrac{14}{17};\tfrac2{17};\tfrac1{17})$.

**L09-3-09: khôi phục lý do chuyển, viết thành câu đủ nghĩa** (Mạch dẫn dắt)
- Câu mở đầu đề xuất: "Trên cả lượt, $\theta$ còn đổi các trạng thái được ghé; xác suất quỹ đạo tách phần chứa $\theta$ khỏi phần động lực."

**L09-3-15: đặt câu (c) trên Mát của xe đua** (Mạch dẫn dắt, TB25)
- Đề xuất: "Ở Mát của xe đua, $x(\mathrm M,\mathrm{ch})=(1;0)$, $x(\mathrm M,\mathrm{nh})=(0;1)$; đặt $u=\pi_\theta(\mathrm{ch}\mid\mathrm M)$…". Giữ nguyên $\theta=(\tfrac12\ln2;0)$, khi đó $u=\tfrac{\sqrt2}{1+\sqrt2}$.
- Sửa luôn tệp bài tập. Làm vậy bỏ được ví dụ thứ hai, bỏ được tên không giải thích, và hết trùng chữ $p$.

### Ưu tiên 2: trực quan hóa và khung khái niệm

**L09-3-02: vẽ cơ chế softmax thay cho bảng hai dòng** (Trực quan hóa)
- Hai khung tại $\theta=(0;-\ln3)$, mỗi khung là ba cột thanh nối bằng mũi tên "mũ" rồi "chuẩn hóa":
  - Mát: sở thích $(0;-\ln3)$ → mũ $(1;\tfrac13)$ → xác suất $(\tfrac34;\tfrac14)$;
  - Nóng: sở thích $(0;-2\ln3)$ → mũ $(1;\tfrac19)$ → xác suất $(\tfrac9{10};\tfrac1{10})$.
- Chú thích: "chính sách của Câu hỏi ở mạch mở đầu, $J\approx2{,}28$".

**L09-3-07: nối "Trực quan." với số** (Hiểu trực quan thuật toán)
- Đề xuất: "Trực quan. Đi theo $\psi(\mathrm M,\mathrm{nh})=(-\tfrac12;\tfrac12)$ thì $\Delta$ tăng, $p_{\mathrm M}$ tăng: hàm điểm là hướng tăng xác suất của chính hành động đó."

**L09-3-04: thay phi ví dụ** (khung khái niệm; tính vào Mạch dẫn dắt)
- Đề xuất, vi phạm đúng thuộc tính "kỳ vọng": "Phi ví dụ: lợi tức $G_0$ của một lượt cũng gán một số cho $\theta$ nhưng ngẫu nhiên: lượt 1 cho $\tfrac74$, lượt 2 cho $-\tfrac12$, trong khi $J(0)=\tfrac{24}{17}$."
- Câu này còn ngắn hơn câu hiện tại, giúp trang (theo đếm tay khoảng 45 âm tiết) về dưới trần 40, và chuẩn bị cho REINFORCE.

**L09-3-03: liên hệ thực tế cho Gaussian**
- Thêm vế: "như góc lái liên tục". Vế này chuẩn bị cho câu tự kiểm tra ở L09-5-04.

**L09-3-05: một vế về mô hình và đổi ký hiệu bước**
- Đề xuất: "Các giá trị $J$ trên tính từ hệ Bellman, tức là dùng mô hình; không có mô hình, cần $d+1$ trung bình lợi tức…"
- Đổi bước sai phân sang $\eta$ (ở đây và ở L09-3-13), để khỏi lẫn với $\varepsilon$ của L09-3-03.

**L09-3-08: chỉ trước chỗ dùng** (Mạch dẫn dắt)
- Thêm một vế ở dòng phi ví dụ hoặc dòng đầu: "Mệnh đề này cho phép bỏ phần thưởng quá khứ trong định lý."

**L09-3-14: nói bài học của tiêu đề**
- Thêm sau "Lời giải:": "Hành động ít được chọn có hàm điểm lớn hơn: $\tfrac34$ so với $\tfrac12$ ở $\theta=0$."

---

## Câu hỏi cho tác giả

*Các điểm dưới đây chỉ sửa được bằng cách trái luật cố định, hoặc cần tác giả quyết định. Chúng không tính vào điểm.*

1. **Mật độ ký hiệu:** L09-3-05, 3-08, 3-09, 3-10 và 3-12 vượt trần "≤ 4 ký hiệu nội dòng". L09-3-12 còn có hai phần tử mới ($\nu$ và dạng định lý mới). Tách trang sẽ vượt trần 72. Tác giả chấp nhận mật độ hiện tại, hay muốn gộp hoặc bỏ trang nào? Một ứng viên là gộp L09-3-12 vào L09-3-13: L09-3-13 là trang "So sánh", trần 80.
2. **Khung mạch:** tính chất của bài toán 2 (mạch 3) và thuật toán chính (mạch 4) nằm ở hai mạch, trong khi luật ghi "một mạch tính chất + thuật toán chính". Đây có được coi là biến thể hợp lệ không?
3. **Nhãn "Phi ví dụ:"** không có trong danh sách nhãn được phép, dù khung khái niệm của tác giả đòi phi ví dụ. Tác giả xác nhận được dùng nhãn này?
4. **Đánh số:** "Mệnh đề 09.16" (L09-3-08, 3-11) và "Bài tập 09.16" (L09-4-11) trùng số. Đây là hai dãy đánh số riêng, hay có nhầm?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: lý do cần thấy rõ từ L09-3-01, 3-04, 3-05, 3-06, và đã có câu trạm dừng ở L09-3-13; nhưng ý nghĩa của định lý vẫn phải ghép nhiều trang, nên phần kể lại chưa đầy đủ. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: bước $\nabla\mathbb E=\mathbb E[\psi f]$ nay có dòng biến đổi và ví dụ một bước, nhưng L09-3-10 chưa nói tích ba thừa số làm gì, và "Trực quan." ở L09-3-07 chưa nối với số. |
| Mạch dẫn dắt | 8 | Mốc 8: thứ tự một bước → một trạng thái → cả lượt đã đúng, còn chỗ chuyển L09-3-08 → 3-09 thiếu lý do, trạm dừng bị chìm cuối L09-3-13, và bài tập L09-3-15 dùng ví dụ thứ hai. |
| Trực quan hóa | 8 | Mốc 8: hình L09-3-03 (đã sửa), 3-04, 3-09, 3-11 mang ý chính, nhưng cơ chế softmax (L09-3-02), tần suất ghé (L09-3-12) và đóng góp theo trạng thái (L09-3-13) vẫn viết bằng chữ. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: phần lớn công thức có dòng thay số đúng từ xe đua, còn $2$, $\tfrac14$, $\tfrac12$, $-\tfrac{280}{289}$, $\tfrac1{1-\gamma}$, $\tfrac1{17}$ chưa có nghĩa, và L09-3-10 không còn dòng thay số. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: $\mathbb E[\psi]=0$, Bổ đề và định lý đều có số và dòng chứng minh hoặc hình; dạng chiếm dụng (L09-3-12) mới có nửa lý do, thiếu bước gom theo trạng thái. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: HÀM-ĐIỂM (L09-3-07), tăng gradient (L09-3-05), $\gamma^tG_t$ (L09-3-11) và "lượt do $\pi_\theta$ sinh cho một mẫu" (L09-3-13) đều có gốc trong mạch; câu cuối này chưa đứng ở vị trí kết mạch và chưa nói rõ "không cần đạo hàm của mô hình". |
