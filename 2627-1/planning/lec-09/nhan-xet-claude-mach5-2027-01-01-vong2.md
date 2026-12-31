# Nhận xét của Claude CLI (thay Codex): mạch 5 "Tổng kết", Bài 09 (2027-01-01)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-09-double-dqn-va-gradient-chinh-sach.html` tại `ea96c3e` cộng thay đổi chưa commit; 7 trang (L09-5-00, L09-5-01, L09-5-02, L09-5-03, L09-5-04, L09-5-05, L09-5-06).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach5-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Trả lời câu hỏi trung tâm 8,5; Mạch dẫn dắt 8,0; Bảng phương pháp và giới hạn 8,0; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 7,5; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,64).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem phần "Tổng kết" (mạch 5) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-09-double-dqn-va-gradient-chinh-sach.html#/5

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
# Báo cáo góp ý (lần 2): Mạch 5 "Tổng kết", Bài 09 "DQN kép và gradient chính sách"

## Kể lại như sinh viên

*Tôi đóng vai sinh viên đã học Mạch 1–4. Tôi chỉ đọc ảnh và chữ của bảy trang, từ L09-5-00 đến L09-5-06.*

### 1. Ý đồ của phần này

Câu hỏi trung tâm (L09-5-03) cho biết phép cực đại trên giá trị ước lượng gây hỏng ở hai chỗ. Ở mục tiêu, nó làm mục tiêu chệch lên. Khi chọn hành động, nó làm chính sách đổi hành động đột ngột. Sơ đồ ở L09-5-03 tách hai chỗ này thành hai nhánh, mỗi nhánh đi qua bài toán, tính chất, thuật toán chính, cải tiến và giới hạn mở. Mạch Tổng kết gom lại bốn thứ:
- giả thiết không được bỏ của từng kết quả (L09-5-01);
- so sánh ba thuật toán theo quy tắc cập nhật, dữ liệu dùng, bảo đảm và giới hạn (L09-5-02);
- ba câu kết luận có điều kiện (L09-5-03);
- câu hỏi tự kiểm tra, bài tập, tài liệu và một câu dẫn sang bài sau (L09-5-04 → L09-5-06).

Từ trang chiếu tôi kể được mạch đi từ đâu tới đâu. Có một chỗ tôi không rút ra được từ trang chiếu (L09-5-03): **vì sao "đổi hành động đột ngột" là có hại**. Hệ quả cụ thể ($J$ rơi mạnh khi $\theta$ đổi rất ít; lớp tham lam chỉ chứa chính sách tất định) chỉ có ở Mạch 1. Câu "Chính sách khả vi đổi liên tục" cũng không nói rõ đại lượng nào đổi liên tục, xác suất hay $J$.

### 2. Các phương pháp

**Ước lượng kép (tính chất nền)**
- **Ý tưởng:** một bản ước lượng chọn hành động, một bản khác báo giá trị của hành động đó (L09-5-01, L09-5-03).
- **Vì sao giải được:** không chệch lên khi hai bản độc lập và bản đánh giá không chệch (L09-5-01).
- **Không rút ra được từ trang chiếu (L09-5-01, L09-5-03):** *cơ chế*, tức vì sao tách chọn khỏi đánh giá thì hết chệch lên. Câu trực quan "cực đại ưu tiên nhiễu dương; bản đánh giá độc lập nên nhiễu của nó không bị chọn lọc" không còn trên trang nào của Tổng kết.

