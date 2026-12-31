# Nhận xét của Claude CLI (thay Codex): mạch 4 "Học trực tiếp chính sách: REINFORCE", Bài 09 (2027-01-01)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-09-double-dqn-va-gradient-chinh-sach.html` tại `ea96c3e` cộng thay đổi chưa commit; 14 trang (L09-4-00, L09-4-01, L09-4-02, L09-4-03, L09-4-04, L09-4-05, L09-4-06, L09-4-07, L09-4-08, L09-4-09, L09-4-10, L09-4-11, L09-4-12, L09-4-13).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach4-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 7,5; Trực quan hóa 7,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,21).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Học trực tiếp chính sách: REINFORCE" (mạch 4) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-09-double-dqn-va-gradient-chinh-sach.html#/4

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
# Nhận xét mạch 4 "Học trực tiếp chính sách: REINFORCE" (Bài 09), bản sau chỉnh sửa

**Tóm tắt.** Bản này sửa được phần lớn các lỗi về **chữ** mà nhận xét trước nêu:
- listing có chú thích "lấy mẫu, không argmax" và "ngược từ cuối";
- bảng chạy tay hiện từ cuối lượt lên;
- L09-4-02 nói rõ $J$ vượt 2;
- phi ví dụ ở L09-4-08 có lý do;
- hai điều kiện Robbins–Monro có nghĩa;
- bài tập 09.16 được nối với xe đua.

Các đề xuất về **hình** gần như chưa làm, và ba lỗi dẫn dắt vẫn còn:
- chưa nêu giới hạn mở và chưa gọi tên "đường cơ sở";
- L09-4-08 vẫn vào trang mà không nói vì sao người ta làm vậy;
- câu hỏi L09-4-10 trùng với bài tập 09.10.

---

## Kể lại như sinh viên

*(Chỉ dựa vào 14 ảnh trang và những gì các mạch trước đã dạy.)*

### 1. Ý đồ của phần này

Mạch 3 cho định lý: gradient của $J$ là kỳ vọng, trên một lượt, của tổng "chiết khấu × lợi tức × hàm điểm". Không biết mô hình $p$ thì không tính được kỳ vọng đó. Vì vậy mạch này thay kỳ vọng bằng **một lượt do chính sách hiện tại sinh**, và được REINFORCE (L09-4-01).

Lý do cần làm vậy hiện ra ở L09-4-02: chỉ một bước trên lượt 2 đã đưa $J$ từ 1,41 lên 2,28. Con số này vượt 2, mức của chính sách "luôn chậm", tức chính sách tốt nhất mà lớp tham lam chọn được.

Mạch đi từ "một lượt thay cho kỳ vọng" (L09-4-01) qua đánh giá: không chệch (L09-4-06), phương sai lớn (L09-4-07), hai cách làm mất tính không chệch (L09-4-08), hội tụ tới điểm dừng (L09-4-09). Mạch kết ở "không chệch nhưng một lượt vẫn có thể làm $J$ giảm" (L09-4-13).

Còn thiếu:
- Ý thứ hai của bài toán 2 là **xác suất đổi mượt, không nhảy** như chính sách tham lam ở L09-1-09. Ý này **không rút ra được từ trang chiếu (L09-4-02, L09-4-04)**: không trang nào cho thấy $p_{\mathrm M},p_{\mathrm N}$ trước và sau một bước. Phải tới lời giải L09-4-13 mới gặp $p_{\mathrm M}=0{,}18$.
- Kết thúc mạch không có câu "giới hạn mở: phương sai lớn". **Không rút ra được từ trang chiếu (L09-4-07, L09-4-09).**

### 2. Phương pháp và thuật toán

**REINFORCE**

