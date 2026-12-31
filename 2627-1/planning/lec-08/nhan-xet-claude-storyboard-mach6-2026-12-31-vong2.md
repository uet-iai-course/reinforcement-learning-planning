# Nhận xét của Claude CLI (thay Codex): storyboard mạch 6 "Tổng kết", Bài 08 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-08/storyboard.md` tại `4813a34` cộng thay đổi chưa commit; 8 trang (L08-6-00, L08-6-06, L08-6-02, L08-6-01, L08-6-03, L07-6-04, L08-6-04, L08-6-05).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-codex-storyboard-mach6-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,0; Trả lời câu hỏi trung tâm 8,0; Mạch dẫn dắt 7,5; Bảng phương pháp và giới hạn 7,0; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 7,0; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,29).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem storyboard của mạch 6 "Tổng kết", Bài 08: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

Hãy phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14) cho bài này theo mười bước, theo các yêu cầu dưới đây.

Mạch mở đầu nêu:
- giới hạn mà Bài 07 để lại: hàm tuyến tính trên đặc trưng do người thiết kế chọn trước không đủ khi quan sát lớn (ảnh, nhiều biến); với hàm phi tuyến, bộ ba bất ổn (xấp xỉ hàm, bootstrap, dữ liệu khác chính sách) vẫn còn;
- bài toán: điều khiển từ quan sát lớn, học giá trị hành động bằng một mạng nơ-ron $Q_\theta(o,a)$;
- ví dụ chung là xe đua (Mát, Nóng, Quá nhiệt; chậm, nhanh), $\gamma=\tfrac12$, $\alpha=\tfrac14$, quan sát là mức nóng, chạy tay bằng mạng không tầng ẩn (trùng Q-learning bán gradient tuyến tính của Bài 07);
- ứng dụng thực tế có nguồn (Atari, Mnih và cộng sự 2015).

Phần lõi:
- **Cách làm thô:** Q-learning trực tuyến với mạng đi vòng rút gọn, rồi hai tính chất được đo bằng số trên ví dụ: các mẫu liền nhau tương quan, và mục tiêu di động khi cùng một tham số vừa dự đoán vừa tạo mục tiêu.
- **Thuật toán chính:** DQN (bộ nhớ phát lại, lô rút đều, mạng mục tiêu đồng bộ mỗi $C$ bước) đi vòng đầy đủ các bước 5–8: ý tưởng với một cập nhật tính tay → listing → chạy tay hiện dần → cài đặt → đánh giá. Phần đánh giá gồm phép thử loại bỏ thành phần, và giới hạn: mạng mục tiêu không cứu phản ví dụ hai trạng thái.
- **Hai cải tiến** đi vòng rút gọn: bộ tối ưu thích nghi (RMSProp, Adam) và tiền xử lý quan sát ảnh (chồng khung). Mỗi cải tiến nêu giới hạn bằng một con số → ý tưởng → chỗ thay đổi → chạy tay trên cùng dữ liệu → kết quả.

Mỗi mạch nội dung có một "Câu hỏi:". Bài tập tổng hợp có "Lời giải:" và đặt ở cuối mạch nội dung cuối.

Yêu cầu chung của tác giả:
- bìa không có câu luận điểm;
- dòng khóa của trang tiêu đề mạch nêu kiến thức thu được sau mạch;
- mỗi khái niệm mới đi theo khung: định nghĩa → ví dụ → phi ví dụ (vi phạm đúng một thuộc tính của định nghĩa) → tính chất → liên hệ thực tế;
- nói rõ quan hệ tổng quát–riêng, dùng chữ "trường hợp riêng": Q-learning bán gradient tuyến tính là trường hợp riêng của mạng Q không tầng ẩn; DQN với bộ nhớ dung lượng 1, lô một mẫu, $C=1$ trở về Q-learning trực tuyến;
- mọi câu trên mặt trang đủ nghĩa và có bối cảnh, không có cụm cụt;
- không có mã nội bộ hay huy hiệu số;
- mọi tên được giải thích ở lần dùng đầu.

