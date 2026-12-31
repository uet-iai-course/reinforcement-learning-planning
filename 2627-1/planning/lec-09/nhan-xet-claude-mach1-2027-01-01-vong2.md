# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường và lập kế hoạch · Bài 09", Bài 09 (2027-01-01)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-09-double-dqn-va-gradient-chinh-sach.html` tại `ea96c3e` cộng thay đổi chưa commit; 13 trang (L09-1-01, L09-1-02, L09-1-03, L09-1-04, L09-1-12, L09-1-05, L09-1-06, L09-1-07, L09-1-08, L09-1-09, L09-1-10, L09-1-11, L09-1-13).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach1-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 7,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,62).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Học tăng cường và lập kế hoạch · Bài 09" (mạch 1) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-09-double-dqn-va-gradient-chinh-sach.html#/1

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
Ảnh đính kèm là 13 trang của phần này, đúng thứ tự trình chiếu (L09-1-01, L09-1-02, L09-1-03, L09-1-04, L09-1-12, L09-1-05, L09-1-06, L09-1-07, L09-1-08, L09-1-09, L09-1-10, L09-1-11, L09-1-13), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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
Tôi đã đọc hết 13 ảnh, `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`. Báo cáo dưới đây chỉ chấm mạch 1.

# Nhận xét mạch 1, Bài 09, bản sau chỉnh sửa (L09-1-01 → L09-1-13)

## Kể lại như sinh viên

### 1. Ý đồ của phần này

DQN của Bài 08 dùng phép cực đại trên giá trị ước lượng ở hai chỗ, và chỗ nào cũng gây hại.

- **Ở mục tiêu:** phép cực đại nhặt đúng hành động bị ước lượng cao nhất so với giá trị đúng. Trên xe đua, đó là nhanh ở Nóng, sai số $+\tfrac{175}{16}$ (L09-1-05). Trên CartPole, ước lượng 108,5 vượt cận 100 của mọi lợi tức (L09-1-06).
- **Ở bước chọn hành động:** chính sách tham lam trên mức nóng chỉ có "luôn chậm" và "luôn nhanh". Nó nhảy từ chính sách này sang chính sách kia khi $\Delta$ chỉ đổi $\tfrac3{32}$, làm $J$ rơi từ 2 xuống $-\tfrac23$ (L09-1-08, L09-1-09). Trong khi đó, một chính sách ngẫu nhiên đơn giản đạt 2,28, hơn cả lớp tham lam (L09-1-11).

Vì vậy bài đặt hai bài toán (L09-1-12): (1) tìm một mục tiêu không chệch lên; (2) học thẳng một chính sách $\pi_\theta$ khả vi, cực đại hóa $J(\theta)$ từ các lượt do chính nó sinh. Mạch đi từ phát biểu hai bài toán, qua ví dụ và ứng dụng của từng bài toán, tới câu hỏi trung tâm (L09-1-13).

Những chỗ không rút ra được từ trang chiếu:
- **L09-1-08, L09-1-11:** Chữ "tất định" vẫn không có trên trang nào. Sinh viên kể được "lớp tham lam chỉ có hai chính sách", nhưng không gọi được tên giới hạn mà đề bài yêu cầu: chính sách tham lam chỉ chọn được chính sách tất định.
- **L09-1-11:** Vì sao chính sách ngẫu nhiên hơn lớp tham lam thì trang không nói. Trang chỉ có nghiệm của hệ Bellman, không có câu trực giác nào, ví dụ "thỉnh thoảng nhanh ở Mát để lấy +2, hiếm khi nhanh ở Nóng để tránh −10, nên gần $\pi_*$ hơn".
- **L09-1-05:** Trên xe đua, sinh viên chỉ thấy cơ chế: cực đại chọn ô có sai số dương lớn nhất. Trang không nói ô đó là hành động **sai**, tức chậm mới tốt hơn theo $q_*$. Bằng chứng "chệch lên" bằng số chỉ có ở CartPole.

### 2. Các phương pháp xuất hiện