**DQN kép**
- **Ý tưởng:** mạng trực tuyến chọn hành động ở quan sát kế, mạng mục tiêu báo giá trị của hành động đó.
- **Các bước (L09-5-02):** rút một lô từ bộ nhớ phát lại. Với mỗi mẫu, mạng $\theta$ chọn $a^*$ bằng arg max ở $O'$. Mạng $\theta^-$ báo giá trị của $a^*$; giá trị này nhân chiết khấu rồi cộng vào phần thưởng, và hạng bootstrap bị bỏ khi lượt kết thúc. Cuối cùng đi một bước gradient về mục tiêu đó. Lần này tôi kể đủ các bước được, vì $a^*$ đã có định nghĩa trên trang.
- **Vì sao giải được:** mục tiêu không vượt mục tiêu DQN. Nó chỉ dừng ở mức đó vì mạng mục tiêu là bản sao trễ (L09-5-03).
- **Không rút ra được từ trang chiếu (L09-5-02, L09-5-03):**
  - "bản sao trễ" vi phạm giả thiết nào. Ý "không độc lập với $\theta$" chỉ xuất hiện dưới dạng câu hỏi 1 ở L09-5-04;
  - DQN kép không có bảo đảm hội tụ. Ghi chú có nêu ý này, nhưng mặt trang Tổng kết không nhắc.
- **Khác DQN:** chỉ khác ở số hạng bootstrap (đọc được khi so công thức ở L09-5-02).

**Q-learning kép**
- **Ý tưởng và các bước (L09-5-02):** với mỗi chuyển, tung đồng xu chọn bảng được cập nhật. Bảng đó chọn hành động, bảng kia đánh giá. Phương pháp hội tụ tới $q_*$ ở dạng bảng và có thể chệch xuống.
- **Không rút ra được từ trang chiếu (L09-5-02, L09-5-03):** vì sao nó là *cải tiến* của DQN kép. Ý "bảng thứ hai học riêng, không phải bản sao trễ, nên gần giả thiết độc lập hơn" có ở L09-2-15 nhưng không có ở Tổng kết. Sơ đồ chỉ gắn nhãn "cải tiến". Điều kiện hội tụ cũng chỉ còn chữ "dạng bảng".

**REINFORCE**
- **Ý tưởng:** chạy một lượt bằng chính sách hiện tại, rồi đẩy $\theta$ theo tổng các hàm điểm, mỗi hàm điểm nhân với lợi tức chiết khấu.
- **Các bước:** sinh lượt, tính lợi tức, cộng tổng, đi một bước $\alpha$ (L09-5-02).
- **Vì sao giải được:** không còn phép cực đại. Chính sách khả vi đổi liên tục. Ước lượng không chệch khi lượt do $\pi_\theta$ hiện tại sinh, và phương pháp tới một điểm dừng của $J$ (L09-5-01, L09-5-02, L09-5-03).
- **Không rút ra được từ trang chiếu (L09-5-02):**
  - điều kiện để tới điểm dừng (bước học Robbins–Monro);
  - hàm điểm *đo gì*, tức hướng tăng xác suất của hành động đã làm. Trang chỉ ghi tên "hàm điểm".
- **Khác DQN kép:** dùng lượt của chính sách hiện tại chứ không dùng lô phát lại (cột Dữ liệu dùng). Ý "lợi tức thực, không bootstrap" không được nói.

**Giới hạn mở:** phương sai lớn. Đường cơ sở là "một số không phụ thuộc hành động, trừ khỏi lợi tức" (L09-5-06). Lần này tôi hiểu được tên "đường cơ sở", nhưng phải đọc tới trang Tài liệu tham khảo mới gặp nó.

### 3. Các công thức chính