Ranh giới:
- Với Bài 06–07: chỉ nhắc lại Q-learning, bán gradient, đặc trưng cặp, bộ ba bất ổn; không định nghĩa lại.
- Với Bài 09: DQN kép, dueling, phát lại ưu tiên thuộc Bài 09; Bài 08 chỉ nêu chệch dương của phép cực đại như một giới hạn mở.
- Giả thiết phải đúng như ghi chú: DQN không có bảo đảm hội tụ tổng quát; bộ nhớ phát lại không tạo dữ liệu độc lập cùng phân phối; mạng mục tiêu chỉ giữ mục tiêu cố định trong một chu kỳ; số liệu Atari là điểm kiểm định cao nhất theo đúng điều kiện của Mnih và cộng sự (2015).

Chỗ nào lệch trình tự thì nêu như một điểm trừ của "Mạch dẫn dắt".

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mục "Mặt trang" và hình dự kiến, và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mục "Mặt trang" và hình dự kiến.
Chỗ nào mục "Mặt trang" và hình dự kiến không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Phần chung của storyboard (câu hỏi trung tâm, bảng mạch, danh sách trang) ở `storyboard-chung.md`. Nội dung nguồn là ghi chú bài giảng, tệp `ghi-chu.md`.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L08-6-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Trả lời câu hỏi trung tâm; Mạch dẫn dắt; Bảng phương pháp và giới hạn; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Câu hỏi tự kiểm tra. "Ý đồ của mạch" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mục "Mặt trang" và hình dự kiến. "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.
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
# Nhận xét storyboard mạch 6 "Tổng kết", Bài 08 (bản đã sửa theo nhận xét lần trước)

Phạm vi chấm gồm bảy trang `L08-6-00`–`L08-6-06`. Trình tự toàn bài được kiểm theo `storyboard-chung.md` (§1.5, §1.10, bản đồ mạch). Mục 1 chỉ dựa trên "Mặt trang" và hình dự kiến; `ghi-chu.md` chỉ được dùng từ mục 2 trở đi để đối chiếu.

Bản sửa đã đổi chỗ hai trang: `L08-6-01` giờ là "bốn phương pháp" (hình neo và bảng), `L08-6-02` là "kết quả chính".

---

## 1. Kể lại như sinh viên

### 1.1. Ý đồ của phần này

Khi quan sát quá lớn, như ảnh, đặc trưng chọn tay không đủ, nên bài học giá trị hành động bằng mạng nơ-ron. Mạch này nhìn lại cả bài. Q-learning trực tuyến với mạng gặp hai nguồn bất ổn. DQN xử lý chúng bằng việc rút đều từ bộ nhớ và bằng mạng mục tiêu. Sau đó, bộ tối ưu thích nghi sửa "một bước học chung", còn tiền xử lý sửa "một khung thiếu vận tốc". Mạch kết thúc bằng việc tách điều đã chứng minh (mẫu cũ dùng được khi đủ giả thiết, mạng mục tiêu không ngăn phân kỳ) khỏi điều chỉ có thực nghiệm Atari ủng hộ.

- Vì sao mẫu liền nhau và mục tiêu di động làm việc học bất ổn: **không rút ra được từ trang chiếu** (`L08-6-01`; bảng và hình chỉ gọi tên hai hiện tượng).
- Bài còn để ngỏ giới hạn nào: em chỉ thấy "không bảo đảm hội tụ". Dòng "Lưu ý:" về độ chệch dương ở `L08-6-06` xuất hiện tách khỏi chuỗi neo, và em không biết "chệch" của cái gì: **không rút ra được từ trang chiếu** (`L08-6-01`, `L08-6-06`).

### 1.2. Các phương pháp

**Q-learning trực tuyến với mạng** (`L08-6-01`, `L08-6-02`)
- *Ý tưởng:* sửa mạng ngay bằng chuyển vừa thu.
- *Cách làm:* thu một chuyển, tính mục tiêu, làm một bước gradient trên mẫu đó. Mục tiêu được dừng gradient, nên bước này là bán gradient.
- *Vì sao giải được bài toán:* mạng học trực tiếp từ quan sát, không cần chọn đặc trưng trước.
- *Khác trước:* khi không có tầng ẩn thì "cho lại Bài 07".
- Mục tiêu được tính bằng tham số nào, và vì sao vì thế mà nó "di động": **không rút ra được từ trang chiếu** (`L08-6-01`; bảng không có cột quy tắc cập nhật). Ô "Bảo đảm: không tầng ẩn: cho lại Bài 07" làm em tưởng phương pháp này thừa hưởng một bảo đảm của Bài 07.