| Phương pháp | Kể lại từ mặt trang | Chỗ hổng |
|---|---|---|
| Mục tiêu DQN (nhắc lại) | Lấy phần thưởng, cộng giá trị chiết khấu của hành động tốt nhất ở quan sát kế theo mạng mục tiêu; tắt phần tương lai nếu lượt kết thúc. Dòng "Nhắc lại" ở L09-1-05 cho đủ nghĩa của $y$, $Z$, $O'$. | Hai giá trị đúng $\tfrac52$ và $-10$ ở L09-1-05 có từ đâu: $-10$ thì thấy trên đồ thị, còn $\tfrac52$ không rút ra được từ trang chiếu. |
| Chính sách tham lam theo $Q_\theta$ | Ở mỗi trạng thái, chọn hành động có ước lượng lớn hơn. Hiệu hai ước lượng là $o(s)\Delta$ và $o(s)>0$, nên hai trạng thái luôn chọn cùng một hành động. Lớp tham lam vì thế chỉ có hai chính sách, còn $\pi_*$ (nhanh ở Mát, chậm ở Nóng) nằm ngoài lớp. | Kể được đầy đủ. |
| Tính $J$ bằng hệ Bellman | Viết giá trị của Mát và Nóng theo xác suất hành động và đồ thị chuyển, rồi giải hệ hai ẩn (L09-1-08, L09-1-11). | Dòng $\pi_*$: $\tfrac72$ không có đường tính (L09-1-08). |
| DQN kép | Chỉ có tên (L09-1-03), nút "ước lượng kép → DQN kép" (L09-1-04), câu "chỉ đổi dòng tính mục tiêu" (L09-1-07) và câu "vẫn chọn bằng cực đại" (L09-1-11). | Đổi dòng đó thế nào và vì sao đổi như vậy chữa được L09-1-05: không rút ra được từ trang chiếu. NT-RL-14 đặt ý tưởng sau tính chất nên tôi không trừ điểm. Bìa cũ có cụm "tách chọn khỏi đánh giá"; bỏ cụm đó là đúng yêu cầu, nhưng từ nay mạch 1 không còn gợi ý hướng chữa nào cho bài toán 1. Xem Câu hỏi cho tác giả. |
| Gradient chính sách (AlphaGo) | "Tăng $J$ qua các ván tự chơi"; mạng cho xác suất mỗi nước, đổi liên tục theo tham số (L09-1-10). | AlphaGo chơi cờ vây; $J$ của một ván cờ là gì (thắng +1, thua −1); tăng $J$ bằng cách nào: không rút ra được từ trang chiếu. |
| Q-learning kép, REINFORCE | Chỉ có tên (L09-1-03, L09-1-04). | Ở mạch mở đầu, chỉ có tên là chấp nhận được. |

### 3. Các công thức chính