| Công thức (trang) | Kể lại bằng lời | Chỗ không rút ra được |
|---|---|---|
| $\mathbb E[\max_a\widehat Q_a]\ge\max_a q_a$ (L09-5-01) | Trung bình của cực đại các ước lượng không nhỏ hơn cực đại các giá trị đúng. | $\widehat Q$ là ước lượng, $q$ là giá trị đúng: chỉ đoán được qua chữ "ước lượng không chệch". |
| $\mathbb E[\widehat Q^B_{a^*}]\le\max_a q_a$ (L09-5-01) | Bản B báo giá trị cho hành động do bản kia chọn; tính trung bình, giá trị này không vượt cực đại đúng. | Đủ (cột giả thiết nói rõ $a^*$ do bản kia chọn). |
| $Q_{\theta^-}(O',a^*)\le\max\mathbf q_{\theta^-}(O')$ (L09-5-01) | Giá trị mạng mục tiêu báo cho $a^*$ không vượt cực đại của chính mạng đó. | Không rút ra được từ trang chiếu (L09-5-01): vế phải chính là số hạng bootstrap của mục tiêu DQN. Cụm "cùng $\theta^-$" vẫn cụt (cùng với cái gì?). $O'$ không được nhắc là quan sát kế. |
| $\nabla J=\mathbb E[\sum_t\gamma^tG_t\psi_t]$ (L09-5-01) | Gradient của $J$ bằng kỳ vọng trên một lượt của tổng (chiết khấu × lợi tức × hàm điểm). | $J$ (lợi tức kỳ vọng) và $G_t$ (lợi tức từ bước $t$) không được nhắc. $\psi_t$ dùng ở đây trước khi L09-5-02 ghi "hàm điểm". |
| $\mathbb E[\widehat g]=\nabla J$, $\widehat g=\sum_t\gamma^tG_t\psi_t$ (L09-5-01) | Ước lượng tính từ một lượt, lấy trung bình, đúng bằng gradient. | Đủ ($\widehat g$ đã có định nghĩa ngay trong ô). |
| $y=R+\gamma(1-Z)Q_{\theta^-}(O',a^*)$, $a^*=\arg\max_{a'}Q_\theta(O',a')$ (L09-5-02) | Mạng $\theta$ chọn, mạng $\theta^-$ đánh giá; $(1-Z)$ tắt hạng bootstrap. | $Z$ chỉ đoán được qua cụm "mẫu chưa kết thúc" ở trang trước. |
| $\theta\leftarrow\theta+\alpha\sum_t\gamma^tG_t\psi_t$ (L09-5-02) | Một bước tăng gradient theo $\widehat g$. | Hàm điểm đo gì (xem trên). |