**DQN** (`L08-6-01`–`L08-6-03`)
- *Ý tưởng:* trộn mẫu cũ với mẫu mới, và giữ mục tiêu đứng yên một thời gian.
- *Cách làm:* lưu chuyển vào bộ nhớ, rút đều một lô, cập nhật mạng. "Giữa hai lần đồng bộ, nhãn của cùng một mẫu không đổi."
- *Vì sao giải được:* rút đều giảm việc học liền các chuyển kề nhau; nhãn đứng yên thì mục tiêu không còn chạy theo dự đoán.
- *Khác trước:* dùng lô từ bộ nhớ thay chuyển vừa thu.
- Còn thiếu, **không rút ra được từ trang chiếu** (`L08-6-01`, `L08-6-03`):
  - "đồng bộ" là chép cái gì sang cái gì, và bao lâu một lần ($C$ không có trên mạch);
  - mục tiêu được tính bằng mạng mục tiêu: $\theta^-$ chỉ hiện trong một ô giả thiết ở `L08-6-02`;
  - $\mathcal D$ là gì.

**RMSProp, Adam** (`L08-6-01`)
- Em biết chúng "chỉ đổi bước", và giới hạn trước đó là "một bước học chung".
- Đổi bước theo cách nào (riêng từng tọa độ, chia cho độ lớn gradient), và hai bộ tối ưu khác nhau ở đâu: **không rút ra được từ trang chiếu** (`L08-6-01`).
- Bảng ghi giới hạn của hàng này là "bộ ba bất ổn còn nguyên", còn hình ghi "một khung thiếu vận tốc". Hai chỗ nói hai điều khác nhau.

**Tiền xử lý: chồng khung, cắt thưởng** (`L08-6-01`)
- *Ý tưởng:* bốn khung chồng cho thông tin vận tốc mà một khung không có.
- Vì sao phải cắt thưởng, và thao tác nào "đổi bài toán": **không rút ra được từ trang chiếu** (`L08-6-01`).

**Kết quả "mạng mục tiêu không ngăn phân kỳ"** (`L08-6-02`)
- Em đọc được kết luận và các giả thiết.
- Vì sao giữ nhãn đứng yên vẫn để tham số tăng không chặn: **không rút ra được từ trang chiếu** (`L08-6-02`; trang không còn hệ số chu kỳ và không có câu cơ chế nào thay vào).

### 1.3. Các công thức trên mặt trang

- **$\mathbb E[y_i\mid o,a]$ không phụ thuộc hành vi** (`L08-6-02`). Em đọc được: trung bình của mục tiêu, khi đã biết quan sát và hành động, không đổi theo việc ai đã ghi mẫu. Đây là cách viết đúng hơn bản trước. Còn thiếu, **không rút ra được từ trang chiếu**:
  - chỉ số $i$ là mẫu rút từ bộ nhớ;
  - $p$ là động lực (chữ "động lực $p$" chỉ xuất hiện ở trang sau, `L08-6-04`);
  - "phần tiếp nối" gồm những gì;
  - "$A_i$ chọn từ lịch sử" nghĩa là hành động được chọn trước khi biết kết quả;
  - $\theta^-$ là tham số của mạng mục tiêu.
- **$x$ cố định; $x(o)=e_o$** (`L08-6-02`). $x$ là đặc trưng và $e_o$ là vector chỉ thị, nên tích chỉ lấy ra một ô của bảng: **không rút ra được từ trang chiếu**.
- **$N=\lvert B\rvert=N_{\mathrm{start}}=F=C=1$** (`L08-6-02`). Em chỉ đoán được $\lvert B\rvert$ là cỡ lô. $N$, $N_{\mathrm{start}}$, $F$, $C$ là gì, và mỗi điều kiện làm DQN thu về cập nhật trực tuyến ra sao: **không rút ra được từ trang chiếu**.
- **$w_0\ne0$, $\gamma>\tfrac12$, $0<\alpha<1$** (`L08-6-02`). $\gamma$ và $\alpha$ em biết từ trước. $w$ là gì, và vì sao ngưỡng của $\gamma$ là $\tfrac12$ (nhãn $2\gamma w^-$ lớn hơn chính $w$): **không rút ra được từ trang chiếu**.

---

## 2. Các đề xuất lần trước đã được thực hiện đến đâu