- **Ý tưởng trong một câu.** Chơi hết một lượt bằng chính sách hiện tại. Ở mỗi bước, đẩy xác suất của hành động vừa làm theo dấu của lợi tức sau bước đó, với lực tỉ lệ với lợi tức đã chiết khấu về đầu lượt.
- **Các bước, kể bằng lời:**
  1. Khởi tạo tham số.
  2. Sinh một lượt bằng cách **lấy mẫu** hành động theo chính sách, không chọn hành động có xác suất lớn nhất (L09-4-03, dòng 2.1).
  3. Khi lượt kết thúc, tính lợi tức từ mỗi bước, đi **ngược từ cuối**: lợi tức bước này bằng phần thưởng ngay cộng một nửa lợi tức bước sau (dòng 2.2).
  4. Ở mỗi bước, nhân lợi tức đã chiết khấu với hàm điểm, tức hướng làm tăng xác suất của hành động đã chọn. Cộng cả lượt thành một vector, mọi hạng dùng **cùng một tham số** (dòng 2.3).
  5. Đi một bước theo vector đó (dòng 2.4), rồi sinh lượt mới.
- **Vì sao giải được vấn đề.**
  - Vector cộng được chính là đại lượng nằm trong kỳ vọng của định lý, nên trung bình của nó là gradient thật (L09-4-06).
  - Thuật toán không cần mô hình và không có phép cực đại.
  - Trên xe đua, nó đưa $J$ vượt 2 (L09-4-02).
- **Khác phương pháp trước ở đâu.**
  - So với "Monte Carlo gradient": cùng dùng lợi tức thực của lượt, nhưng REINFORCE đi theo hàm điểm để tăng $J$ (L09-4-03).
  - So với DQN kép: không bootstrap, không có phép cực đại (L09-4-13, câu d).
- **Những chỗ còn thiếu:**
  - **L09-4-02: vì sao bảng chỉ cần cột $\widehat g_{\mathrm{nh}}-\widehat g_{\mathrm{ch}}$.** Lý do là $J$ chỉ phụ thuộc $\Delta$. Trang không nhắc ý này, sinh viên phải nhớ L09-3-02. Mức nhẹ, vì dòng "Nhắc lại" về $\Delta$ và dạng $\psi(s,\mathrm{ch})=-\psi(s,\mathrm{nh})$ đã gợi đủ.
  - **L09-4-05: "θ cố định suốt lượt, khi có $G_t$".** Không rõ "khi có $G_t$" nghĩa là "cho tới khi tính xong mọi $G_t$" hay điều gì khác.
  - **L09-4-03: "Monte Carlo gradient".** Tên này dễ lẫn với "ước lượng gradient Monte Carlo", mà REINFORCE lại chính là một ước lượng như vậy. Sinh viên không biết câu này so REINFORCE với thuật toán nào.
  - **So với sai phân hữu hạn của mạch 3** (cần $d+1$ nhóm lượt), REINFORCE lấy cả vector gradient từ một lượt. Không rút ra được từ trang chiếu. Mức nhẹ.

**Hai biến thể chệch (L09-4-08)**

- **Bỏ $\gamma^t$:** các bước muộn nặng như bước đầu. Trên lượt 1 được $(\tfrac{81}8;-\tfrac{81}8)$ thay vì $(\tfrac12;-\tfrac12)$, có lý do và có số.
- **Dùng lượt cũ:** lượt sinh ở $\pi_0$, không do $\pi_\theta$ hiện tại sinh, nên trái giả thiết. Có lý do.
- **Vì sao cài đặt thực tế lại làm hai việc này** (tiết kiệm lượt, đơn giản hóa): **không rút ra được từ trang chiếu (L09-4-08).**
- **$\theta=(\tfrac34;-\tfrac34)$ là $\theta$ sau bước trên lượt 2:** sinh viên phải tự tính từ L09-4-02. Trang không nói, mà L09-4-12 mới nói.

**Hội tụ (L09-4-09)**

- Có giả thiết, có nghĩa của hai điều kiện, có kết luận "tới một điểm dừng".
- **Không rút ra được từ trang chiếu (L09-4-09):**
  - Điểm dừng nằm ở đâu trên xe đua: đỉnh $\Delta\approx-1{,}27$, chỉ thấy lờ mờ trên hình ở L09-4-07.
  - "$J$ trung bình 2,24" là trung bình theo lượt nào, qua bao nhiêu lần chạy.
  - Vì sao con số này thấp hơn đỉnh 2,29.
- **Chi phí $O(Td)$ chỉ có ở tiêu đề.** $T$ và $d$ đo gì, việc nào tốn $Td$: không rút ra được từ L09-4-09.

### 3. Các công thức chính