**Những chỗ cần sửa trước hết:**
1. Vế phải của bất đẳng thức DQN kép và cụm "cùng $\theta^-$" (L09-5-01).
2. Cơ chế "tách chọn khỏi đánh giá" và lý do Q-learning kép là cải tiến (L09-5-02, L09-5-03).
3. Đại lượng nào "đổi liên tục" (L09-5-03).

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|
| L09-5-00: thêm cụm "chọn phương pháp theo dữ liệu dùng và giả thiết"; gộp hai cụm DQN kép | Đã làm | Cụm mới tốt. Nhưng khi gộp, cụm DQN kép thành câu khó đọc: "mạng trực tuyến chọn, mạng mục tiêu, một bản sao trễ, đánh giá, nên chỉ giảm chệch lên" đọc như một danh sách bốn thứ (lỗi mới). |
| L09-5-01: giả thiết Gaussian lệch với L09-3-10 | Đã giải quyết | L09-3-10 nay có "softmax tuyến tính hoặc Gaussian $\sigma$ cố định", khớp với L09-5-01. |
| L09-5-01: hàng DQN kép bỏ "$Z=0$", thêm vai chọn | Làm một phần | Đã có "$\theta$ chọn $a^*$; mẫu chưa kết thúc". "cùng $\theta^-$" vẫn cụt. Câu "Mục tiêu DQN là trường hợp riêng … khi $\theta^-=\theta$" chưa có ở Tổng kết. |
| L09-5-01: hàng REINFORCE thêm "$\theta$ cố định trong lượt; giả thiết của định lý" | Chưa làm | Hàng chỉ ghi "lượt do $\pi_\theta$ hiện tại sinh", nên sinh viên có thể nghĩ đó là giả thiết duy nhất. |
| L09-5-01: thêm kết quả "kỳ vọng của hàm điểm bằng không" | Chưa làm | Câu hỏi 2 (L09-5-04) đòi "nêu kết quả đã dùng", mà kết quả cần dùng lại không có trong bảng. |
| L09-5-01: dòng Ký hiệu; định nghĩa $\widehat g$ | Làm một phần | $\widehat g$ đã có định nghĩa trong ô ✓. $J$, $G_t$, $\widehat Q$/$q$, $O'$ chưa được nhắc. |
| L09-5-01: bố cục cột Công thức | Đã làm | Công thức không còn gãy dòng, hàng cuối không còn chạm chân trang. |
| L09-5-02: cột "Bảo đảm" thay "Điều kiện dừng" | Đã làm tốt | Đây là thay đổi quan trọng nhất. Còn thiếu điều kiện Robbins–Monro cho REINFORCE và câu "không bảo đảm hội tụ" cho DQN kép. |
| L09-5-02: định nghĩa $a^*$ | Đã làm | Ý "mạng trực tuyến chọn" hiện ra ngay trong công thức. |
| L09-5-02: Giới hạn có "→" chỉ cải tiến kế tiếp | Chưa làm | "bản sao trễ", "có thể chệch xuống" và "phương sai lớn" không chỉ tới bước kế. "hành động vẫn chọn bằng cực đại" vẫn mơ hồ: hành động trong mục tiêu hay hành động thực hiện? |
| L09-5-02: "$\psi_t$: hàm điểm" | Đã làm | Nhưng nhãn đặt ở trang sau lần dùng đầu (L09-5-01). |
| L09-5-02: REINFORCE "dùng một lần" | Chưa làm | Góp ý nhỏ. |
| L09-5-03: bỏ câu cụt "chỉ giảm có hướng", bỏ nhãn ngoài danh sách | Đã làm tốt | Ba câu kết luận nay đủ nghĩa và có điều kiện. |
| L09-5-03: vẽ lại sơ đồ neo theo chuỗi bài toán → thuật toán chính → cải tiến, thêm giới hạn mở nét đứt | Đã làm phần khung | Có ô gốc, hai cạnh "ở mục tiêu" / "khi chọn", thẻ vai trò, ô cải tiến, hai ô giới hạn mở ✓. Chưa có các dòng phụ nêu điều kiện, mũi tên từ "vẫn chọn bằng cực đại" sang bài toán 2, và "→ đường cơ sở". |
| L09-5-03: đưa lên ngay sau L09-5-00 | Chưa làm | Góp ý nhỏ. |
| L09-5-04: câu vận dụng sang tình huống mới | Đã làm | Câu 4 (góc lái liên tục) đúng loại vận dụng. Nhưng câu hỏi tự gọi tên "chính sách Gaussian", nên gần như đã gợi ý sẵn đáp án. |
| L09-5-04: nhãn "(khái niệm)/(vận dụng)" | Chưa làm | Góp ý nhỏ. |
| L09-5-05: viết rõ "bài củng cố" | Đã làm | "Bài tập củng cố 09.1–09.4 trong ghi chú" đọc rõ. |
| L09-5-06: thêm Silver và cộng sự 2016 | Chưa làm | Vẫn thiếu nguồn gốc của ứng dụng AlphaGo, dù tác giả yêu cầu ứng dụng có nguồn. |
| L09-5-06: bỏ Rainbow; đồng dạng mục Williams | Đã làm | Các mục nay cùng một dạng. |
| L09-5-06: giải thích "đường cơ sở"; chuyển câu về bảng hoặc kết luận | Làm một phần | Câu đã giải thích "một số không phụ thuộc hành động" ✓, nhưng vẫn nằm ở trang Tài liệu tham khảo. Ô Giới hạn của REINFORCE chưa gọi tên đường cơ sở. |
| Trình tự cả bài: phát biểu bài toán sau ví dụ; L09-2-09 chen trước listing | Đã sửa | L09-1-12 nay đứng ngay sau Nội dung. L09-2-09 nay đứng sau phần đánh giá L09-2-14. |

---

## Kiểm trình tự mười bước (NT-RL-14) cho cả bài