| Đề xuất lần trước | Trạng thái | Nhận xét |
|---|---|---|
| Đổi dòng khóa `L08-6-00` thành kiến thức thu được | **Làm đủ** | Ba cụm đúng nghĩa là kiến thức thu được. Còn thiếu cụm cho chuỗi trường hợp riêng và cho hai cải tiến (mục 3). |
| Sửa "mẫu cũ cho cùng mục tiêu" thành phát biểu kỳ vọng, tách bốn giả thiết | **Làm tốt** | Hàng 3 của `L08-6-02` đúng như Mệnh đề 08.9. Chưa nêu rằng với mẫu ghi trước lần đồng bộ gần nhất, kết quả chỉ là xấp xỉ (ghi chú §3.1). |
| Phân kỳ: thêm sơ đồ một chu kỳ, thêm $w_0\ne0$ | **Làm một nửa** | Đã thêm $w_0\ne0$ và bỏ $\kappa_C$. Không có sơ đồ chu kỳ và không có câu cơ chế, nên trang mất luôn lý do. |
| Tách hai quan hệ trường hợp riêng, dùng hình tập lồng nhau và chữ "trường hợp riêng" | **Chưa làm** | Hàng 1 vẫn ghi "… là mạng Q không tầng ẩn". Hàng 4 vẫn chỉ là chuỗi ký hiệu. |
| Đưa số ký hiệu nội dòng về ≤ 4 | **Chưa làm** | `L08-6-02` còn 13 cụm KaTeX nội dòng. |
| Thêm cột "Bảo đảm" | **Làm, nhưng bỏ mất cột khác** | Bảng có thêm "Bảo đảm" nhưng mất "Quy tắc cập nhật". TB32 đòi đủ bốn cột, nên bảng vẫn thiếu một cột. |
| Viết lại giới hạn từng hàng để mở cải tiến kế tiếp | **Chỉ làm trong hình** | Lời mô tả hình có "một bước học chung", "một khung thiếu vận tốc". Bảng vẫn ghi "không bảo đảm hội tụ", "bộ ba bất ổn còn nguyên", nên hình và bảng mâu thuẫn. |
| Vẽ lại hình neo: lý do trên mũi tên, hình nhỏ cho hai cơ chế | **Làm một phần** | Có 3 nhãn cho 5 khối. Thiếu nhãn "cần học đặc trưng". Không nối nguồn bất ổn nào với cơ chế nào. Không có hình nhỏ. |
| Phân biệt RMSProp với Adam | **Chưa làm** | |
| `L08-6-03`: bốn chỗ sửa | **Làm 3 trên 4** | Đã giới hạn ở tầng ẩn, đã ghi "cùng một mẫu", đã ghi "không bảo đảm hội tụ", đã bỏ "49 trò". Điều kiện Markov bị xóa thay vì được nêu đúng, nên câu trả lời mất một điều kiện. |
| `L08-6-04`: bỏ số, thêm câu vận dụng | **Làm phần lớn** | Đã bỏ số. Câu 2 (động lực $p$ đổi) là câu vận dụng tốt. Câu 3 lặp phương án A của câu hỏi ở `L08-5-06`. Thiếu dòng mở "Câu hỏi:" mà mục Lý do của chính trang này yêu cầu. |
| `L08-6-06`: thay "Bài tiếp theo: …" bằng một giới hạn mở | **Làm** | Chưa giải thích "độ chệch dương" ở lần dùng đầu. |
| `L08-5-04`: chạy tay cả chồng khung | **Làm** | §1.5 ghi "chồng khung dịch một ô, `clip_reward` trên lượt 1". |
| `L08-3-15`–`L08-3-19`: nêu chệch–phương sai | **Chưa thấy** | Bản đồ chưa đổi. |
| Câu hỏi về sáu dòng mục tiêu | **Đã giải quyết** | §1.3 giữ năm dòng. |

**Lỗi mới do đổi chỗ hai trang.** Siêu dữ liệu chưa được đồng bộ theo thứ tự mới:
- `L08-6-00` vẫn ghi "Liên kết: → kết quả chính" và "hình neo chuyển sang `L08-6-02`".
- `L08-6-01` ghi "→ bốn phương pháp", tức là trỏ về chính nó.
- Mục "Lý do" và "Quyết định" của `L08-6-02` mô tả bảng phương pháp và hình neo, tức là nội dung của `L08-6-01`. Trong đó còn có câu "bảng `Phương pháp | Quy tắc cập nhật | …`", trái với bảng hiện có.
- `L08-6-03` ghi "← bốn phương pháp".
- `storyboard-chung.md` §1.11 vẫn đặt `anchor-chain-l6.svg` ở `L08-6-02`.
- Dòng thời lượng vẫn kể "kết quả chính" trước "bốn phương pháp".