| Công thức | Kể lại được từ trang | Không rút ra được |
|---|---|---|
| $\theta\leftarrow\theta+\alpha\widehat g$, $\widehat g=\sum_t\gamma^tG_t\psi_\theta(S_t,A_t)$ (L09-4-01) | $\gamma^tG_t$ là lợi tức từ $t$, chiết khấu về bước 0: dấu cho chiều đẩy, độ lớn cho lực đẩy. $\psi$ là hướng tăng xác suất của hành động đã làm. $\alpha$ là bước học. Có dòng thay số ở L09-4-02 và L09-4-04. | — |
| $G_t=R_{t+1}+\tfrac12G_{t+1}$ (L09-4-04) | Lợi tức tính ngược. Hàng của bảng hiện từ $t=3$ lên $t=0$. | — |
| $\psi(s,\mathrm{ch})=o(s)(\tfrac12;-\tfrac12)=-\psi(s,\mathrm{nh})$ (L09-4-02) | Hàm điểm hai hành động ngược dấu, ở Nóng lớn gấp đôi. | Công thức chỉ đúng tại $\theta=0$, nhưng dòng "Nhắc lại" không ghi điều kiện này. |
| $\Delta=\tfrac14(\tfrac12-\tfrac32-5)$ (L09-4-02) | Mỗi hàng góp vào hiệu $\widehat g_{\mathrm{nh}}-\widehat g_{\mathrm{ch}}$. | Vì sao chỉ cần theo dõi $\Delta$ (xem trên). |
| $L(\theta)=-\sum_t\gamma^tG_t\log\pi_\theta$, $-\nabla L(0)=\widehat g$ (L09-4-05) | Có dòng kiểm trên lượt 1. | — |
| $\mathbb E[\widehat g]=\nabla J$, $\tfrac1{128}\cdot\tfrac12+\tfrac1{16}\cdot3+\cdots=\tfrac{414}{289}$ (L09-4-06) | Mỗi lượt góp "xác suất × giá trị" vào trung bình. | **L09-4-06:** $\tfrac{414}{289}$ là $\partial J/\partial\theta_{\mathrm{ch}}(0)$ đã tính ở L09-3-13, nhưng trang không nhắc. Dấu "$+\cdots$" làm phép kiểm thành một lời khẳng định. |
| Độ lệch chuẩn 2,355; 27 % (L09-4-07) | "gấp 1,6 lần gradient", "đẩy $\theta_{\mathrm{nh}}$ lên" có nghĩa. | **L09-4-07:** không có đường tính. Không lượt nào trên hình đi ngược gradient. |
| Bảng $\mathbb E[\cdot]$ và $\nabla J$ (L09-4-08) | So chiều và độ lớn được. | Các số 11; 8,86; 1,75 chỉ là kết quả. Chấp nhận được. |
| $\sum\alpha_k=\infty$, $\sum\alpha_k^2<\infty$ (L09-4-09) | (1) đi đủ xa, (2) nhiễu tắt dần. | Listing dùng $\alpha$ cố định, không có $\alpha_k$. |
| $O(Td)$ (L09-4-09) | — | **L09-4-09:** nghĩa của $T$, $d$ và việc nào tốn chi phí. |

---

## Đối chiếu với nhận xét trước

