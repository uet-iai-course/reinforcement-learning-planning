# Nhận xét của Codex: storyboard mạch 6 "Tổng kết", Bài 08 (2026-12-31)

- Nguồn: `codex exec` (gói ChatGPT), model mặc định của cấu hình Codex, mức suy luận high; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-08/storyboard.md` tại `4813a34` cộng thay đổi chưa commit; 8 trang (L08-6-00, L08-6-06, L08-6-02, L08-6-01, L08-6-03, L07-6-04, L08-6-04, L08-6-05).
- Điểm: Ý đồ của mạch 8,0; Trả lời câu hỏi trung tâm 7,5; Mạch dẫn dắt 7,0; Bảng phương pháp và giới hạn 7,0; Liên kết ví dụ–toán 7,0; Cân bằng trực giác–chứng minh 7,0; Câu hỏi tự kiểm tra 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem storyboard của mạch 6 "Tổng kết", Bài 08: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
# Báo cáo rà soát storyboard Bài 08 — Mạch 6. Tổng kết

Phạm vi chấm là bảy trang `L08-6-00`–`L08-6-06`. Phần kiểm tra trình tự toàn bài dựa trên `storyboard-chung.md`. Ghi chú `ghi-chu.md` được dùng để đối chiếu nội dung sau khi hoàn thành phần kể lại.

## 1. Kể lại như sinh viên

*Phần này chỉ sử dụng mục “Mặt trang” và hình dự kiến của mạch 6.*

### 1.1. Ý đồ của phần này

Khi quan sát quá lớn để thiết kế đặc trưng, em cần một mạng nơ-ron có thể học giá trị hành động. Q-learning trực tuyến gặp hai khó khăn là các mẫu liền nhau và mục tiêu di động, nên bài chuyển sang DQN rồi giới thiệu cách thay đổi bước học và đầu vào của mạng. Cuối cùng, em cần phân biệt những gì đã có bằng chứng thực nghiệm với những gì được bảo đảm bằng lý thuyết.

Em chưa giải thích được vì sao sau DQN lại cần bộ tối ưu thích nghi, rồi vì sao sau bộ tối ưu lại cần tiền xử lý ảnh — **không rút ra được từ trang chiếu** (`L08-6-02`).

### 1.2. Các phương pháp và thuật toán

#### Mạng Q, hàm tuyến tính và bảng — `L08-6-01`, `L08-6-03`

- **Ý tưởng.** Dùng mạng để học giá trị hành động và học đặc trưng từ quan sát.
- **Cách chạy.** Đưa quan sát vào mạng, lấy giá trị ứng với hành động cần xét. Khi bỏ tầng ẩn và giữ đặc trưng cố định, mạng trở thành hàm tuyến tính. Chọn một dạng đặc trưng đặc biệt thì được bảng.
- **Vì sao hữu ích.** Mạng có thể thay thế việc chọn trước đặc trưng khi quan sát lớn.
- **Điểm khác.** Hàm tuyến tính và bảng đều nằm trong lớp mạng Q.

Cách đọc đồng thời giá trị của các hành động, ý nghĩa của đặc trưng tạo ra bảng và lý do mạng không tầng ẩn trên xe đua bị hạn chế — **không rút ra được từ trang chiếu** (`L08-6-01`).

#### Q-learning trực tuyến với mạng — `L08-6-01`, `L08-6-02`

- **Ý tưởng.** Dùng ngay chuyển vừa thu để sửa dự đoán của mạng.
- **Cách chạy.** Thu một chuyển, dùng tham số hiện hành để tính mục tiêu, thực hiện một bước gradient rồi tiếp tục với chuyển mới.
- **Vì sao hữu ích.** Mạng có thể học trực tiếp từ các chuyển thu được.
- **Điểm khác.** Đây là cách cập nhật trên từng mẫu. Khi dùng một mẫu và dừng gradient ở mục tiêu, bước cập nhật là bán gradient.

Cách tính mục tiêu từ phần thưởng và quan sát kế, cũng như lý do một lần cập nhật có thể làm mục tiêu đổi theo dự đoán — **không rút ra được từ trang chiếu** (`L08-6-01`, `L08-6-02`).

#### DQN — `L08-6-01`–`L08-6-03`

- **Ý tưởng.** Trộn các mẫu trong bộ nhớ và dùng một mạng riêng để giữ mục tiêu ổn định trong một khoảng thời gian.
- **Cách chạy.** Lưu chuyển, rút đều một lô từ bộ nhớ, tính mục tiêu bằng mạng mục tiêu và cập nhật mạng dự đoán. Mạng mục tiêu giữ nhãn cố định trong một số bước.
- **Vì sao hữu ích.** Việc trộn mẫu giúp tránh chỉ học từ các chuyển liền nhau. Mạng mục tiêu hạn chế việc nhãn thay đổi trong lúc mạng đang học.
- **Điểm khác.** DQN thay chuyển vừa thu bằng một lô và thay tham số dùng để tính mục tiêu bằng bộ tham số khác.

Em chưa biết mạng mục tiêu được cập nhật từ đâu, đếm bước nào để cập nhật, hay vì sao có thể dùng lại mẫu của chính sách cũ — **không rút ra được từ trang chiếu** (`L08-6-01`–`L08-6-03`).

#### RMSProp — `L08-6-02`

Em hiểu rằng RMSProp thay cách tính bước cập nhật bằng cách chia riêng theo từng tọa độ, còn dữ liệu vẫn lấy như DQN.

Đại lượng được dùng làm số chia, cách tích lũy đại lượng đó và vấn đề của bước học chung — **không rút ra được từ trang chiếu** (`L08-6-02`).

#### Adam — `L08-6-02`

Em cũng chỉ biết Adam thay cách tính bước theo từng tọa độ và vẫn giữ bộ ba bất ổn.

Cách Adam tính bước, sự khác biệt với RMSProp và tác dụng của hiệu chỉnh độ chệch — **không rút ra được từ trang chiếu** (`L08-6-02`).

#### Chồng khung hình và cắt phần thưởng — `L08-6-02`

- **Ý tưởng.** Thay đổi dữ liệu đưa vào DQN và phần thưởng dùng khi cập nhật.
- **Cách chạy.** Chồng bốn khung hình, dùng phần thưởng đã cắt rồi tiến hành cập nhật DQN.
- **Điểm khác.** Các cải tiến trước thay bước cập nhật. Cải tiến này thay đầu vào và phần thưởng.

Vì sao một khung hình chưa đủ, thứ tự khung có tác dụng gì, cách cắt phần thưởng và thao tác nào thực sự làm đổi bài toán — **không rút ra được từ trang chiếu** (`L08-6-02`).

### 1.3. Các công thức chính

#### Giá trị hành động tuyến tính — `L08-6-01`

\[
Q_\theta(o,a)=\theta_a^\top x(o)
\]

Em hiểu rằng \(x(o)\) là đặc trưng cố định của quan sát. Lấy các thành phần của nó nhân với trọng số ứng với hành động rồi cộng lại để được giá trị hành động.

Với \(x(o)=e_o\), em biết kết quả trở thành bảng. Ý nghĩa của \(e_o\) và lý do phép nhân lúc này chỉ lấy ra một ô — **không rút ra được từ trang chiếu** (`L08-6-01`).

#### Cập nhật bán gradient — `L08-6-01`

\[
\theta\leftarrow\theta+\alpha\delta\nabla q
\]

Em thấy tham số mới bằng tham số cũ cộng với một lượng điều chỉnh. Trang cho biết quy tắc này áp dụng khi lô có một mẫu và mục tiêu dừng gradient.

Đại lượng nào là sai số, sai số lấy theo chiều nào, gradient của đầu ra nào và bước học điều chỉnh độ lớn ra sao — **không rút ra được từ trang chiếu** (`L08-6-01`).

#### Kỳ vọng của mục tiêu — `L08-6-01`

\[
\mathbb E[y_i\mid o,a]
\]

Em hiểu đây là giá trị trung bình của mục tiêu khi đã biết quan sát và hành động. Trang nói trung bình này không phụ thuộc hành vi đã sinh mẫu.

Tuy nhiên, chữ “mẫu cũ cho cùng mục tiêu” khiến em phân vân liệu từng mẫu có cùng nhãn hay chỉ có cùng trung bình. Ý nghĩa của \(p\) và phần nào của mẫu cần độc lập với mạng mục tiêu — **không rút ra được từ trang chiếu** (`L08-6-01`).

#### Trường hợp riêng của DQN — `L08-6-01`, `L08-6-04`

\[
N=|B|=N_{\mathrm{start}}=F=C=1
\]

Em biết đặt tất cả các đại lượng này bằng một thì được Q-learning trực tuyến. Em nhận ra cỡ lô và khoảng giữ mạng mục tiêu từ những dòng khác.

Ý nghĩa riêng của các tham số còn lại và cách từng điều kiện làm DQN trở về cập nhật trực tuyến — **không rút ra được từ trang chiếu** (`L08-6-01`, `L08-6-04`).

#### Hệ số chu kỳ — `L08-6-01`, `L08-6-04`

\[
\kappa_C=2\gamma-(2\gamma-1)(1-\alpha)^C>1
\]

Em thấy biểu thức lớn hơn một khi các điều kiện ghi trong bảng được thỏa mãn. Kết quả này liên quan đến việc mạng mục tiêu không ngăn được phân kỳ trên mảnh hai trạng thái.

Hệ số này nhân với đại lượng nào, mỗi số hạng biểu thị điều gì và vì sao lớn hơn một dẫn tới phân kỳ — **không rút ra được từ trang chiếu** (`L08-6-01`).

Ở `L08-6-04`, em có thể thay các tham số được cho vào công thức, nhưng chưa giải thích được kết quả bằng lời. Em cũng không thể tự tính lại tham số xe đua sau lượt đầu chỉ từ mạch này.

---

## 2. Nhận xét chung sau khi đối chiếu nguồn

**Mạch đã chọn đúng các kết quả cần tổng kết, nhưng chưa giúp sinh viên tự nối được nguyên nhân, cách sửa và giới hạn của từng phương pháp.**

Phần mạnh nhất là `L08-6-03`. Trang quay lại đúng vấn đề mở bài và phân biệt ổn định thực nghiệm với phạm vi bảo đảm. Phần cần sửa nhiều nhất là `L08-6-01` và `L08-6-02`. Hai trang chứa gần như toàn bộ kiến thức của bài dưới dạng bảng, trong khi hình duy nhất chưa thể hiện đúng lý do chuyển giữa các phương pháp.

Ba việc nên ưu tiên trước khi dựng trang chiếu:

1. **Sửa phát biểu về mẫu cũ và phân kỳ** ở `L08-6-01`, `L08-6-03`.
2. **Vẽ lại quan hệ giữa giới hạn và cải tiến** ở `L08-6-02`, bổ sung cột bảo đảm.
3. **Giảm số công thức và thay câu hỏi tính số bằng vận dụng định tính** ở `L08-6-01`, `L08-6-04`.

Các đề xuất dưới đây giữ nguyên bảy trang, 11 phút của mạch và 72 trang của toàn bài.

## 3. Góp ý từng trang

### `L08-6-00` — Tổng kết

**Tiêu chí bị trừ: Ý đồ của mạch.**

Trang tuân thủ bố cục tiêu đề mạch. Tuy nhiên, ba cụm khóa hiện tại chủ yếu mô tả những việc sẽ diễn ra. “Bài tập về nhà và tài liệu” không phải kiến thức sinh viên thu được sau mạch.

Đề nghị thay ba cụm khóa bằng:

- Hai nguồn bất ổn và cách DQN xử lý
- Điều kiện dùng lại mẫu cũ
- Giới hạn hội tụ của DQN

Sinh viên sẽ biết ngay mình cần giải thích được ba điều gì khi kết thúc bài. Giữ nguyên tiêu đề, không thêm câu dẫn hoặc hình.

### `L08-6-01` — Tổng kết: kết quả chính

**Tiêu chí bị trừ: Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Trả lời câu hỏi trung tâm.**

Đây là trang có nhiều vấn đề nhất về khả năng tự đọc.

#### a. Kết luận về mẫu cũ dễ bị hiểu sai

“Mẫu cũ cho cùng mục tiêu” mạnh hơn kết luận của Mệnh đề 08.9 trong `ghi-chu.md`, §3.1.

Hai mẫu cùng quan sát và hành động vẫn có thể nhận phần thưởng hoặc quan sát kế khác nhau. Điều được giữ là **kỳ vọng có điều kiện của mục tiêu một bước** dưới các giả thiết của mệnh đề.

Đề nghị sửa thành:

> Với cùng quan sát và hành động, kỳ vọng của mục tiêu một bước không phụ thuộc hành vi đã sinh mẫu.

Trong phần giả thiết, cần phân biệt rõ:

- Quan sát Markov và động lực không đổi.
- Hành vi chọn hành động trước khi biết kết quả chuyển.
- Mẫu được rút đều.
- Tham số mạng mục tiêu không phụ thuộc phần tiếp nối của mẫu.

Ghi chú còn nêu một giới hạn quan trọng. Với mẫu cũ đã tham gia huấn luyện mạng trước lần đồng bộ, điều kiện cuối có thể chỉ được thỏa gần đúng.

Không nên để sinh viên suy ra rằng chỉ cần có bộ nhớ phát lại thì mọi mẫu cũ đều phù hợp như nhau.

#### b. Công thức phân kỳ thiếu đại lượng được nhân

Bảng nêu \(\kappa_C>1\) nhưng không cho biết đại lượng nào tăng sau mỗi chu kỳ. Điều kiện ban đầu \(w_0\ne0\) của Mệnh đề 08.16 cũng bị bỏ.

**Hình đề xuất:** thay biểu thức khai triển dài bằng sơ đồ chu kỳ trên một dòng.

- Khối trái ghi “Tham số đầu chu kỳ”.
- Mũi tên giữa ghi “Cập nhật với nhãn cố định”.
- Khối phải ghi “Tham số cuối chu kỳ”.
- Mũi tên quay lại ghi “Đồng bộ”.
- Công thức đi cùng hình là \(w_{\text{cuối}}=\kappa_Cw_{\text{đầu}}\), với nhãn đầu và cuối viết bằng chữ ngoài KaTeX khi dựng.

Kết luận dưới hình:

> Trên mảnh hai trạng thái, độ lớn tham số khác không tăng sau mỗi chu kỳ.

Giữ các điều kiện của mệnh đề. Công thức khai triển và chứng minh đã có ở `L08-3-18`, `L08-3-19`, nên trang tổng kết có thể tập trung vào ý nghĩa của hệ số.

#### c. Hai quan hệ trường hợp riêng chưa đủ trực quan

Dòng đầu đang gộp quan hệ giữa các lớp hàm với quan hệ giữa các quy tắc cập nhật.

Nên tách bằng hai hình nhỏ hoặc hai dòng đối chiếu:

- **Lớp hàm.** Dùng lại hình ba tập lồng nhau từ §2.1 của ghi chú. Bảng Q nằm trong hàm tuyến tính trên đặc trưng cố định, lớp này nằm trong mạng Q. Gắn nhãn “đặc trưng chỉ thị” và “không tầng ẩn”.
- **Quy tắc cập nhật.** Nêu rõ “Q-learning bán gradient tuyến tính là trường hợp riêng của Q-learning với mạng không tầng ẩn.”

Với trường hợp riêng của DQN, dùng lời để giải thích cơ chế:

> Bộ nhớ chỉ giữ chuyển mới nhất. Mỗi bước đều cập nhật trên chuyển đó rồi đồng bộ mạng mục tiêu.

Cách trình bày này giúp sinh viên giải thích được cả dung lượng, cỡ lô, điều kiện bắt đầu học, tần suất học và chu kỳ đồng bộ.

#### d. Trang vượt trần ký hiệu nội dòng

Tôi đếm được **12 cụm KaTeX nội dòng** trong mục “Mặt trang”, dù số âm tiết được báo cáo là khoảng 79. Trần ký hiệu nội dòng là bốn.

Nên thay bảng năm hàng bằng bốn nhóm kết quả, giữ tối đa hai công thức hiển thị:

1. Quan hệ giữa bảng, hàm tuyến tính và mạng Q.
2. Quan hệ giữa cập nhật trực tuyến và DQN.
3. Điều kiện dùng mẫu cũ.
4. Phản ví dụ phân kỳ.

Dành công thức hiển thị cho kỳ vọng có điều kiện và hệ số nhân sau một chu kỳ. Các công thức cập nhật đã được trình bày ở mạch 2 có thể được nhắc bằng lời.

Đây là phương án thay nội dung hiện tại, không cộng thêm chữ vào bảng đã sát trần.

### `L08-6-02` — Tổng kết: bốn phương pháp trên một chuỗi

**Tiêu chí bị trừ: Bảng phương pháp và giới hạn; Mạch dẫn dắt; Cân bằng trực giác–chứng minh.**

#### a. Thiếu cột “Bảo đảm”

Bảng hiện có bốn cột. Theo TB32, cần phân biệt quy tắc cập nhật, dữ liệu, bảo đảm và giới hạn bên cạnh tên phương pháp.

Có thể thêm cột “Bảo đảm” bằng cách dùng một ô gộp theo chiều dọc cho cả bốn hàng:

> Không có bảo đảm hội tụ tổng quát cho các phương pháp dùng mạng đang xét.

Cách này tiết kiệm chữ và tránh lặp kết luận. Việc đặt câu này trong phạm vi các phương pháp đang xét cũng tránh phủ nhận kết quả hội tụ của Q-learning dạng bảng ở bài trước.

#### b. Giới hạn hiện tại chưa dẫn tới cải tiến kế tiếp

“Không bảo đảm hội tụ” ở hàng DQN dễ làm sinh viên nghĩ rằng RMSProp và Adam được đưa vào để giải quyết hội tụ. Tương tự, “bộ ba bất ổn còn nguyên” không giải thích được nhu cầu chồng khung.

Đề nghị sửa nội dung từng hàng như sau:

- **Q-learning trực tuyến.** Cập nhật từ chuyển vừa thu, cùng mạng tính dự đoán và mục tiêu. Giới hạn là mẫu liền nhau tương quan và mục tiêu di động.
- **DQN.** Cập nhật từ lô rút đều, mạng mục tiêu tính nhãn. Giới hạn mở cải tiến tiếp theo là một bước học chung cho các tọa độ có gradient chênh lệch.
- **DQN với RMSProp hoặc Adam.** Điều chỉnh bước theo từng tọa độ, giữ nguyên dữ liệu và mục tiêu. Giới hạn còn lại là một khung ảnh có thể thiếu thông tin về chuyển động.
- **DQN với tiền xử lý.** Chồng khung theo thời gian, cắt phần thưởng khi huấn luyện. Chồng khung chưa bảo đảm Markov. Cắt phần thưởng có thể đổi chính sách tối ưu.

Đây là đặc tả nội dung cho người dựng bảng. Khi lên trang, dùng cụm ngắn trong từng ô và chuyển các quan hệ nguyên nhân sang hình neo để giữ trần 80 âm tiết.

#### c. Vẽ lại hình neo để sinh viên đọc được lý do chuyển

**Hình đề xuất cho `anchor-chain-l6.svg`:**

Giữ năm khối hiện có, từ trái sang phải. Đưa lý do chuyển lên mũi tên thay vì đặt các giới hạn rời rạc dưới từng khối.

- Quan sát lớn → Q-learning trực tuyến với mạng. Nhãn “Cần học đặc trưng”.
- Q-learning trực tuyến → DQN. Hai nhãn “Mẫu tương quan” và “Mục tiêu di động”.
- DQN → Bộ tối ưu thích nghi. Nhãn “Gradient lệch thang”.
- Bộ tối ưu thích nghi → Tiền xử lý ảnh. Nhãn “Thiếu hướng chuyển động”.

Dưới khối DQN, vẽ hai cặp đối chiếu nhỏ:

- Một dãy chuyển liền nhau và một lô lấy từ các vị trí cách nhau trong bộ nhớ.
- Một mạng dự đoán đang đổi và một mạng mục tiêu đứng yên giữa hai lần đồng bộ.

Dưới khối tiền xử lý, dùng hai dãy hình quả bóng đi qua cùng vị trí theo hai hướng ngược nhau. Chú thích “Cần thứ tự khung”.

Không dùng số của ví dụ. Dùng cả nét vẽ và chữ để phân biệt mạng dự đoán với mạng mục tiêu. Mỗi nhãn hình giữ trong năm âm tiết.

Nên cho hình và hàng bảng tương ứng hiện dần cùng nhau. Trong ba phút dành cho trang này, sinh viên có thể lần lượt giải thích từng mũi tên.

#### d. Phân biệt hai bộ tối ưu

Nếu vẫn gộp RMSProp và Adam vào một hàng, hình cần giúp sinh viên nhận ra điểm khác biệt:

- RMSProp lưu trung bình trượt của bình phương gradient để điều chỉnh bước.
- Adam còn lưu trung bình trượt của gradient và thực hiện hiệu chỉnh độ chệch.

Có thể diễn đạt bằng hai nhánh nhỏ trong hình, dùng lại ký hiệu và cách vẽ của `L08-4-01`, `L08-4-02`. Không cần đưa lại toàn bộ công thức.

### `L08-6-03` — Tổng kết: vấn đề trung tâm

**Tiêu chí bị trừ: Trả lời câu hỏi trung tâm; Cân bằng trực giác–chứng minh.**

Trang đã làm đúng việc quan trọng nhất là quay lại câu hỏi mở bài. Nên sửa bốn điểm.

- “Mạng Q học đặc trưng” cần giới hạn ở mạng có tầng ẩn học được đặc trưng. Mạng chạy tay không tầng ẩn của bài vẫn dùng mức nóng cố định.
- “Mẫu cũ dùng được khi quan sát Markov” bỏ những điều kiện khác của Mệnh đề 08.9.
- “Giữ nhãn yên \(C\) bước” cần nói rõ là nhãn của **cùng một mẫu**, trong một chu kỳ gồm các bước tối ưu.
- “Phân kỳ chỉ chậm lại” cần giới hạn trên mảnh hai trạng thái. Đây không phải mô tả chung cho mọi lần huấn luyện DQN.

**Bản mặt trang đề xuất**, với các giả thiết chi tiết đã được sửa ở `L08-6-01`:

> **Câu hỏi:** Khi quan sát quá lớn để thiết kế đặc trưng, học giá trị hành động bằng mạng nơ-ron thế nào để quá trình học ổn định?
>
> - Mạng sâu học đặc trưng.
> - DQN rút đều để giảm tương quan giữa các mẫu.
> - Giữa hai lần đồng bộ, nhãn của cùng mẫu không đổi.
> - Thực nghiệm Atari ủng hộ hai cơ chế. DQN không bảo đảm hội tụ.

Bản này giữ bốn mục, trả lời định tính và còn khoảng trống để kiểm mật độ khi dựng.

Có thể đặt hai biểu tượng đã dùng ở `L08-6-02` cạnh hai dòng giữa. Sinh viên sẽ nhìn thấy ngay cơ chế nào xử lý vấn đề nào.

#### Kiểm tra cách dẫn số liệu Atari

`L08-6-03` đang đặt “49 trò” cạnh “phép thử loại bỏ”, dễ khiến sinh viên hiểu phép thử được thực hiện trên cả 49 trò.

Theo [Mnih và cộng sự, 2015, Extended Data Table 3](https://storage.googleapis.com/deepmind-media/dqn/DQNNaturePaper.pdf#page=12), phép thử loại bỏ được thực hiện trên năm trò, huấn luyện 10 triệu khung, thử ba bước học cho mỗi cấu hình, kiểm định sau mỗi 250.000 khung trên 135.000 khung kiểm định và báo cáo điểm lượt trung bình cao nhất. Các lượt kiểm định này không bị cắt ở năm phút.

Do đó:

- `L08-3-16` cần ghi đúng cách chọn điểm khi trình bày bảng thực nghiệm.
- `L08-6-03` chỉ cần kết luận định tính.
- Không dùng những điểm cao nhất đó để suy ra phương sai giữa các lần chạy hoặc một bảo đảm hội tụ.

### `L08-6-04` — Tổng kết: câu hỏi tự kiểm tra

**Tiêu chí bị trừ: Câu hỏi tự kiểm tra; Liên kết ví dụ–toán.**

Ba câu hiện tại đều có căn cứ trong ghi chú. Tuy nhiên, câu thứ nhất ghép nhận dạng thuật toán với việc nhớ kết quả chạy tay. Câu thứ ba chủ yếu thay số vào một công thức đã có.

Trang còn sử dụng số của ví dụ trong mạch tổng kết định tính và có **sáu cụm KaTeX nội dòng**, vượt trần bốn.

Nên chuyển sang ba câu sau.

> **Câu hỏi:** Trả lời và nêu kết quả đã dùng.
>
> 1. Khi nào DQN trở thành trường hợp riêng tương ứng với Q-learning trực tuyến?
> 2. Hai chính sách ghi mẫu khác nhau. Khi nào kỳ vọng mục tiêu một bước vẫn giống nhau với cùng quan sát và hành động?
> 3. Nếu mạng mục tiêu đã cố định mà sai số vẫn tăng qua các chu kỳ, có thể kết luận việc cài đặt sai không?

Câu đầu có thể viết tự nhiên và đúng chiều quan hệ tổng quát–riêng hơn khi dựng:

> Vì sao Q-learning trực tuyến là trường hợp riêng của DQN?

**Điều sinh viên cần trả lời được:**

1. Chỉ giữ chuyển vừa thu, dùng ngay một mẫu mỗi bước và đồng bộ ngay sau cập nhật.
2. Nêu được các giả thiết của Mệnh đề 08.9 và lý do phép cực đại không cần lấy hành động kế từ hành vi cũ.
3. Chưa thể kết luận cài đặt sai. Phản ví dụ hai trạng thái cho thấy mạng mục tiêu vẫn có thể đi cùng phân kỳ.

Câu thứ ba kiểm khả năng sử dụng phản ví dụ để chẩn đoán một tình huống mới. Nếu muốn kiểm trực tiếp giả thiết Markov thay cho câu thứ hai, có thể dùng tình huống sau:

> Bộ nhớ chứa ảnh đơn của quả bóng do hai chính sách thu thập. Rút đều có đủ để dùng kết quả về mẫu cũ không?

Sinh viên phải kết nối kiến thức của mạch 3 và mạch 5. Đây là câu vận dụng tốt hơn việc ghi nhớ một vector tham số.

### `L08-6-05` — Bài tập về nhà

**Không trừ điểm.**

Bảng phân công bài tập theo mạch rõ ràng. Vị trí bài 08.8 phù hợp với quyết định đã chốt trong `storyboard-chung.md`, §1.3.

Có thể tinh chỉnh bằng cách đổi tiêu đề hai cột thành “Bài trong ghi chú” và “Bài tập bổ sung”, nếu đúng tên gọi của tài liệu liên kết. Khi dựng, nên cho phép bấm trực tiếp vào từng số bài.

Trong bộ tệp được cung cấp không có `exercises.md`, nên tôi chưa kiểm chứng độc lập nội dung và đích liên kết của các bài 08.7–08.10.

### `L08-6-06` — Tài liệu tham khảo

**Tiêu chí bị trừ: Mạch dẫn dắt.**

Bốn tài liệu phù hợp với phần hướng dẫn đọc thêm của ghi chú. Tuy nhiên, câu “Bài tiếp theo: độ chệch dương của phép cực đại trong mục tiêu DQN” là một cụm giới thiệu chương trình học, chưa phải câu kết luận đủ nghĩa.

Đề nghị thay bằng:

> Phép cực đại trong mục tiêu DQN có thể gây chệch dương.

Câu này khép lại bài bằng một giới hạn mở, giữ đúng ranh giới với Bài 09 và không đưa thêm thuật toán.

Có một điểm cần đồng bộ khi dựng. `storyboard-chung.md`, §1.4 nói giới hạn này chỉ xuất hiện ở ghi chú diễn giả, trong khi `L08-6-06` đã dành một dòng trên mặt trang. Nên thống nhất theo yêu cầu hiện tại của tác giả là cho phép nêu giới hạn mở.

---

## 4. Kiểm trình tự toàn bài theo NT-RL-14

Phần này kiểm theo ánh xạ tại `storyboard-chung.md`, §1.5, §1.10 và bản đồ mạch. Tệp chung kết thúc ngay sau tiêu đề mục 3, nên chưa có toàn bộ mặt trang của mạch 1–5 để xác minh chi tiết từng câu, hình, listing và hiệu ứng hiện dần.

### Bước 1. Bài toán — Đạt về trình tự

`L08-1-05`, `L08-1-08` đặt vấn đề điều khiển từ quan sát lớn và phát biểu bài toán.

Cách dẫn từ giới hạn của đặc trưng chọn tay ở Bài 07 phù hợp với ghi chú. Bản đồ cũng nhắc lại bộ ba bất ổn.

Bìa `L08-1-01` không có câu luận điểm, đúng yêu cầu.

### Bước 2. Ví dụ — Đạt

`L08-1-06`, `L08-1-07` sử dụng xe đua, mức nóng, hai hành động và mốc so sánh với Bài 07.

Ghi chú xác nhận \(\gamma=\tfrac12\), \(\alpha=\tfrac14\), mạng chạy tay không tầng ẩn và cùng cách tham số hóa. Quan hệ trường hợp riêng được bố trí ở `L08-2-04`, `L08-2-06`.

Không cần thêm ví dụ tính tay khác.

### Bước 3. Ứng dụng thực tế có nguồn — Đạt

`L08-1-09` đặt ứng dụng Atari trước câu hỏi trung tâm `L08-1-10`. Trình tự này phù hợp với phần mở đầu đã quy định.

Nguồn Mnih và cộng sự (2015) phù hợp. Cần giữ riêng điều kiện của kết quả chính trên 49 trò và phép thử loại bỏ tại `L08-3-16`.

### Bước 4. Tính chất của bài toán — Đạt phần khung

`L08-2-01`–`L08-2-07` đi từ mạng Q đến trường hợp riêng, hàm mất mát TD và phép dừng gradient.

`L08-2-11`–`L08-2-13` đo hai nguồn bất ổn bằng số sau khi đã chạy cách làm thô. Trình tự này hợp lý vì chính cách chạy trực tuyến tạo ra hiện tượng cần giải thích.

Không trừ điểm cho việc hai tính chất thực nghiệm nằm sau cách làm thô.

### Bước 5. Ý tưởng và một cập nhật tính tay — Đạt

- `L08-2-08` có một cập nhật trực tuyến.
- `L08-3-01`–`L08-3-08` giới thiệu bộ nhớ, mạng mục tiêu và cập nhật DQN trên lô.
- `L08-3-03`, `L08-3-04` giải thích điều kiện sử dụng mẫu cũ trước listing.

Việc đặt Mệnh đề 08.9 ở đây giúp sinh viên hiểu vì sao có thể dùng bộ nhớ trước khi học cách cài đặt nó.

### Bước 6. Listing và chạy tay hiện dần — Đạt về bố trí

`L08-3-09`, `L08-3-10` dành cho thân chính và các hàm con. Ngay sau đó là `L08-3-11`, `L08-3-12` dành cho chạy tay và đối chiếu trường hợp riêng.

Cách làm thô cũng có `L08-2-09` rồi `L08-2-10`.

Không có trang lý thuyết chen giữa listing và chạy tay theo bản đồ. Chưa thể xác nhận thực tế số dòng, thụt đầu dòng và từng fragment vì thiếu mặt trang chi tiết.

### Bước 7. Cài đặt — Đạt về bố trí

`L08-3-13`, `L08-3-14` đúng vị trí sau chạy tay và trước đánh giá. Bản chung xác định không đặt đoạn mã trên mặt trang.

Cách làm thô và hai cải tiến được phép đi vòng rút gọn. Không yêu cầu thêm trang cài đặt riêng cho chúng.

### Bước 8. Đánh giá — Còn thiếu trong bản đồ

**Điểm trừ thuộc Mạch dẫn dắt — `L08-3-15`–`L08-3-19`, `storyboard-chung.md` §1.5.**

Bản đồ đã có chi phí, kết quả thực nghiệm, phép thử loại bỏ, bộ ba bất ổn, phản ví dụ và ý tưởng chứng minh. Đây là phần đánh giá có nền tảng tốt.

Tuy nhiên, chưa thấy hai nội dung được bố trí rõ:

- Quan hệ giữa điểm bất động của bài toán hồi quy với nhãn tạm thời cố định và việc hội tụ của toàn quá trình DQN.
- Đánh giá chệch–phương sai, đặc biệt giới hạn của việc giảm tương quan bằng phát lại.

Đề nghị sửa trong các trang có sẵn:

- `L08-3-15` thay một phần mô tả chi phí bằng nhận xét rằng giảm sai số với nhãn cố định chưa đủ để kết luận DQN hội tụ sau nhiều lần đồng bộ.
- `L08-3-16` dùng chú thích về điểm kiểm định cao nhất và việc bảng không cho độ phân tán giữa các lần chạy.
- `L08-3-17` nhắc rằng rút đều có thể giảm ảnh hưởng của các mẫu tương quan, nhưng dữ liệu trong bộ nhớ vẫn do chuỗi tương tác sinh ra. Phép cực đại còn có thể gây chệch dương.

Không cần và không nên bổ sung một định lý hội tụ tổng quát cho DQN.

### Bước 9. Cải tiến — Đạt một vòng, một vòng cần nối lại

**Bộ tối ưu thích nghi — `L08-4-01`–`L08-4-05`: đạt.**

Có giới hạn định lượng, ý tưởng, dòng cập nhật thay đổi, chạy trên cùng lô và đánh giá. Mạch này cũng nêu đúng giới hạn rằng đổi bộ tối ưu vẫn giữ bộ ba bất ổn.

**Tiền xử lý ảnh — `L08-5-01`–`L08-5-05`: điểm trừ thuộc Mạch dẫn dắt.**

Theo §1.5, ý tưởng chính ở `L08-5-01`, `L08-5-02` là khôi phục thông tin chuyển động bằng chồng khung. Tuy nhiên, sau listing `L08-5-03`, lượt chạy tay `L08-5-04` lại tập trung vào cắt phần thưởng.

Sinh viên có thể thực hiện phép cắt nhưng chưa được nhìn thấy thủ tục chồng khung vừa học chạy như thế nào sau listing.

Đề nghị giữ `L08-5-04`, dùng một hình hiện dần ngắn trên chính dãy khung đã có:

- Hiện dãy khung cũ.
- Bỏ khung cũ nhất và thêm khung mới nhất.
- Cho thấy hai hướng bay tạo ra hai đầu vào khác nhau.
- Tiếp tục phần cắt thưởng trên xe đua như hiện tại, rút gọn chữ trùng với listing.

Đây là lượt chạy của thủ tục trên dữ liệu minh họa đã dùng, không phát sinh ví dụ tính tay đầy đủ thứ hai.

### Bước 10. Câu hỏi và bài tập — Đạt về vị trí

Các cặp trang cuối mạch đều đã có trong bản đồ:

- `L08-2-14`, `L08-2-15`.
- `L08-3-20`, `L08-3-21`.
- `L08-4-06`, `L08-4-07`.
- `L08-5-06`, `L08-5-07`, `L08-5-08`.

Bài tổng hợp 08.6 và lời giải nằm đúng cuối mạch nội dung cuối. Mạch tổng kết không cần lặp lại bài này.

Riêng `L08-6-04` cần chuyển câu tự kiểm tra sang định tính và vận dụng như đã đề xuất.

### Kết luận về trình tự

Trật tự lớn của bài hợp lý. Tôi trừ điểm **Mạch dẫn dắt** ở ba vị trí có ảnh hưởng rõ đến khả năng tự học:

- `L08-3-15`–`L08-3-19` chưa thể hiện đủ phạm vi đánh giá trong bản đồ.
- `L08-5-03`–`L08-5-04` chưa nối trực tiếp listing chồng khung với lượt chạy của chính thủ tục đó.
- `L08-6-02` chưa tái hiện đúng những giới hạn đã dẫn từ DQN tới hai cải tiến.

## 5. Kiểm các yêu cầu chung và ranh giới kiến thức

- **Quan hệ tổng quát–riêng.** `L08-2-04`, `L08-2-06`, `L08-3-12` đã được bố trí đúng. `L08-6-01` nên nhắc lại bằng cơ chế thay vì chỉ liệt kê cấu hình.
- **Khung giới thiệu khái niệm.** §1.5 xác định rõ yêu cầu cho bộ nhớ và mạng mục tiêu. Chưa đủ mặt trang để kiểm từng phi ví dụ có vi phạm đúng một thuộc tính hay không. Mạch 6 không đưa vào khái niệm mới nên không cần lặp vòng định nghĩa đầy đủ.
- **Ranh giới Bài 06–07.** Cách dùng lại xe đua, bán gradient và phản ví dụ là phù hợp. Không cần định nghĩa lại các khái niệm tiên quyết.
- **Ranh giới Bài 09.** `L08-6-06` chỉ nên nêu chệch dương của phép cực đại. Các trang còn lại không cần giới thiệu thuật toán của bài sau.
- **Tên và ký hiệu.** §1.8 có kế hoạch giải thích phần lớn ký hiệu ở lần dùng đầu. Tuy nhiên, tổng kết vẫn cần nhắc nghĩa những ký hiệu quyết định kết luận, đặc biệt ở `L08-6-01`. Màu sắc không đủ để thay chú giải.
- **Mật độ.** `L08-6-01` và `L08-6-04` vượt trần công thức nội dòng. `L08-6-02` đã được ước tính ở đúng trần 80 trước khi cộng nhãn hình dài, nên cần đo lại sau khi dựng SVG. Chưa có HTML để xác nhận bằng `deck_lint.py`.
- **Mã nội bộ.** Không thấy mã trang hay huy hiệu số nội bộ trong phần mặt trang được cung cấp. Số bài tập ở `L08-6-05` có chức năng tra cứu nên cần giữ.

## 6. Phương án dựng lại trong 11 phút

Giữ nguyên thứ tự bảy trang để hạn chế thay đổi storyboard.

- **`L08-6-00`, `L08-6-01` — 3 phút.** Nhận diện các trường hợp riêng, điều kiện dùng mẫu cũ và ý nghĩa của phản ví dụ.
- **`L08-6-02` — 3 phút.** Hiện lần lượt từng mũi tên trên hình neo, sau đó hiện hàng bảng tương ứng. Sinh viên giải thích giới hạn nào dẫn tới phương pháp tiếp theo.
- **`L08-6-03` — 2 phút.** Quay lại câu hỏi trung tâm, ghép từng nguồn bất ổn với cơ chế xử lý và kết thúc bằng phạm vi bảo đảm.
- **`L08-6-04` — 2 phút.** Tự trả lời câu khái niệm, điều kiện sử dụng mẫu và tình huống vận dụng.
- **`L08-6-05`, `L08-6-06` — 1 phút.** Tra cứu bài tập, tài liệu và nhận diện giới hạn còn mở.

Sau mạch này, một sinh viên nên có thể tự kể lại được câu kết luận sau:

> Mạng sâu giúp học đặc trưng từ quan sát lớn. DQN dùng bộ nhớ phát lại để giảm ảnh hưởng của các mẫu liền nhau và dùng mạng mục tiêu để giữ nhãn của từng mẫu cố định trong một chu kỳ. Bộ tối ưu thích nghi điều chỉnh bước học, còn chồng khung bổ sung thông tin chuyển động. Những cơ chế này có bằng chứng thực nghiệm nhưng chưa đem lại bảo đảm hội tụ tổng quát.

## 7. Câu hỏi cho tác giả

**`L08-1-03` — Số dòng mục tiêu học tập.** `storyboard-chung.md` §1.3 giữ sáu mục tiêu đã chốt của ghi chú, trong khi NT-RL-13 được cung cấp yêu cầu 3–5 dòng, mỗi mục tiêu một dòng. Hai yêu cầu này chưa thể đồng thời được đáp ứng nếu phải chép nguyên sáu mục tiêu lên một trang. Tác giả có cho phép giữ nguyên sáu dòng như phương án đã chốt của Bài 08 không?

Tôi không tính vấn đề này vào điểm mạch 6. Cũng không trừ điểm vì mạch tổng kết thiếu dòng thay số, vì trang tiêu đề mạch thiếu câu dẫn hoặc vì trang vấn đề trung tâm ở mở đầu chưa có câu trả lời.

## 8. Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---:|---|
| Ý đồ của mạch | 8 | Mốc 8 — Thấy vấn đề cần giải quyết, nhưng `L08-6-00` và `L08-6-02` chưa giúp sinh viên kể lại lý do cần hai cải tiến. |
| Trả lời câu hỏi trung tâm | 7,5 | Mốc 7–8 — `L08-6-03` trả lời đúng hướng nhưng thiếu điều kiện dùng mẫu cũ và chưa giới hạn kết luận về phân kỳ trong phản ví dụ. |
| Mạch dẫn dắt | 7 | Mốc 7 — `L08-6-02` chuyển giữa các phương pháp thiếu lý do, phần đánh giá ở mạch 3 và lượt chạy chồng khung ở mạch 5 còn thiếu liên kết. |
| Bảng phương pháp và giới hạn | 7 | Mốc 7 — `L08-6-02` có đủ bốn nhóm phương pháp nhưng thiếu cột bảo đảm và hai giới hạn chưa mở ra đúng cải tiến kế tiếp. |
| Liên kết ví dụ–toán | 7 | Mốc 7 — `L08-6-01` nêu đúng nhiều công thức nhưng sinh viên chưa giải thích được các số hạng, đặc biệt là hệ số chu kỳ và cấu hình DQN. |
| Cân bằng trực giác–chứng minh | 7 | Mốc 7 — `L08-6-01` có kết quả lý thuyết nhưng thiếu hình hoặc lời giải thích vì sao kỳ vọng được giữ và vì sao tham số phân kỳ. |
| Câu hỏi tự kiểm tra | 8 | Mốc 8 — `L08-6-04` có câu khái niệm và áp dụng công thức, nhưng chưa kiểm khả năng vận dụng giả thiết vào tình huống mới. |