Thứ tự mới (sơ đồ neo trước, kết quả có giả thiết sau) hợp lý hơn. Chỉ cần đồng bộ lại các chỗ trên để người dựng trang không đặt nhầm hình.

---

## 3. Góp ý từng trang

### `L08-6-00` Tổng kết

**Tiêu chí: Ý đồ của mạch** (trừ nhẹ). Ba cụm khóa không phủ hai phần chiếm nhiều chỗ của mạch: chuỗi trường hợp riêng và việc hai cải tiến làm được, không làm được. Đề xuất thêm hai cụm (tổng cộng 5, trong trần NT-RL-18):
- "chuỗi trường hợp riêng từ bảng Q đến DQN"
- "việc bộ tối ưu và chồng khung làm và không làm"

### `L08-6-01` Tổng kết: bốn phương pháp

**Tiêu chí: Bảng phương pháp và giới hạn; Mạch dẫn dắt.**

1. **Thiếu cột "Quy tắc cập nhật"** (TB32). Sinh viên không thấy nguyên nhân của "mục tiêu di động": cùng một tham số vừa dự đoán vừa tạo mục tiêu.
2. **Giới hạn trong bảng không mở cải tiến kế tiếp**, và mâu thuẫn với hình. Hàng DQN ghi "không bảo đảm hội tụ", nên sinh viên tưởng RMSProp được đưa vào để sửa hội tụ.
3. **Ô "Bảo đảm" của hàng Q-learning trực tuyến dễ gây hiểu sai.** Q-learning bán gradient tuyến tính của Bài 07 không có bảo đảm; Mệnh đề 07.28 cho phân kỳ. Ô này còn đặt "Bài 07" ngoài câu "trường hợp riêng", trái quy ước của §0 trong `storyboard-chung.md`.
4. $\mathcal D$ chưa được gọi tên. Hàng "tiền xử lý" ghi "đổi bài toán" mà không nói thao tác nào đổi.

**Bảng đề xuất** (mỗi ô một cụm ngắn; ô "Giới hạn" viết trùng chữ với nhãn mũi tên của hình):

| Phương pháp | Cập nhật | Dữ liệu | Bảo đảm | Giới hạn |
|---|---|---|---|---|
| Q-learning trực tuyến | mục tiêu tính bằng chính $\theta$ | chuyển vừa thu | không | mục tiêu di động; mẫu liền nhau |
| DQN | mục tiêu tính bằng $\theta^-$ | lô rút đều từ bộ nhớ | mẫu cũ dùng được, có giả thiết | một bước học chung |
| DQN với RMSProp, Adam | bước riêng từng tọa độ | như trên | không thêm | một khung thiếu vận tốc |
| DQN với tiền xử lý | như trên | bốn khung chồng, thưởng cắt | không | cắt thưởng đổi bài toán |

Bảng có hai ký hiệu nội dòng. Theo cách đếm của §1.3, bảng đề xuất tốn hơn bảng hiện tại khoảng 5–8 âm tiết, tức khoảng 81–84. Muốn vừa trần 80 thì ghi "như trên" thay mọi chỗ "như DQN" và rút "mẫu cũ dùng được, có giả thiết" thành "mẫu cũ dùng được". Cần đo lại bằng `deck_lint.py`.

**Hình đề xuất** cho `anchor-chain-l6.svg` (mọi nhãn ≤ 5 âm tiết, trừ một nhãn ghi rõ dưới đây):
- Năm khối từ trái sang phải: "Quan sát lớn", "Q-learning trực tuyến", "DQN", "Bộ tối ưu thích nghi", "Tiền xử lý ảnh".
- Khối DQN chia làm hai ô xếp chồng: "bộ nhớ phát lại" và "mạng mục tiêu".
- Mũi tên nét đứt, nhãn trên mũi tên:
  - "Quan sát lớn" → "Q-learning trực tuyến": "cần học đặc trưng".
  - Từ "Q-learning trực tuyến" ra hai mũi tên mang hai thẻ đỏ: "mẫu liền nhau" chỉ vào ô "bộ nhớ phát lại", "mục tiêu di động" chỉ vào ô "mạng mục tiêu". Đây là hình cho cụm khóa "hai nguồn bất ổn và cách DQN xử lý".
  - "DQN" → "Bộ tối ưu thích nghi": "một bước học chung".
  - "Bộ tối ưu thích nghi" → "Tiền xử lý ảnh": "một khung thiếu vận tốc".
  - Sau khối cuối, một mũi tên hở không có khối đích: "cực đại chệch lên". Đây là giới hạn mở, không nêu tên bài sau.