| Bước | Bài toán 1 (mục tiêu chệch lên) | Bài toán 2 (học trực tiếp chính sách) |
|---|---|---|
| 1. Bài toán | L09-1-12, ngay sau Nội dung ✓ | L09-1-12 ✓ |
| 2. Ví dụ | L09-1-05, L09-1-06 ✓ | L09-1-08, L09-1-09 ✓ |
| 3. Ứng dụng có nguồn | L09-1-07; nguồn van Hasselt và cộng sự 2016 ở L09-5-06 ✓ | L09-1-10 ✓; **L09-5-06 thiếu Silver và cộng sự 2016** |
| 4. Tính chất | L09-2-01 → L09-2-06 ✓ | L09-3-01 → L09-3-13 ✓ |
| 5. Ý tưởng kèm cập nhật tính tay | L09-2-07, L09-2-08 ✓ | L09-4-01, L09-4-02 ✓ |
| 6. Listing | L09-2-10, L09-2-10b ✓ | L09-4-03 ✓ |
| 7. Chạy tay hiện dần | L09-2-11, L09-2-12 ✓ | L09-4-04 ✓ |
| 8. Cài đặt | L09-2-13 ✓ | L09-4-05 ✓ |
| 9. Đánh giá | L09-2-14, L09-2-09 ✓. Ý "không hội tụ (bộ ba bất ổn)" của DQN kép chỉ có ở L09-2-18, sau cải tiến (lệch nhỏ). | L09-4-06 → L09-4-09 ✓ |
| 10. Cải tiến | Q-learning kép, L09-2-15 → L09-2-18, vòng rút gọn ✓ | Thuộc Bài 10 (đúng ranh giới). Giới hạn mở chỉ được nêu ở L09-5-06. |
| Câu hỏi, bài tập | L09-2-19, L09-2-20 ✓ | L09-3-14, L09-3-15, L09-4-10, L09-4-11; bài tổng hợp có lời giải ở L09-4-12, L09-4-13 ✓ |

Khung khái niệm "chính sách tham số hóa" đủ các bước: định nghĩa (L09-3-01), ví dụ softmax (L09-3-02, có "trường hợp riêng"), phi ví dụ ε-tham lam (L09-3-03), tính chất (L09-3-04), liên hệ thực tế (L09-1-10). Mục tiêu DQN là trường hợp riêng $\theta^-=\theta$ được nêu ở L09-2-09 ✓.

Hai lệch trình tự **lộ ra trong Mạch 5** được tính vào "Mạch dẫn dắt":
- Giới hạn mở → đường cơ sở nằm ở trang Tài liệu tham khảo (L09-5-06), sau bài tập về nhà. Bảng phương pháp và sơ đồ neo không chỉ tới nó.
- Sơ đồ neo (L09-5-03) có ô "vẫn chọn bằng cực đại" ở cuối nhánh 1 nhưng không nối sang bài toán 2. Hình không cho thấy vì sao bài toán 2 tiếp nối bài toán 1.

Bố cục mạch (bài toán 1 dồn cả cải tiến vào Mạch 2; bài toán 2 chia thành Mạch 3 và Mạch 4) vẫn lệch mẫu. Deck đang ở đúng trần 72 trang (13 + 22 + 16 + 14 + 7), nên muốn tách thêm mạch thì phải thêm trang tiêu đề. Xem Câu hỏi cho tác giả.

---

## Nhận xét và đề xuất theo trang

*Deck đang ở trần 72 trang, nên mọi đề xuất dưới đây sửa tại chỗ, không thêm trang.*

### L09-5-00: trang tiêu đề mạch
- Có 5 cụm, nêu kiến thức nắm được, không có câu luận điểm ✓.
- **Sửa cụm DQN kép** (lỗi mới, tiêu chí Ý đồ của mạch). Thay bằng: "DQN kép: mạng trực tuyến chọn, mạng mục tiêu đánh giá; bản sao trễ nên chỉ giảm chệch lên". Cách viết này giữ đủ hai vai và lý do, bỏ được phần chêm "một bản sao trễ" đang cắt đôi cụm "mạng mục tiêu … đánh giá".
- Góp ý nhỏ: "gradient chính sách là kỳ vọng trên lượt" nên viết đúng như Mạch 3: "gradient của lợi tức kỳ vọng là kỳ vọng trên một lượt".