| Đề xuất | Trạng thái | Đánh giá |
|---|---|---|
| **P1** L09-4-04: hiện theo chiều tính, khớp listing | **Làm tốt phần chính** | Hàng hiện từ $t=3$ lên. Câu dẫn nêu lý do bằng chính công thức $G_t=R_{t+1}+\tfrac12G_{t+1}$. Tiêu đề cột ghi TÍNH-LỢI-TỨC và HÀM-ĐIỂM. Có "Dòng 2.4 cho θ = …". Chưa có dải quỹ đạo phía trên bảng. Dòng 2.1 (SINH-LƯỢT) chưa có lượt bấm riêng. |
| **P2** L09-4-03: thân hai hàm con | **Làm cách khác, đạt ý** | Không viết thân, nhưng chú thích "lấy mẫu $A_t\sim\pi_\theta$, không argmax" và "ngược từ cuối" đã đủ để kể lại. Câu so với Monte Carlo đã đủ nghĩa, nhưng tên "Monte Carlo gradient" gây lẫn (xem G7). |
| **P3** L09-4-01/02: nối với bài toán 2, cho trang ý tưởng điểm nhìn riêng | **Một phần** | Có "$J\colon1{,}41\to2{,}28>2$" và "J vượt 2 của luôn chậm". Câu sau hơi cụt. Chưa có hình xác suất trước/sau, nên ý "đổi mượt" vẫn vắng. Chưa giải thích vì sao bước cuối mạnh nhất. L09-4-02 và L09-4-04 vẫn cùng một khuôn bảng. |
| **P4** L09-4-06: hình phân phối của $\widehat g_{\mathrm{ch}}$ | **Một phần nhỏ** | Thêm dòng hai lượt với xác suất $\tfrac1{128}$, $\tfrac1{16}$ và tổng có "$+\cdots$". Chưa có hình. Chưa nhắc $\nabla J(0)$ của mạch 3. |
| **P5** L09-4-07: vạch $J=2$, lý do từng mũi tên, mũi tên ngược gradient, giới hạn mở | **Một phần nhỏ** | Câu 27 % đã rõ nghĩa ("đẩy $\theta_{\mathrm{nh}}$ lên"). Câu "lượt ngắn … vượt đỉnh" có, nhưng thiếu lý do. Vạch 2 chưa ghi "luôn chậm". Đỉnh chưa được đánh dấu. Không có mũi tên sang phải. **Chưa có giới hạn mở và tên "đường cơ sở".** |
| **P6** L09-4-08: động cơ, lý do, nhãn, vẽ trên đường $J$ | **Một phần** | Có lý do cho cả hai phi ví dụ, có số trên lượt 1, có hàng "lượt cũ, giữ $\gamma^t$". Chưa có câu động cơ. $\theta=(\tfrac34;-\tfrac34)$ chưa được gọi là "θ sau bước trên lượt 2". Bảng vẫn là bảng. |
| **P7** L09-4-09: trực giác hội tụ, khớp thí nghiệm | **Một phần** | Có nghĩa (1), (2) và chữ "ngoài giả thiết". Chưa có điểm dừng trên ví dụ, chưa có đường học, chưa giải nghĩa $O(Td)$. |
| **P8** Thứ tự các trang đánh giá | Chưa làm | Không trừ riêng (xem Câu hỏi cho tác giả). |
| **P9** L09-4-10: không trùng bài tập | **Một phần** | Lời giải đã có lý do. Câu hỏi vẫn là bước (c) của Bài tập 09.10. |
| **P10** L09-4-11: nối với xe đua | **Làm tốt** | "xe đua: trường hợp riêng $x(s)=o(s)$, $\theta=\Delta$", dùng đúng chữ "trường hợp riêng". Còn thiếu "$A=1$ là nhanh". |
| **P11** L09-4-05, L09-4-13 | **Làm tốt** | Bỏ tên hàm kiểu mã, có dòng kiểm $-\nabla L(0)=\widehat g$, câu argmax nối với giả thiết. L09-4-13 có câu kết "$\widehat g$ không chệch, nhưng một lượt có thể làm $J$ giảm". |

---

## Kiểm trình tự NT-RL-14 cho bài toán 2

| # | Bước | Ở đâu | Đánh giá |
|---|---|---|---|
| 1 | Bài toán | L09-1-12 | Đạt (ngoài phạm vi chấm). |
| 2 | Ví dụ | xe đua, L09-1-08…11 | Đạt. |
| 3 | Ứng dụng có nguồn | AlphaGo, L09-1-10 | Ngoài phạm vi chấm. Mạch 4 không quay lại ứng dụng này: khung khái niệm của $\widehat g$ thiếu bước "liên hệ thực tế" trong mạch. |
| 4 | Tính chất | mạch 3 | Đạt. |
| 5 | Ý tưởng kèm một cập nhật tính tay | L09-4-01, L09-4-02 | Đạt. Đã nối với trần 2. Chưa thấy "xác suất đổi mượt". |
| 6 | "Thuật toán." với listing, hàm con có tên | L09-4-03 | Đạt. Lệch nhỏ: dòng 2.4 và Đầu vào dùng $\alpha$ cố định, còn giả thiết hội tụ cần $\alpha_k$. |
| 7 | Chạy tay hiện dần, ngay sau listing | L09-4-04 | Đạt, đúng vị trí, đúng chiều tính. |
| 8 | Cài đặt, không mã | L09-4-05 | Đạt. Một câu chưa rõ nghĩa. |
| 9 | Đánh giá (điểm bất động và hội tụ, chệch–phương sai, chi phí) | L09-4-06 → 07 → 08 → 09 | Đủ đầu mục. **Điểm bất động** chưa nêu tường minh. **Chi phí** chỉ có ở tiêu đề. **Giới hạn mở và tên "đường cơ sở"** chưa có trong mạch. |
| 10 | Cải tiến → bài tập | cải tiến thuộc Bài 10; Câu hỏi L09-4-10, bài tập L09-4-11, bài tập tổng hợp L09-4-12/13 | Bài tập tổng hợp có lời giải, đúng chỗ. L09-4-10 trùng L09-4-12 (c). |