- **$y=R+\gamma(1-Z)\max_{a'}Q_{\theta^-}(O',a')$ (L09-1-05):** Kể đủ từng thành phần. $R$ là phần thưởng. $\gamma$ chiết khấu phần tương lai. $(1-Z)$ tắt phần tương lai khi kết thúc. $\max$ lấy giá trị lớn nhất mà mạng mục tiêu $\theta^-$ ước lượng ở quan sát kế. $y$ là nhãn cho $Q_\theta(O,A)$. Dòng thay số $\tau_0$ khớp với bảng.
- **$Q_\theta(o,a)=o\,\theta_a$ (L09-1-02):** Mỗi hành động có một trọng số, nhân với mức nóng. Từ đây sinh viên tự tính được $\tfrac34=2\cdot\tfrac38$ và $\tfrac{15}{16}=2\cdot\tfrac{15}{32}$ ở L09-1-05.
- **$G_0<\sum_k0{,}99^k=100<108{,}5$ (L09-1-06):** Lợi tức bị chặn bởi tổng chuỗi hình học, còn ước lượng vượt cận đó. Kể được. Riêng $G_0=99{,}3$ là lợi tức của lượt nào: không rút ra được từ trang chiếu. (Đó là lượt đủ 500 bước: $\tfrac{1-0{,}99^{500}}{0{,}01}\approx99{,}3$.)
- **$Q_\theta(s,\mathrm{nh})-Q_\theta(s,\mathrm{ch})=o(s)\Delta$ (L09-1-08):** Rút được từ L09-1-02. Kể được.
- **$J=2+\tfrac12(\tfrac12J+\tfrac12(-10))$ (L09-1-08):** Kể được nhờ đồ thị ở L09-1-02.
- **Bảng L09-1-09:** Đọc được các cột $\Delta$, tham lam, $J$. Có hai chỗ phải đoán. "$\mathbf q_\theta(2)$": số 2 là mức nóng $o=2$ hay bước 2? "Bước $t$": $\theta$ ở cột bên cạnh là trước hay sau bước $t$?
- **Hệ Bellman ở L09-1-11:** Kể được, và tôi đã kiểm lại nghiệm $\tfrac{308}{135}$ là đúng. Tiêu đề viết "cùng đặc trưng", nhưng cặp $(\tfrac14;\tfrac1{10})$ liên quan tới mức nóng thế nào: không rút ra được từ trang chiếu.
- **$J(\theta)=\mathbb E_{\pi_\theta}[G_0]$ (L09-1-12):** Lợi tức kỳ vọng khi lượt sinh theo $\pi_\theta$. Cụm "lớp chính sách khả vi theo $\theta$" cho đủ nghĩa của $\pi_\theta$. Kể được.

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|
| Bìa bỏ câu luận điểm (L09-1-01) | Đã làm | Tốt. |
| L09-1-02: thêm tiên quyết, nhắc Ví dụ 08.11, giảm ký hiệu nội dòng | Phần lớn | Dòng "Nhắc lại" DQN, bộ nhớ phát lại, mạng mục tiêu: tốt. $Q_\theta$ đã thành công thức hiển thị. "Chính sách đều" đã viết bằng lời. Ví dụ 08.11 chuyển sang L09-1-09, chấp nhận được. Còn hai chỗ: hai lượt chưa được đặt tên "lượt 1", "lượt 2", trong khi các trang sau gọi bằng tên đó; cạnh tô vàng có nhãn nhưng vẫn không nói vì sao tô. |
| L09-1-04: thêm cải tiến Q-learning kép vào sơ đồ neo | Đã làm | Tốt. Sơ đồ giờ đúng chuỗi bài toán → tính chất → thuật toán chính → cải tiến. |
| Đặt bài toán trước ví dụ và ứng dụng | Đã làm | Tác giả đưa L09-1-12 lên ngay sau trang Nội dung, thay vì tách thành hai trang A, D như tôi đề xuất. Cách này đúng NT-RL-14 mà không tốn trang. Tốt. |
| L09-1-05: thêm hàng sai số, ghi nguồn $\theta$, bỏ so sánh với $\tfrac{13}4$ gây hiểu ngược, viết lại câu kết | Phần lớn, tốt | Cột "sai số", hai ô viền và việc bỏ dòng $\tfrac{13}4$ giải quyết được chỗ hiểu ngược. Câu kết đã rõ. Còn thiếu: chữ "Ví dụ 08.11" ở trang này, hình đề xuất, và chữ "báo" (khẩu ngữ) thay cho "ước lượng". |
| L09-1-06: ghi nguồn, giải thích $G_0=99{,}3$, gộp với trang Atari | Một phần | Câu "DQN của Bài 08" cho biết nguồn. $99{,}3$ vẫn chưa có đường tính. Trang không được gộp; tôi đồng ý giữ lại, vì đây là nơi duy nhất của mạch cho thấy "chệch lên" bằng số. |
| L09-1-07: ghi nguồn, thêm hình, sửa câu thiếu chủ ngữ | Một phần | Câu đã đủ chủ ngữ. **Vẫn chưa có nguồn và chưa có hình.** |
| L09-1-08: nói $\pi_*$ là gì, thêm vế "ở hai trạng thái", thêm chữ "tất định", tránh hai phần tử mới | Phần lớn | $\pi_*$ và vế "ở hai trạng thái" đã có. $J$ không còn là phần tử mới vì L09-1-12 đã nêu trước, nên chỉ còn $\Delta$. Còn thiếu chữ **"tất định"**. |
| L09-1-09: thêm bối cảnh, hệ quả, đổi thành hình bậc thang | Phần lớn | Bối cảnh (Ví dụ 08.11), cột $\Delta$, cột $J$, ô tô và câu hệ quả đều tốt. Hình chưa làm. |
| L09-1-10: ghi nguồn, giải thích "gradient chính sách", sửa "mạng ban đầu", nối với bài toán 2 | Một phần | "Mạng ban đầu, học từ nước đi chuyên gia" và "liên tục theo tham số" đã nối được với bài toán 2. **Vẫn chưa có nguồn**, chưa có chữ "cờ vây". |
| L09-1-11: giải thích "cùng đặc trưng", kéo câu "$J\le2$" vào Lời giải | Một phần | Câu cầu nối đã vào Lời giải, tốt. "Cùng đặc trưng" vẫn chưa có căn cứ trên trang. |
| L09-1-12: giải thích $\pi_\theta$ | Đủ dùng | Cụm "lớp chính sách khả vi theo $\theta$" đủ để hiểu $\pi_\theta$. |

---

## Nhận xét theo trang và đề xuất

Cả bài đang ở trần 72 trang (13 + 22 + 16 + 14 + 7). Mọi đề xuất dưới đây đều sửa tại chỗ, không thêm trang.

**L09-1-02 (tiên quyết và quy ước).**
- **Đặt tên hai lượt.** Đặt nhãn đầu hai dòng công thức là "lượt 1:" và "lượt 2:". L09-1-05, L09-1-09 và cả mạch 4 đều gọi bằng các tên này.
- **Bỏ câu "Hai lượt khi mỗi hành động có xác suất một nửa".** Câu này chỉ cần cho mạch 3–4 (tại $\theta=0$). Ở đây nó còn mâu thuẫn ngầm với L09-1-09, nơi lượt 1 là lượt chạy DQN. Thay bằng "Hai lượt dùng chung cả bài; lượt 1 là của Ví dụ 08.11." Số âm tiết gần như không đổi.
- **Số âm tiết.** Tôi ước khoảng 42, trên trần 40. Có thể chuyển các chữ viết tắt "Q, ch, nh" vào hình: "Quá nhiệt (Q)", và một chú giải "ch: chậm · nh: nhanh" (dưới 5 âm tiết nên không tính). Như vậy bớt được khoảng 9 âm tiết.
- **Cạnh tô vàng.** Nhãn "Nóng, chậm: về Mát" chỉ lặp lại nhãn cạnh. Hoặc bỏ tô, hoặc nói rõ lý do tô.

**L09-1-04 (nội dung).** Mục 2 viết "Chệch dương", còn mọi trang khác viết "chệch lên". Nên thống nhất một thuật ngữ (đề xuất "chệch lên").

**L09-1-12 (so sánh hai bài toán).** Vị trí nay đúng. Hai sửa nhỏ:
- Ô Đầu ra của hàng 1 nên viết "mục tiêu bootstrap không chệch lên…" cho khớp phát biểu bài toán.
- Câu dẫn nên viết "Phép cực đại ở hai chỗ của DQN (Bài 08) cho hai bài toán", để giới hạn mà Bài 08 để lại được nói thẳng trên trang.

**L09-1-05 (ví dụ của bài toán 1).** Trang đã tốt hơn nhiều. Còn bốn việc:
1. **Tiêu đề song song với L09-1-08.** Đặt "Cực đại trong mục tiêu: DQN lấy giá trị của nhanh ở Nóng". Hai tiêu đề sẽ lặp đúng hai nhãn hàng của L09-1-12.
2. **Câu kết nói rõ cái hại.** "Cực đại chọn nhanh, hành động có sai số dương lớn nhất, chứ không phải hành động tốt nhất (chậm)."
3. **Ký hiệu nội dòng.** Trang có khoảng 7 ký hiệu ($y$, $Q_\theta(O,A)$, $Z$, $O'$, $\theta^-$, $q_*$, $o$), quá mức 4. Số âm tiết ước khoảng 44. Đổi "báo" thành "ước lượng". Đổi "đúng, $q_*$" thành "giá trị đúng". Đưa $o=2$ và các số của $\theta^-$ vào hình.
4. **Thay bảng bằng hình** (đề xuất lại, vì hình chở được ý chính). Trục dọc là giá trị, từ −11 đến 3. Hai cột: "chậm", "nhanh" ở Nóng.
   - Chấm tròn là giá trị đúng: $\tfrac52$ và $-10$.
   - Chấm thoi là ước lượng của mạng mục tiêu (Ví dụ 08.11): $\tfrac34$ và $\tfrac{15}{16}$.
   - Mũi tên từ tròn tới thoi ghi sai số: $-\tfrac74$ (đi xuống, ngắn) và $+\tfrac{175}{16}$ (đi lên, rất dài, màu đỏ).
   - Ngoặc "max" ôm hai chấm thoi và chỉ vào thoi cao hơn.

   Nhìn hình, sinh viên thấy ngay: thoi cao nhất là thoi có mũi tên đi lên dài nhất. Bên dưới giữ dòng thay số $\tau_0$.

**L09-1-06 (CartPole).** Đổi nhãn "$G_0=99{,}3$" thành "$G_0$ lớn nhất (đủ 500 bước) $=99{,}3$". Nên viết thêm vào câu cuối "…vượt giá trị của mọi chính sách: chệch lên", để trang này khép ý "chệch lên" mà L09-1-05 chỉ cho cơ chế.

**L09-1-07 (ứng dụng Atari).** Đây là chỗ thiếu rõ nhất so với yêu cầu.
- **Ghi nguồn.** Thêm "van Hasselt, Guez và Silver (2016)" ngay trên trang.
- **Hình** (ghi rõ "phỏng theo van Hasselt và cộng sự, 2016"). Hai khung: Asterix và Wizard of Wor. Trục ngang là thời gian huấn luyện.
  - Hàng trên: giá trị ước lượng. DQN là đường đỏ vọt lên; DQN kép là đường xanh đi ngang.
  - Hàng dưới: điểm. Đường DQN rơi đúng lúc đường đỏ phía trên vọt lên; một vạch đứt nối hai thời điểm.
- **Gọn chữ.** Với hình này, chữ chỉ cần một câu kèm nguồn; trang hiện để trống hai phần ba.

**L09-1-08 (chính sách tham lam).** Viết lại câu thành "…lớp tham lam chỉ có hai chính sách tất định: 'luôn chậm' và 'luôn nhanh'." Chỉ thêm 2 âm tiết, mà đủ giới hạn đề bài yêu cầu. Nếu còn chỗ (trang có 1 công thức hiển thị, được 2), thêm cặp Bellman của $\pi_*$ để $\tfrac72$ và $\tfrac52$ có đường tính: $v(\mathrm M)=2+\tfrac14(v(\mathrm M)+v(\mathrm N))$, $v(\mathrm N)=1+\tfrac14(v(\mathrm M)+v(\mathrm N))$, cho $\tfrac72$ và $\tfrac52$. Số $\tfrac52$ này cũng là giá trị đúng ở L09-1-05.

**L09-1-09 (đổi đột ngột).**
- Header "Bước $t$" → "$\theta$ sau bước $t$". Header "$\mathbf q_\theta(2)$" → "giá trị ở Nóng ($o=2$)".
- **Đổi bảng thành hình bậc thang $J$ theo $\Delta$**, cùng hai trục với hình ở L09-3-04 để mạch 3 phủ đường softmax mượt lên đúng chỗ này.
  - Trục ngang $\Delta$ từ −2,5 tới 0,5; trục dọc $J$ từ −1 tới 4.
  - Đoạn ngang $J=2$ khi $\Delta\le0$ (chấm đặc tại 0, ghi "hòa: chọn chậm"). Đoạn ngang $J=-\tfrac23$ khi $\Delta>0$ (chấm rỗng tại 0).
  - Ba điểm: $t=2$ ($\Delta=0$, $J=2$), $t=3$ ($\Delta=\tfrac3{32}$, $J=-\tfrac23$), $t=4$ ($\Delta=-\tfrac{153}{64}$, $J=2$), mỗi điểm ghi $\theta$.
  - Mũi tên từ $t=2$ tới $t=3$ ghi "$\Delta$ đổi $\tfrac3{32}$, $J$ rơi $\tfrac83$".
  - Vạch đứt $J=\tfrac72$ ghi "$\pi_*$, ngoài lớp".

  Câu kết giữ nguyên.

**L09-1-10 (AlphaGo).**
- Ghi nguồn "Silver và cộng sự (2016)". Viết "AlphaGo (chương trình chơi cờ vây)". Câu cuối thay "Nó" bằng "Mạng sau tự chơi".
- **Hình chuỗi khối:**
  1. ván chuyên gia → mạng ban đầu (học bắt chước);
  2. tự chơi;
  3. kết quả: thắng +1, thua −1, chính là $G_0$;
  4. tăng nhẹ xác suất các nước của ván thắng, giảm nhẹ xác suất các nước của ván thua;
  5. mạng mới thắng hơn 80 % số ván trước mạng ban đầu.

  Khối 4 nói được gradient chính sách làm gì; câu "liên tục theo tham số" giải thích vì sao có thể "tăng nhẹ".

**L09-1-11 (câu hỏi).** Lời giải nên thêm một vế trực giác: "nhanh thỉnh thoảng ở Mát (+2), hiếm khi ở Nóng (−10): gần $\pi_*$". Về "cùng đặc trưng": hoặc đổi tiêu đề thành "Câu hỏi: một chính sách ngẫu nhiên trên xe đua", để L09-3-02 khép ý này bằng bảng $(0;-\ln3)\to(\tfrac14;\tfrac1{10})$; hoặc thêm nửa câu "tỉ số nhanh/chậm ở Nóng ($\tfrac19$) bằng bình phương tỉ số ở Mát ($\tfrac13$), vì mức nóng gấp đôi".

**L09-1-13.** Đúng NT11.

---

## Kiểm trình tự NT-RL-14 cho cả bài

Chỉ các lệch nằm ở mạch 1 tính vào điểm; các lệch ở mạch khác chỉ ghi để tác giả biết.

| Bước | Bài toán 1 | Bài toán 2 |
|---|---|---|
| 1. Bài toán | L09-1-12, đặt trước ví dụ ✓ (đã sửa) | L09-1-12 ✓ |
| 2. Ví dụ | L09-1-05 ✓ | L09-1-08, -09, -11 ✓ |
| 3. Ứng dụng có nguồn | L09-1-06, -07: **thiếu tác giả và năm** ✗ | L09-1-10: **thiếu nguồn** ✗ |
| 4. Tính chất | L09-2-01…06: $\beta\ge0$ có số trên ví dụ, phi ví dụ chệch xuống, ước lượng kép $-\tfrac3{16}$, trường hợp riêng $\widehat Q^B=\widehat Q^A$ ✓ | Mạch 3: định nghĩa → softmax ("trường hợp riêng") → phi ví dụ ε-tham lam → $J$ → hàm điểm → định lý → kiểm $\tfrac{414}{289}$ ✓ |
| 5. Ý tưởng kèm một cập nhật tính tay | L09-2-07, -08 ✓ | L09-4-01, -02 ✓ |
| 6. Listing có hàm con | L09-2-10, -10b ✓ | L09-4-03 ✓ |
| 7. Chạy tay hiện dần | L09-2-11, -12 ✓ | L09-4-04 ✓ |
| 8. Cài đặt | L09-2-13 ✓ | L09-4-05 ✓ |
| 9. Đánh giá | L09-2-14 (chi phí, Atari), L09-2-09 (phạm vi: "trường hợp riêng $\theta^-=\theta$", "còn chệch lên vì chép trễ") ✓. Ý "không hội tụ" chỉ có ở L09-2-18, sau phần cải tiến (lệch nhẹ, ngoài mạch 1). | L09-4-06…09: không chệch, phương sai, chi phí, hội tụ tới điểm dừng ✓ |
| 10. Cải tiến | Q-learning kép, vòng rút gọn L09-2-15…18 ✓ | Không có, đúng ranh giới với Bài 10. "Đường cơ sở" có ở L09-5-06 ✓ |
| Câu hỏi, bài tập | L09-2-19, -20 ✓ | L09-3-14, -15; L09-4-10, -11; bài tập tổng hợp có lời giải ở cuối mạch 4 (L09-4-13) ✓ |

**Điểm trừ "Mạch dẫn dắt" ở mạch 1:**
1. Bước "ứng dụng thực tế có nguồn" chưa đạt ở cả hai bài toán (L09-1-07, L09-1-10).
2. Giới hạn "chỉ chọn được chính sách tất định" chưa được gọi tên (L09-1-08).
3. Tiêu đề L09-1-05 không lặp nhãn "cực đại trong mục tiêu" của L09-1-12, trong khi L09-1-08 có lặp nhãn tương ứng. Đây là lệch nhỏ.

---

## Thứ tự sửa đề xuất (giữ 13 trang)

1. L09-1-07, L09-1-10: ghi nguồn và thêm hình như mô tả ở trên.
2. L09-1-08: thêm chữ "tất định". L09-1-11: thêm vế trực giác vào Lời giải.
3. L09-1-09: đổi bảng thành hình bậc thang $J(\Delta)$, cùng trục với L09-3-04.
4. L09-1-05: đổi tiêu đề, sửa câu kết, giảm ký hiệu nội dòng, đổi bảng thành hình mũi tên sai số.
5. L09-1-02: đặt tên lượt 1, lượt 2; giảm âm tiết. L09-1-06: sửa nhãn $G_0$. L09-1-12: thêm "bootstrap" và "(Bài 08)".

---

## Câu hỏi cho tác giả

1. **L09-1-07 (vế mô tả DQN kép ở trang ứng dụng):** Theo NT-RL-14, ý tưởng thuật toán đi sau tính chất. Vì vậy sinh viên không thể kể từ mạch 1 DQN kép đổi gì và vì sao, và tôi không trừ điểm chỗ này. Tác giả có cho phép trang ứng dụng mô tả trong một vế điều bài báo đổi ("mạng trực tuyến chọn hành động, mạng mục tiêu đánh giá") không? Nếu không, "Hiểu trực quan thuật toán" của mạch mở đầu khó vượt mốc 8.
2. **L09-1-03 (giữ từ lần trước):** Tên Q-learning kép, softmax, hàm điểm xuất hiện lần đầu trên trang Mục tiêu, nơi luật chỉ cho mỗi mục tiêu một dòng. Tác giả có chấp nhận đây là tên báo trước, được giải thích ở mạch tương ứng, không?
3. **Ký hiệu "Q" cho Quá nhiệt (L09-1-02):** Chữ này trùng với $Q_\theta$ ngay trên cùng trang. Nếu đây là quy ước đã chốt từ Bài 08, tôi không đề xuất đổi.
4. **Cấu trúc mạch (giữ từ lần trước, ngoài mạch 1):** Bài toán 1 gộp cải tiến vào mạch 2, còn bài toán 2 tách tính chất (mạch 3) và thuật toán (mạch 4). Đây có phải quyết định đã chốt không?
5. **Ngoài mạch 1:** Silver và cộng sự (2016) chưa có ở L09-5-06. Câu "Bài sau trừ khỏi lợi tức một đường cơ sở…" ở L09-5-06 có hợp với quyết định "không nêu tên hay số hiệu bài sau" không?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa 8 và 9: hai bài toán đặt trước, giới hạn của DQN Bài 08 kể lại được từ L09-1-05…11; còn thiếu chữ "tất định" và lý do chính sách ngẫu nhiên vượt lớp tham lam (L09-1-08, L09-1-11). |
| Hiểu trực quan thuật toán | 8 | Mốc 8: hai bài toán đặc tả rõ ở L09-1-12, nhưng hướng chữa chỉ có "chỉ đổi dòng tính mục tiêu" (L09-1-07) và "tăng $J$ qua tự chơi" (L09-1-10), nên không kể lại được DQN kép và gradient chính sách. |
| Mạch dẫn dắt | 8 | Mốc 8: trình tự bài toán → ví dụ → ứng dụng đã đúng và sơ đồ neo đủ chuỗi; còn hai trang ứng dụng thiếu nguồn và giới hạn "tất định" chưa được gọi tên. |
| Trực quan hóa | 7,5 | Giữa 7 và 8: hình ở L09-1-06 và L09-1-11 chở ý chính, nhưng cơ chế sai số (L09-1-05) và cú nhảy (L09-1-09) vẫn là bảng, hai ứng dụng (L09-1-07, -10) chỉ có chữ. |
| Liên kết ví dụ–toán | 8 | Mốc 8: các công thức đều có dòng thay số trên xe đua; còn $\tfrac52$, $\tfrac72$, $99{,}3$ không có đường tính, và "$\mathbf q_\theta(2)$", "Bước $t$" ở L09-1-09 phải đoán nghĩa. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: cận CartPole, lớp tham lam hai phần tử và cơ chế cực đại chọn sai số dương đều có lý do; riêng kết quả 2,28 > 2 chỉ có phép tính, thiếu trực giác. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: sơ đồ neo, câu "DQN kép vẫn chọn bằng cực đại" và "liên tục theo tham số" nối hiện tượng với hai thuật toán; hiện tượng ở L09-1-05 chưa dẫn tới ý tách chọn khỏi đánh giá. |