### L09-5-01: "Tổng kết các kết quả"
1. **Cột Kết quả đang ghi tên, chưa ghi kết quả** (Liên kết ví dụ–toán). Đổi thành mệnh đề ngắn: "cực đại chệch lên", "ước lượng kép không chệch lên", "DQN kép không vượt DQN", "gradient là kỳ vọng trên lượt", "REINFORCE không chệch". Riêng hàng DQN kép, cụm "không vượt DQN" cho biết luôn vế phải của bất đẳng thức là gì.
2. **Hàng DQN kép:**
   - đổi "cùng $\theta^-$" thành "hai mục tiêu dùng cùng $\theta^-$";
   - viết vế phải là $\max_{a'}Q_{\theta^-}(O',a')$ như L09-2-09, cho cùng ký hiệu với $\arg\max_{a'}$ ở L09-5-02;
   - thêm vào ô giả thiết cụm "trường hợp riêng $\theta^-=\theta$: bằng nhau". Đây là yêu cầu "trường hợp riêng" của tác giả, hiện chưa có ở Tổng kết.
3. **Thêm hàng "kỳ vọng hàm điểm bằng không"** (Cân bằng trực giác–chứng minh):
   - giả thiết: "$c$ không phụ thuộc hành động";
   - công thức: $\mathbb E[c\,\psi_\theta(s,A)]=0$.

   Hàng này là lý do bỏ được phần thưởng quá khứ (câu hỏi 2) và là lý do đường cơ sở giữ tính không chệch (L09-5-06). Nó nối được ba trang.
4. **Hàng REINFORCE:** ghi "như định lý; lượt do $\pi_\theta$ hiện tại sinh, $\theta$ cố định trong lượt".
5. **Đổi chỗ để bù âm tiết.**
   - Rút hàng định lý về "$\mu_0$, $p$ không chứa $\theta$; Markov; softmax tuyến tính hoặc Gaussian $\sigma$ cố định; đặc trưng, thưởng, lượt bị chặn", bớt được khoảng 6 âm tiết.
   - Chuyển "$\psi_t$: hàm điểm" từ L09-5-02 lên đây thành dòng "Ký hiệu: $G_t$ lợi tức từ bước $t$; $\psi_t$ hàm điểm; $J$ lợi tức kỳ vọng."
   - Đếm tay, trang hiện có khoảng 85–90 âm tiết, sát hoặc vượt trần 80. Cần kiểm bằng `deck_lint.py` trước khi thêm. Nếu vượt, ưu tiên mục 3 hơn dòng Ký hiệu.

### L09-5-02: "So sánh ba thuật toán của bài"
1. **Cột Giới hạn chưa mở cải tiến kế tiếp** (Bảng phương pháp và giới hạn). Viết cột theo đúng chuỗi của sơ đồ neo:
   - DQN kép: "bản sao trễ, còn có thể chệch lên → Q-learning kép (bảng học riêng)";
   - Q-learning kép: "có thể chệch xuống; vẫn chọn hành động bằng cực đại → bài toán 2";
   - REINFORCE: "phương sai lớn → đường cơ sở". Ô này chỉ gọi tên, đúng ranh giới Bài 10.

   Viết "chọn hành động" ở ô Q-learning kép cũng gỡ được chỗ mơ hồ "hành động vẫn chọn bằng cực đại" của ô DQN kép hiện nay.
2. **Cột Bảo đảm:**
   - DQN kép thêm "; không bảo đảm hội tụ", đúng giả thiết của ghi chú;
   - REINFORCE thêm "(bước học Robbins–Monro)";
   - Q-learning kép đổi "dạng bảng" thành "dạng bảng, Robbins–Monro".
3. **Bù âm tiết:** bỏ "$\psi_t$: hàm điểm" ở đây (đã chuyển lên L09-5-01), đổi "bước gradient về" thành "hồi quy về". Trang đang khoảng 80 âm tiết, cần kiểm bằng `deck_lint.py`.
4. Góp ý nhỏ: thêm cụm "lợi tức thực, không bootstrap" vào ô quy tắc của REINFORCE, để đối lập với DQN kép đúng như câu (d) của L09-4-13.