**Điểm trừ "Mạch dẫn dắt":**
- **(a) L09-4-08 vào đột ngột.** Từ "phương sai lớn" (L09-4-07) sang "ước lượng chệch" không có câu nối. Sinh viên không biết vì sao ai đó lại bỏ $\gamma^t$ hay dùng lượt cũ.
- **(b) Thiếu bước "giới hạn mở → đường cơ sở"** ở cuối phần đánh giá. Đây là yêu cầu ranh giới với Bài 10. Tên này chỉ có ở mạch Tổng kết (L09-5-03, L09-5-06), không có trong mạch 4.
- **(c) L09-4-10 hỏi đúng bước (c) của Bài tập 09.10** (L09-4-12), nên lời giải câu hỏi làm lộ hướng đáp số của bài tập.
- **(d) Đánh giá thiếu "điểm bất động"** ($\mathbb E[\text{bước}]=\alpha\nabla J=0$, trên xe đua là đỉnh). Kết luận "tới một điểm dừng" ở L09-4-09 vì thế không neo vào ví dụ.

---

## Kiểm yêu cầu chung và ranh giới

- **Trang tiêu đề mạch L09-4-00:** năm cụm, đều là kiến thức thu được sau mạch. Đạt.
- **Giả thiết:**
  - L09-4-06 và L09-4-09 nêu đúng "lượt do $\pi_\theta$ hiện tại sinh".
  - L09-4-09 chỉ ghi Robbins–Monro. Nếu ghi chú có thêm giả thiết như phương sai của $\widehat g$ bị chặn hay $\nabla J$ Lipschitz thì cần lên trang. Tôi không có ghi chú để kiểm.
- **Khung khái niệm cho ước lượng $\widehat g$:**
  - Có định nghĩa (L09-4-01), ví dụ (L09-4-02, L09-4-04), phi ví dụ vi phạm đúng một thuộc tính (L09-4-08: bỏ $\gamma^t$ / lượt không do $\pi_\theta$ hiện tại sinh), tính chất (L09-4-06, 07, 09).
  - Thiếu "liên hệ thực tế" trong mạch.
- **Câu cụt hoặc mơ hồ:**
  - L09-4-02: "J vượt 2 của luôn chậm."
  - L09-4-05: "θ cố định suốt lượt, khi có $G_t$."
  - L09-4-07: "27 % số lượt": đây là xác suất, không phải tỉ lệ số lượt, vì các lượt có xác suất khác nhau.
- **Ký hiệu nội dòng** (trần 4, theo cách đếm của tôi; nên chạy `deck_lint.py` để có số chính xác):
  - Vượt rõ: L09-4-06 (khoảng 7), L09-4-03 phần chữ (khoảng 7), L09-4-11.
  - Sát trần: L09-4-01, L09-4-04, L09-4-08, L09-4-09 (5–6).
- **Âm tiết:** L09-4-06 khoảng 50, đúng trần 50 của trang "Tính đúng". L09-4-08 khoảng 40–42, sát hoặc vượt trần 40. Các đề xuất dưới đây đều giữ hoặc giảm số này.
- **Số hiệu:** "Bài tập 09.16" (L09-4-11) trùng số với "Mệnh đề 09.16" (L09-3-08). Mức nhẹ.
- **Trần trang:** deck đang ở trần 72 trang. Mọi đề xuất dưới đây không thêm trang.