- Một dải xám dưới cả năm khối: "bộ ba bất ổn còn nguyên". Nhãn này 6 âm tiết nên được tính vào số đếm.
- Mỗi mũi tên hiện dần (fragment) cùng hàng bảng tương ứng.

### `L08-6-02` Tổng kết: kết quả chính

**Tiêu chí: Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Mạch dẫn dắt.**

1. Trang có 13 ký hiệu nội dòng, trần là 4. Trang đã ở trần 80 âm tiết, nên không thể vừa giải nghĩa ký hiệu vừa giữ năm hàng.
2. Hàng 1 không dùng chữ "trường hợp riêng" (yêu cầu tác giả).
3. Hai kết quả chính, Mệnh đề 08.9 và 08.16, chỉ có giả thiết, không có lý do. Trang đã bỏ $\kappa_C$ mà không thay bằng một câu cơ chế.

**Đề xuất**: chuyển ba quan hệ trường hợp riêng (hàng 1, 2, 4) sang hình, giữ bảng hai hàng có thêm cột lý do.

- **Hình `special-cases-l6.svg`**, hai chuỗi ô lồng nhau, ô trong là trường hợp riêng của ô ngoài; nhãn trên biên ô là điều kiện:
  - *Lớp hàm:* "bảng Q" ⊂ "hàm tuyến tính" ⊂ "mạng Q". Nhãn biên: "đặc trưng chỉ thị", "không tầng ẩn".
  - *Thuật toán:* "Q-learning bán gradient của Bài 07" ⊂ "Q-learning trực tuyến" ⊂ "DQN". Nhãn biên: "không tầng ẩn, lô một mẫu" (6 âm tiết, được tính), rồi "bộ nhớ một ô", "đồng bộ mỗi bước".
  - Một nhãn chung: "trường hợp riêng".
- **Bảng:**

| Kết quả | Giả thiết không được bỏ | Lý do |
|---|---|---|
| kỳ vọng mục tiêu của mẫu cũ không phụ thuộc hành vi đã ghi mẫu | quan sát Markov, động lực không đổi; hành động chọn trước khi thấy kết quả; rút đều; $\theta^-$ không phụ thuộc kết quả của mẫu | hành động đã làm là đối số; bước kế lấy cực đại, không lấy từ hành vi |
| mạng mục tiêu không ngăn phân kỳ | mảnh hai trạng thái, $\gamma>\tfrac12$, $w_0\ne0$ | mỗi chu kỳ nhân $w$ với một hệ số lớn hơn 1 |

Bảng có 4 ký hiệu nội dòng, ước khoảng 75 âm tiết. Mỗi cụm trong ô đủ nghĩa, nên mục 1.3 kể lại được. Nếu còn dư chữ, thêm vào ô giả thiết hàng 1: "mẫu ghi trước lần đồng bộ gần nhất: chỉ gần đúng".

### `L08-6-03` Tổng kết: vấn đề trung tâm

**Tiêu chí: Trả lời câu hỏi trung tâm.**

- Dòng 3 không nói cái gì được đồng bộ. Viết lại: "Mạng mục tiêu giữ mục tiêu của mỗi mẫu cố định giữa hai lần đồng bộ."
- Câu trả lời mất điều kiện Markov. Đây là điều kiện để dùng lại mẫu cũ, và cũng là lý do cần chồng khung. Đề xuất thay dòng 1: "Mạng có tầng ẩn học đặc trưng từ quan sát gần Markov, như bốn khung chồng."
- Dòng 4: "Phép thử loại bỏ trên Atari ủng hộ hai cơ chế; DQN vẫn không bảo đảm hội tụ." Cụm "phép thử loại bỏ" làm rõ loại bằng chứng mà không cần số.
- Ước tăng khoảng 5 âm tiết. Nếu vượt 80, rút "Thực nghiệm" và các chữ trùng với hộp câu hỏi.