### L09-5-03: "Tổng kết: vấn đề trung tâm"
1. **Câu thứ ba** (Trả lời câu hỏi trung tâm, Ý đồ của mạch). "Chính sách khả vi đổi liên tục" chưa nói cái gì đổi liên tục. Đề xuất: "Xác suất của $\pi_\theta$, và do đó $J$, đổi liên tục theo $\theta$; REINFORCE trên lượt của $\pi_\theta$ hiện tại không chệch." Câu mới dài hơn khoảng 3 âm tiết. Trang đang khoảng 77 âm tiết, nên bù bằng cách rút câu 2 thành "DQN kép đánh giá bằng bản sao trễ nên chỉ không vượt mục tiêu DQN".
2. **Sơ đồ neo** (Mạch dẫn dắt). Giữ bố cục hiện tại, thêm bốn chi tiết, mỗi nhãn tối đa 5 âm tiết để không bị tính vào số đếm:
   - **Nối hai nhánh:** vẽ mũi tên nét đứt từ ô "giới hạn mở: vẫn chọn bằng cực đại" chéo xuống ô "bài toán 2". Đây là lý do bài toán 2 tiếp nối bài toán 1.
   - **Nhãn cạnh dưới:** đổi "khi chọn" thành "khi chọn hành động". Chữ "chọn" ở nhánh trên đã dùng cho "mạng trực tuyến chọn $a^*$", nên nhãn hiện tại dễ gây lẫn.
   - **Dòng phụ nhỏ dưới các ô**, mang điều kiện của từng kết quả:
     - "ước lượng kép": "nếu độc lập";
     - "DQN kép": "$\theta^-$ trễ: chỉ giảm";
     - "Q-learning kép": "bảng học riêng";
     - "chính sách tham số hóa": "softmax: trường hợp riêng";
     - "REINFORCE": "lượt của $\pi_\theta$ hiện tại".
   - **Ô "phương sai lớn":** thêm dòng "→ đường cơ sở".
3. Góp ý nhỏ: đưa trang này lên ngay sau L09-5-00, để sinh viên có bản đồ trước khi đọc hai bảng.

### L09-5-04: "Tổng kết: câu hỏi tự kiểm tra"
- **Điểm tốt:** câu 1 kiểm giả thiết độc lập, câu 2 kiểm vì sao bỏ được lợi tức quá khứ, câu 4 kiểm phân biệt hành động rời rạc với liên tục (arg max trên tập hữu hạn).
- **Câu 3 trả lời được bằng cách nhìn sơ đồ** ở trang ngay trước, nên chỉ là câu nhắc lại. Trong khi đó, giả thiết "lượt do $\pi_\theta$ hiện tại sinh", một trong ba giả thiết tác giả nhấn mạnh, chưa câu nào kiểm. Đề xuất thay câu 3 bằng: "Chạy REINFORCE trên các lượt cũ lấy từ bộ nhớ phát lại như DQN kép: ước lượng còn không chệch không, giả thiết nào bị vi phạm?" Câu này nối với cột Dữ liệu dùng ở L09-5-02 và với L09-4-08.
- **Câu 4:** bỏ chữ "với chính sách Gaussian" để khỏi gợi ý sẵn: "Hành động là góc lái liên tục: phương pháp nào của bài dùng được, vì sao?"
- Góp ý nhỏ: ghi "(khái niệm)" hoặc "(vận dụng)" ở cuối mỗi câu.

### L09-5-05: "Bài tập về nhà"
- Rõ ràng, không cần sửa.

### L09-5-06: "Tài liệu tham khảo"
1. **Thêm** "Silver và cộng sự (2016). *Nature* 529, 484–489." Đây là nguồn gốc của ứng dụng AlphaGo ở L09-1-10; §16.6 của Sutton và Barto chỉ là nguồn thứ cấp.
2. Câu về đường cơ sở nay đủ nghĩa ✓. Nên nối nó với kết quả đã học bằng cụm "…mà vẫn không chệch, vì kỳ vọng hàm điểm bằng không". Cụm này chỉ dùng lại mệnh đề đã chứng minh ở L09-3-08.