---

## Góp ý theo trang (ưu tiên giảm dần)

### G1. L09-4-07: thêm giới hạn mở và tên "đường cơ sở"; gắn từng nguồn phương sai vào hình

- **Thay câu "Lượt ngắn: nhanh ở Mát, … vượt đỉnh" (13 âm tiết) bằng:** "Giới hạn mở: phương sai lớn; hướng giảm phương sai có tên đường cơ sở (baseline)." Khoảng 15 âm tiết. Chỉ gọi tên, không giải thích, đúng ranh giới với Bài 10.
- **Đưa ý "lượt ngắn" vào hình bằng nhãn ngắn:**
  - Trên mũi tên lượt ngắn: "2 bước, −10 nặng". Nhãn ≤ 5 âm tiết nên không tính.
  - Trên mũi tên lượt 1: "4 hạng bù trừ".
- **Thêm vạch ngang nét đứt tại $J=2$, nhãn "luôn chậm"**, và **điểm đỉnh** 2,29 tại $\Delta\approx-1{,}27$, nhãn "đỉnh". Hình khi đó tự nói được "vượt 2" và "vượt đỉnh".
- **Thêm một mũi tên ngắn sang phải** để câu 27 % có ví dụ nhìn thấy được. Tôi tính được một lượt như vậy: nhanh ở Mát bốn lần, ba lần đầu ở lại Mát, rồi nhanh ở Nóng. Lượt này cho $\widehat g=(-\tfrac{11}8;\tfrac{11}8)$, $\Delta=+\tfrac{11}{16}$, $J$ giảm, xác suất $\tfrac1{512}$. Tác giả cần kiểm lại. Nhãn: "ngược gradient".
- **Sửa câu 27 %:** "Với xác suất khoảng 27 %, một lượt đẩy $\theta_{\mathrm{nh}}$ lên, ngược gradient."

### G2. L09-4-08: thêm động cơ, nêu rõ θ, và giữ dưới 40 âm tiết

- **Đưa động cơ vào tiêu đề** (tiêu đề không tính âm tiết): "Hai lối tắt khi cài đặt làm ước lượng chệch: bỏ $\gamma^t$, dùng lại lượt cũ".
- **Phi ví dụ thứ hai:** "Phi ví dụ: dùng lại lượt sinh ở $\theta=0$ để đỡ tốn lượt; lượt không do $\pi_\theta$ hiện tại sinh." Viết "lượt sinh ở $\theta=0$" thay cho "$\pi_0$", để không lẫn với chỉ số thời gian.
- **Sửa câu cuối:** "Sau bước trên lượt 2, cả hai ngược chiều $\nabla J$: $J$ giảm." Câu này nêu luôn nguồn gốc của $\theta=(\tfrac34;-\tfrac34)$ và bớt một ký hiệu nội dòng.
- **Nếu còn chỗ, thay bảng bằng mũi tên trên chính đường $J(\Delta)$ của L09-4-07** (một hình nhỏ):
  - Tại $\Delta=0$: mũi tên đúng dài 1,43, mũi tên "bỏ $\gamma^t$" dài 11.
  - Tại $\Delta=-\tfrac32$: mũi tên đúng chỉ sang phải về đỉnh, hai mũi tên chệch chỉ sang trái.
  - Số cụ thể giữ làm nhãn.

### G3. L09-4-09 và L09-4-03: điểm bất động trên ví dụ, $\alpha_k$ trong listing, nghĩa của $O(Td)$

- **L09-4-09: thay dòng thí nghiệm bằng:** "Trên xe đua, điểm dừng là đỉnh $\Delta\approx-1{,}27$, $J\approx2{,}29$. Với $\alpha=\tfrac1{32}$ cố định, ngoài giả thiết, $\Delta$ dao động quanh đỉnh nên $J$ trung bình chỉ 2,24." Ghi rõ "trung bình" lấy theo những lượt nào. Âm tiết vẫn dưới 50.
- **Thêm vào công thức hiển thị** (không tính âm tiết): $\mathbb E[\theta_{k+1}-\theta_k]=\alpha_k\nabla J(\theta_k)=0\iff\nabla J=0$. Đây là dòng "điểm bất động" mà NT-RL-14 đòi.
- **L09-4-03: đổi dòng 2.4 thành** `θ ← θ + α_k ĝ ▷ α_k thỏa Robbins–Monro`, và sửa Đầu vào cho khớp.
- **L09-4-03: thêm chú thích ở dòng 2.3:** `▷ T hàm điểm, mỗi hàm d tọa độ: O(Td)`. Chữ trong `<pre>` không tính âm tiết. Tiêu đề L09-4-09 khi đó có nghĩa.