### `L08-6-04` Tổng kết: câu hỏi tự kiểm tra

**Tiêu chí: Câu hỏi tự kiểm tra.**

- Thêm dòng mở "**Câu hỏi:** Trả lời và nêu kết quả đã dùng.", như mục "Lý do" của trang đã ghi.
- Câu 3 (camera nét hơn) lặp phương án A ở `L08-5-06`, nên không còn là tình huống mới.
- Không câu nào kiểm cụm khóa thứ ba, "giới hạn hội tụ của DQN".

Bộ bốn câu đề xuất (ước khoảng 75 âm tiết):
1. Vì sao Q-learning trực tuyến là trường hợp riêng của DQN? (giữ nguyên)
2. Nếu động lực $p$ đổi sau khi ghi mẫu, mẫu cũ còn cho đúng kỳ vọng của mục tiêu không? (giữ, rút gọn)
3. Bộ nhớ chỉ lưu từng khung ảnh đơn. Kết quả về mẫu cũ còn áp được không? (kiểm giả thiết Markov và nối sang chồng khung)
4. Đồng bộ mạng mục tiêu thật thưa có ngăn được phân kỳ trên mảnh hai trạng thái không? (kiểm giới hạn hội tụ; đáp án: không, vì hệ số chu kỳ tiến tới $2\gamma>1$)

### `L08-6-05` Bài tập về nhà

Không trừ điểm.

### `L08-6-06` Tài liệu tham khảo

**Tiêu chí: Mạch dẫn dắt** (trừ nhẹ).
- "Độ chệch dương" là tên mới mà chưa được giải thích. Đề xuất: "**Lưu ý:** Cực đại của các ước lượng có nhiễu thường lớn hơn giá trị thật, nên mục tiêu DQN có thể bị chệch lên." Câu này dài hơn câu hiện tại khoảng 9 âm tiết, ước khoảng 79.
- Nối dòng này với mũi tên hở cuối hình neo ở `L08-6-01`.
- Nhỏ: ghi chú liệt kê Sutton và Barto §7.3, §9.7, §11.2–11.3, §16.5, còn trang ghi §9.7, §11.3, §16.5. Nên thống nhất.

---

## 4. Kiểm trình tự NT-RL-14 cho cả bài (theo `storyboard-chung.md`)

| Bước | Trang | Kết luận |
|---|---|---|
| 1. Bài toán | `L08-1-05`, `L08-1-06` | Đạt. Bìa không có luận điểm. |
| 2. Ví dụ | `L08-1-07`, câu hỏi `L08-1-08` | Đạt. Xe đua, $\gamma=\tfrac12$, $\alpha=\tfrac14$, mạng không tầng ẩn trùng Bài 07. |
| 3. Ứng dụng có nguồn | `L08-1-09` | Đạt về vị trí. §1.10 chỉ đặt năm và nguồn ở ghi chú diễn giả. Mặt trang cần ghi "Mnih và cộng sự, 2015", vì ghi chú diễn giả không được chấm. |
| 4. Tính chất | `L08-2-01`–`L08-2-07`; hai tính chất đo bằng số ở `L08-2-11`–`L08-2-13`, sau cách làm thô | Đạt, đúng đặc tả. |
| 5. Ý tưởng và một cập nhật tính tay | `L08-2-08`; `L08-3-01`–`L08-3-08` (một cập nhật ở `L08-3-08`) | Đạt. |
| 6. Listing và chạy tay hiện dần | `L08-3-09`, `L08-3-10` → `L08-3-11`, `L08-3-12` | Đạt. Không có trang chen giữa listing và chạy tay. |
| 7. Cài đặt | `L08-3-13`, `L08-3-14` | Đạt. |
| 8. Đánh giá | `L08-3-15`–`L08-3-19` | **Điểm trừ Mạch dẫn dắt (nhẹ).** Điểm bất động trong một chu kỳ và điều kiện phân kỳ có ở Mệnh đề 08.16. Chệch–phương sai vẫn chưa thấy. Đề xuất thêm một dòng ở `L08-3-17`: "Rút đều làm lô ít liền nhau hơn nhưng không tạo dữ liệu độc lập; phép cực đại có thể chệch lên." |
| 9. Cải tiến | mạch 4 (`L08-4-01`–`L08-4-05`), mạch 5 (`L08-5-01`–`L08-5-05`) | Đạt. Mỗi cải tiến mở bằng một giới hạn có số. `L08-5-04` nay chạy cả chồng khung. |
| 10. Câu hỏi, bài tập | `L08-2-14`/`15`, `L08-3-20`/`21`, `L08-4-06`/`07`, `L08-5-06`; bài tổng hợp có lời giải ở `L08-5-07`, `L08-5-08` | Đạt. |