---

## Câu hỏi cho tác giả

1. **Bố cục mạch của Bài 09.** Bài toán 1 dồn cả cải tiến vào Mạch 2; bài toán 2 chia thành Mạch 3 và Mạch 4. Đây có phải ngoại lệ đã duyệt so với NT-RL-14 không? Deck đang ở đúng 72 trang, nên tách thêm mạch sẽ thêm trang tiêu đề và vượt trần. Điểm này tôi không trừ.
2. **Trần âm tiết của L09-5-01.** Đếm tay, trang có khoảng 85–90 âm tiết, tính cả hàng tiêu đề bảng. Nếu `deck_lint.py` cũng đếm như vậy, thì hàng "kỳ vọng hàm điểm bằng không" và dòng Ký hiệu chỉ thêm được khi rút mạnh cột giả thiết của định lý, có thể xuống dưới mức "giả thiết đúng như ghi chú". Tác giả ưu tiên đầy đủ giả thiết hay ưu tiên hàng bổ đề? Phần trừ điểm "Cân bằng trực giác–chứng minh" do thiếu bổ đề này chỉ giữ nếu thêm được mà không vượt trần.
3. **Ranh giới với Bài 10.** Câu ở L09-5-06 giải thích đường cơ sở ("một số không phụ thuộc hành động … mà vẫn không chệch") và mở đầu bằng "Bài sau". Như vậy đã quá phạm vi "chỉ gọi tên" chưa, và "Bài sau" có tính là nêu bài sau không? Tôi không trừ điểm vì điểm này.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: từ L09-5-03 kể lại được câu hỏi, hai nhánh và điều kiện, nhưng vẫn phải dựa vào mạch trước để hiểu vì sao đổi hành động đột ngột là có hại và vì sao Q-learning kép là cải tiến (L09-5-02, L09-5-03); dòng khóa DQN kép ở L09-5-00 khó đọc. |
| Trả lời câu hỏi trung tâm | 8,5 | Giữa mốc 8 và 9: ba câu kết luận nay đủ nghĩa và có điều kiện, nhưng câu thứ ba ("đổi liên tục") chưa nói đại lượng nào đổi và chưa nối với việc sửa lỗi $J$ rơi đột ngột. |
| Mạch dẫn dắt | 8 | Mốc 8: sơ đồ neo đã có khâu cải tiến và trình tự các mạch trước đã sửa, nhưng sơ đồ không nối "vẫn chọn bằng cực đại" sang bài toán 2, và giới hạn mở → đường cơ sở vẫn nằm ở trang Tài liệu tham khảo. |
| Bảng phương pháp và giới hạn | 8 | Mốc 8: bảng đã đủ cột Bảo đảm và có $a^*$, nhưng cột Giới hạn chưa chỉ tới cải tiến kế tiếp nào, và thiếu "không bảo đảm hội tụ" cho DQN kép cùng điều kiện Robbins–Monro cho REINFORCE. |
| Liên kết ví dụ–toán | 8 | Mốc 8: $a^*$, $\widehat g$, $\psi_t$ đã có nghĩa trên trang, còn vế phải của bất đẳng thức DQN kép, cụm "cùng $\theta^-$", và các ký hiệu $J$, $G_t$, $O'$ chưa được nhắc (L09-5-01). |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa mốc 7 và 8: có "tách chọn khỏi đánh giá" làm trực giác cho ước lượng kép, nhưng "cực đại chệch lên" và "định lý gradient" chưa có lý do nào trên trang, còn bổ đề kỳ vọng hàm điểm bằng không thì vắng. |
| Câu hỏi tự kiểm tra | 8,5 | Giữa mốc 8 và 9: đã có câu khái niệm và câu vận dụng (góc lái), nhưng câu 3 trả lời được bằng cách nhìn sơ đồ ở trang trước, và chưa câu nào kiểm giả thiết "lượt do $\pi_\theta$ hiện tại sinh". |