### G4. L09-4-06: vẽ "không chệch" và giữ dưới trần

- **Thay dòng "Tại θ = 0: lượt 1 cho … ; lượt 2 cho …" bằng một hình phân phối của $\widehat g_{\mathrm{ch}}$ tại $\theta=0$:**
  - Biểu đồ cột hoặc tần suất.
  - Đánh dấu ba lượt đã tính tay, nhãn ngắn: "lượt 1: ½", "lượt 2: 3", "lượt ngắn: 13/2".
  - Vạch "trung bình 1,43", dải ±2,355, vùng âm tô nhạt "27 %".
  - Nhãn ≤ 5 âm tiết không tính. Phần chữ còn khoảng 34 âm tiết, dưới trần 40 của trang có hình.
- **Nối với mạch 3 ngay trong công thức hiển thị:** $\cdots=\tfrac{414}{289}=\tfrac{\partial J}{\partial\theta_{\mathrm{ch}}}(0)$. Không thêm chữ.
- **Hình này là đường tính của 2,355 và 27 %.** Khi đó L09-4-07 có thể bỏ hai câu ấy, lấy chỗ cho G1.

### G5. L09-4-02: cho trang ý tưởng một điểm nhìn riêng và cho thấy "đổi mượt"

- **Thay bảng bằng một dải lượt 2:** Mát →(chậm, +1) Mát →(nhanh, +2) Nóng →(nhanh, −10) Quá nhiệt.
  - Dưới mỗi mũi tên: $\gamma^tG_t$ ($-\tfrac12$, $-\tfrac32$, $-\tfrac52$) và một mũi tên "↓ xác suất hành động đã chọn".
  - Độ dày mũi tên tỉ lệ với phần góp vào $\Delta$ ($+\tfrac12$, $-\tfrac32$, $-5$). Hình tự nói "mạnh nhất ở bước cuối".
- **Giữ dòng hiển thị cuối và thêm xác suất:** $p_{\mathrm M}\colon\tfrac12\to0{,}18,\ p_{\mathrm N}\colon\tfrac12\to0{,}05,\ J\colon1{,}41\to2{,}28>2$. Ý "xác suất đổi mượt, không nhảy" khi đó có mặt.
- **Sửa câu cuối:** "$J$ vượt 2, lợi tức của luôn chậm, chính sách tốt nhất trong lớp tham lam."
- **Ghi "tại $\theta=0$" vào dòng "Nhắc lại"** của hàm điểm.

### G6. L09-4-10: câu hỏi kiểm một giả thiết, không trùng bài tập

Đổi câu hỏi:

> Câu hỏi: Nếu SINH-LƯỢT chọn $A_t$ bằng argmax của $\pi_\theta$ thì $\widehat g$:
> A. vẫn không chệch;
> B. không còn là ước lượng của $\nabla J$, vì lượt không do $\pi_\theta$ sinh;
> C. luôn bằng 0.

Lời giải B kiểm đúng giả thiết của L09-4-05, L09-4-06 và L09-4-08. Hướng đáp số (c) của Bài tập 09.10 khi đó không bị lộ.

Nếu giữ câu hỏi hiện tại, thêm "xa đỉnh $\Delta\approx-1{,}27$" vào lời giải.

### G7. L09-4-04, L09-4-05, L09-4-03, L09-4-11: tinh chỉnh