Trong mạch 6, trình tự TB32 (sơ đồ neo → bảng phương pháp → câu trả lời → câu hỏi) đúng. Hai chỗ lệch là bảng thiếu cột và hình neo với bảng mâu thuẫn ở hai giới hạn (mục 3).

**Yêu cầu chung, ranh giới, giả thiết.**
- Không có mã nội bộ trên mặt trang. Không nêu tên Bài 09. Không định nghĩa lại khái niệm của Bài 06–07.
- Các giả thiết đúng như ghi chú:
  - "không bảo đảm hội tụ";
  - rút đều chỉ "giảm việc học liền", không nói là tạo dữ liệu độc lập cùng phân phối;
  - nhãn chỉ cố định "giữa hai lần đồng bộ";
  - không còn số liệu Atari trên trang.
- Còn thiếu hai chỗ: chữ "trường hợp riêng" ở `L08-6-02`, và việc giải thích tên ở lần dùng đầu ($\mathcal D$, $N_{\mathrm{start}}$, $F$, $C$, $e_o$, $w$, "độ chệch dương").

---

## 5. Câu hỏi cho tác giả

1. **Bảng năm cột cùng hình neo trên `L08-6-01`.** Nếu sau khi rút gọn (mục 3) `deck_lint.py` vẫn đo trên 80, hướng duy nhất là tách bảng ra trang riêng. Muốn vậy phải gộp hai trang khác của mạch để giữ trần 72, ví dụ đưa bảng bài tập `L08-6-05` vào `L08-6-04`. Khung bảy trang của mạch "Tổng kết" có cố định không? Điểm hiện tại không phụ thuộc câu trả lời, vì phương án rút gọn nằm trong luật.
2. **NT15 và độ chệch dương.** Theo quyết định đã chốt, trang được nêu một giới hạn cụ thể. Một mệnh đề giải thích ngắn kèm theo ("cực đại của các ước lượng có nhiễu thường lớn hơn giá trị thật") có bị coi là khái niệm mới ở mạch Tổng kết không?

---

## 6. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy vì sao cần từng bước của chuỗi, nhưng cơ chế của hai nguồn bất ổn, của đồng bộ và của hai cải tiến vẫn cần kiến thức ngoài trang (`L08-6-01`, `L08-6-03`). |
| Trả lời câu hỏi trung tâm | 8 | Mốc 8: trả lời định tính, có điều kiện về chu kỳ đồng bộ và về việc không có bảo đảm, nhưng mất điều kiện Markov và không nói cái gì được đồng bộ (`L08-6-03`). |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: thứ tự mới hợp lý, nhưng hình và bảng ở `L08-6-01` mâu thuẫn ở hai giới hạn, siêu dữ liệu sau khi đổi trang chưa đồng bộ, và đánh giá ở mạch 3 thiếu chệch–phương sai. |
| Bảng phương pháp và giới hạn | 7 | Mốc 7: bảng `L08-6-01` có thêm "Bảo đảm" nhưng mất "Quy tắc cập nhật", và hai giới hạn không mở cải tiến kế tiếp. |
| Liên kết ví dụ–toán | 7,5 | Giữa mốc 7 và 8: phát biểu kỳ vọng nay đúng, nhưng `L08-6-02` còn nhiều ký hiệu chưa có nghĩa trên trang ($N_{\mathrm{start}}$, $F$, $C$, $e_o$, $p$, $w$) và vượt trần ký hiệu nội dòng. |
| Cân bằng trực giác–chứng minh | 7 | Mốc 7: Mệnh đề 08.9 và 08.16 ở `L08-6-02` có giả thiết nhưng không có lý do hay hình cơ chế; việc bỏ $\kappa_C$ không được bù bằng một câu. |
| Câu hỏi tự kiểm tra | 8,5 | Giữa mốc 8 và 9: có câu khái niệm và câu vận dụng kiểm giả thiết $p$, nhưng câu 3 lặp câu hỏi của `L08-5-06`, thiếu câu về giới hạn hội tụ và thiếu dòng "Câu hỏi:". |