- **L09-4-04:** thêm lượt bấm 0 hiện cả cột $(S_t,A_t,R_{t+1})$, ghi "SINH-LƯỢT". Sau đó mới hiện $G_t$ từ dưới lên. Thứ tự dòng 2.1 → 2.2 → 2.3 khi đó lộ ra trên bảng.
- **L09-4-05:** sửa thành "Giữ $\theta$ cố định suốt lượt; chỉ cập nhật sau khi tính xong mọi $G_t$."
- **L09-4-03:** đổi "Như Monte Carlo gradient" thành "Như dự đoán Monte Carlo bằng gradient đã học". Nếu đặt tên tiếng Anh thì dùng "gradient Monte Carlo prediction", để không lẫn với "ước lượng gradient Monte Carlo".
- **L09-4-11:** thêm "$A=1$ là nhanh" vào câu (a).

---

## Câu hỏi cho tác giả

1. **Nhãn "Phi ví dụ:"** (L09-4-08, và ở mạch 2, 3) không có trong danh sách nhãn được phép, nhưng khung khái niệm của tác giả đòi phi ví dụ. Có bổ sung nhãn này vào danh sách không? Tôi không trừ điểm.
2. **Hàm mất mát thay thế (L09-4-05)** có tính là khái niệm mới phải đi đủ khung định nghĩa → ví dụ → phi ví dụ → tính chất → liên hệ thực tế không? Nếu có, deck đang ở trần 72 trang nên phải bỏ một trang khác. Tôi không trừ điểm.
3. **Thứ tự trong ngoặc của bước đánh giá** (điểm bất động và hội tụ → chệch–phương sai → chi phí) là bắt buộc hay chỉ là danh mục? Mạch đang theo thứ tự không chệch → phương sai → chệch → hội tụ kèm chi phí. Tôi không trừ riêng.
4. **Trần 4 ký hiệu nội dòng** có áp cho trang "Bài tập: …" (L09-4-11, L09-4-12) không? Đề bài khó viết gọn hơn mà không thay chữ bằng ký hiệu.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Mốc 8, lên 8,5: L09-4-01 và L09-4-02 cho thấy cả việc của mạch lẫn lý do ($J$ vượt 2). Chưa 9 vì ý "xác suất đổi mượt" và giới hạn mở không có trên trang của mạch. |
| Hiểu trực quan thuật toán | 8,5 | Mốc 8, lên 8,5: listing có chú thích lấy mẫu và tính ngược, chạy tay hiện đúng chiều tính. Chưa 9 vì còn chỗ phải đoán ở L09-4-05 ("khi có $G_t$"), ở L09-4-03 (tên "Monte Carlo gradient") và vì sao chỉ theo dõi $\Delta$. |
| Mạch dẫn dắt | 7,5 | Mốc 7, lên 7,5: các trang đúng trình tự NT-RL-14, bài tập 09.16 đã nối với xe đua. Còn L09-4-08 vào không có lý do, thiếu giới hạn mở với tên "đường cơ sở", thiếu điểm bất động, và L09-4-10 trùng L09-4-12. |
| Trực quan hóa | 7,5 | Mốc 7, lên 7,5: sơ đồ vòng (L09-4-01) và đường $J(\Delta)$ (L09-4-07) mang ý chính. Nhưng bản này không thêm hình nào: chạy tay, không chệch, chệch và hội tụ vẫn là bảng hay chữ, hình $J$ chưa ghi "luôn chậm" và đỉnh. |
| Liên kết ví dụ–toán | 8,5 | Mốc 8, lên 8,5: $\widehat g$ có dòng thay số trên hai lượt, L09-4-06 có đường tính một phần. Chưa 9 vì $\tfrac{414}{289}$ chưa được nối với $\nabla J$ của mạch 3, 2,355 và 27 % không có đường tính, $O(Td)$ chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8,5 | Mốc 8, lên 8,5: tính không chệch có dòng chứng minh và số, phi ví dụ có lý do, điều kiện Robbins–Monro có nghĩa. Chưa 9 vì kết quả hội tụ thiếu trực giác trên ví dụ: điểm dừng là đỉnh, $\alpha$ cố định gây dao động. |
| Từ lý thuyết đến thuật toán | 8,5 | Mốc 8, lên 8,5: dòng 2.1 (lấy mẫu), 2.2 (tính ngược) và 2.3 ($\gamma^t$, cùng θ) gắn với định lý và giả thiết. Chưa 9 vì dòng 2.4 dùng $\alpha$ cố định, không khớp giả thiết $\alpha_k$ của kết quả hội tụ. |
