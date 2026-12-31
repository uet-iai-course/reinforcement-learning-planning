# Nhận xét của Claude CLI (thay Codex): mạch 6 "Tổng kết", Bài 08 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-08-deep-q-learning.html` tại `18e5493` cộng thay đổi chưa commit; 7 trang (L08-6-00, L08-6-01, L08-6-02, L08-6-03, L08-6-04, L08-6-05, L08-6-06).
- Điểm: Ý đồ của mạch 8,0; Trả lời câu hỏi trung tâm 7,5; Mạch dẫn dắt 7,5; Bảng phương pháp và giới hạn 7,5; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 7,5; Câu hỏi tự kiểm tra 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`; tiêu chí riêng của mạch "Tổng kết".
- Prompt:

```text
Xem phần "Tổng kết" (mạch 6) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-08-deep-q-learning.html#/6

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

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 7 trang của phần này, đúng thứ tự trình chiếu (L08-6-00, L08-6-01, L08-6-02, L08-6-03, L08-6-04, L08-6-05, L08-6-06), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L08-6-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét mạch 6 "Tổng kết" của Bài 08 (Mạng Q sâu, DQN)

## Kể lại như sinh viên

*Tôi đọc 7 ảnh trang L08-6-00 đến L08-6-06, dùng `mach.md` để đọc chính xác ký hiệu. Tôi coi như đã học mạch 1–5, nhưng chỉ kể những gì tự rút ra được từ mặt trang của mạch này.*

### 1. Ý đồ của phần này

Bài này học giá trị hành động bằng mạng nơ-ron khi quan sát quá lớn, lớn đến mức không thiết kế đặc trưng bằng tay được. Câu hỏi được nhắc lại ở L08-6-03. Phần tổng kết đi qua bốn bước:
- chuỗi phương pháp (L08-6-01): cách làm thô là Q-learning trực tuyến; nó có hai nguồn bất ổn nên dẫn tới DQN; DQN dùng một bước học chung nên dẫn tới bộ tối ưu thích nghi; rồi tới tiền xử lý ảnh;
- hai kết quả chính có giả thiết (L08-6-02);
- câu trả lời cho câu hỏi trung tâm (L08-6-03);
- câu hỏi tự kiểm tra, bài tập và tài liệu (L08-6-04 đến L08-6-06).

Tôi kể được mạch đi từ đâu tới đâu. Có hai chỗ tôi không kể được:
- **Vì sao "một khung thiếu vận tốc" là giới hạn của bộ tối ưu thích nghi**, như mũi tên và ô "Giới hạn" của hàng RMSProp, Adam ở L08-6-01 cho thấy: không rút ra được từ trang chiếu (L08-6-01). Hai việc này không liên quan đến nhau.
- **Thế nào là "hai nguồn bất ổn"**: sơ đồ chỉ ghi tên chung, không nói nguồn nào được cơ chế nào của DQN xử lý. Sơ đồ L08-1-04 ở mở đầu thì có nói. Tôi phải ghép tay "rút đều ↔ mẫu liền nhau" và "mạng mục tiêu ↔ mục tiêu di động" từ L08-6-03.

### 2. Các phương pháp

**Q-learning trực tuyến với mạng**
- *Ý tưởng:* học ngay trên chuyển vừa thu, mục tiêu tính bằng chính mạng đang học.
- *Các bước:* nhận một chuyển, tính mục tiêu bằng θ hiện hành, rồi cập nhật θ. Còn θ được cập nhật thế nào (bước gradient làm nhỏ sai số giữa dự đoán và mục tiêu, không lấy gradient qua mục tiêu): không rút ra được từ trang chiếu (L08-6-01). Cột "Cập nhật" chỉ nói mục tiêu tính bằng tham số nào.
- *Giải được gì:* đây là cách làm thô; giới hạn là "mục tiêu di động; mẫu liền nhau". Hai cụm này nghĩa là gì (dự đoán và mục tiêu cùng dùng θ nên tăng cùng nhau; các mẫu liền nhau kéo tham số chung): không rút ra được từ trang chiếu (L08-6-01).
- *Khác trước ở đâu:* L08-6-02 cho biết hàm tuyến tính là trường hợp riêng của mạng Q. Còn trường hợp riêng với điều kiện gì (không tầng ẩn, đặc trưng cố định): không rút ra được từ trang chiếu (L08-6-02).

**DQN**
- *Ý tưởng:* lấy lô rút đều từ bộ nhớ thay cho chuyển vừa thu; tính mục tiêu bằng θ⁻ thay cho θ.
- *Các bước:* thu chuyển và lưu vào bộ nhớ; rút đều một lô; tính mục tiêu bằng θ⁻; cập nhật θ; thỉnh thoảng đồng bộ ("giữa hai lần đồng bộ", L08-6-03). Hai chỗ không rút ra được từ trang chiếu (L08-6-01, L08-6-03): θ⁻ là tham số của mạng mục tiêu, và đồng bộ là chép θ sang θ⁻ mỗi C bước.
- *Vì sao giải được:* rút đều làm giảm việc học liền các chuyển kề nhau; mạng mục tiêu giữ mục tiêu cố định trong một chu kỳ (L08-6-03).
- *Giới hạn:* không bảo đảm hội tụ (L08-6-03). Tuy vậy ô "Bảo đảm" ở L08-6-01 ghi "mẫu cũ dùng được". Đọc riêng ô này, tôi dễ tưởng DQN có một bảo đảm.
- *Khác trước ở đâu:* L08-6-02 nói Q-learning trực tuyến là trường hợp riêng của DQN. Với điều kiện gì (bộ nhớ một ô, lô một mẫu, C = 1): không rút ra được từ trang chiếu (L08-6-02).

**RMSProp, Adam**
- *Ý tưởng:* mỗi tọa độ có bước riêng.
- *Cách làm:* chia bước cho độ lớn trung bình của gradient từng tọa độ; Adam thêm trung bình trượt m và hiệu chỉnh độ chệch; RMSProp là trường hợp riêng của Adam. Không rút ra được từ trang chiếu (L08-6-01).
- *Vì sao cần:* để chữa giới hạn "một bước học chung" của DQN.
- *Bảo đảm:* "không thêm". Ý "bộ tối ưu không đổi mục tiêu và dữ liệu, nên trọng số vẫn tăng trên mảnh hai trạng thái" thì phải tự suy ra.

**Tiền xử lý (chồng khung, cắt thưởng)**
- *Ý tưởng:* đưa bốn khung chồng vào mạng để có thông tin chuyển động; cắt phần thưởng.
- *Vì sao cắt thưởng* (điểm giữa các trò khác thang đo): không rút ra được từ trang chiếu (L08-6-01).
- *Giới hạn:* "chưa Markov; đổi bài toán". "Đổi bài toán" đổi cái gì (chính sách tối ưu có thể đổi; khi mất một lượt chơi thì Z = 1): không rút ra được từ trang chiếu (L08-6-01).

### 3. Công thức chính

Cả mạch không có công thức hiển thị nào. Mục tiêu DQN và hàm mất mát TD là hai công thức trung tâm của bài, nhưng không xuất hiện. Vì vậy tôi không kể lại được từ mạch này mỗi số hạng của quy tắc cập nhật đo gì. Các ký hiệu rời rạc trên trang:
- **θ** (L08-6-01): tham số mạng đang học. Rõ.
- **θ⁻** (L08-6-01, L08-6-02): trang không nói đây là tham số mạng mục tiêu. Tôi phải ghép với L08-6-03.
- **γ > ½** (L08-6-02): γ là hệ số chiết khấu. Vì sao ngưỡng là ½ (mục tiêu 2γw lớn hơn w): không rút ra được từ trang chiếu (L08-6-02).
- **w₀ ≠ 0** và "mảnh hai trạng thái" (L08-6-02): w₀ là gì, mảnh gồm những gì: không rút ra được từ trang chiếu (L08-6-02).
- **"hệ số chu kỳ lớn hơn 1"** (L08-6-02): nhân cái gì, chu kỳ dài bao nhiêu, có đúng với mọi C không: không rút ra được từ trang chiếu (L08-6-02).
- **p** (L08-6-04): "động lực p". Rõ.
- **"độ chệch dương"** (L08-6-06): khái niệm mới, lần đầu xuất hiện trong bài, lại nằm trên trang tài liệu tham khảo. Vì sao phép cực đại làm mục tiêu chệch lên: không rút ra được từ trang chiếu (L08-6-06).

**Những chỗ cần sửa trước hết:** L08-6-01 (lỗi logic của chuỗi, ô "Bảo đảm", cột "Cập nhật"), L08-6-02 (điều kiện của các trường hợp riêng, ký hiệu w₀ và θ⁻, cột "Lý do"), L08-6-06 (độ chệch dương).

---

## Nhận xét từng trang

### L08-6-00: trang tiêu đề mạch
- Đủ 5 cụm, mỗi cụm là kiến thức thu được sau mạch. Đạt.
- **Điểm trừ (Mạch dẫn dắt, văn phong):** cụm "việc bộ tối ưu và chồng khung làm và không làm" là cụm cụt, không nói làm gì. Sửa thành "bộ tối ưu và chồng khung không gỡ bộ ba bất ổn".
- Cụm "chuỗi trường hợp riêng từ bảng Q đến DQN" hứa một nội dung mà phần sau chỉ trả bằng một dòng nén (xem L08-6-02).

### L08-6-01: Tổng kết: bốn phương pháp
Mặt tốt: có sơ đồ neo, bảng đủ năm cột (Phương pháp, Cập nhật, Dữ liệu, Bảo đảm, Giới hạn), không dùng số của ví dụ.

Điểm trừ:
1. **Mạch dẫn dắt, Bảng phương pháp và giới hạn.** Chuỗi nối tiếp "Bộ tối ưu thích nghi → Tiền xử lý ảnh Atari" có ô nét đứt "một khung thiếu vận tốc". Hàng RMSProp, Adam cũng ghi giới hạn này. Đây không phải giới hạn của bộ tối ưu mà của DQN khi đầu vào là ảnh. Mạch 4 tự kết luận rằng giới hạn của bộ tối ưu là "bộ ba bất ổn còn nguyên" (L08-4-05).
   *Sửa:* vẽ hai nhánh tách từ DQN. Nhánh lên tới bộ tối ưu, nhãn "một bước học chung". Nhánh xuống tới tiền xử lý, nhãn "một khung thiếu vận tốc". Hàng RMSProp, Adam ghi giới hạn "bộ ba còn nguyên". Nếu đổi, sửa cả sơ đồ L08-1-04 cho khớp.
2. **Bảng phương pháp và giới hạn.** Ô "Bảo đảm" của DQN ghi "mẫu cũ dùng được". Đây là một tính chất có điều kiện, không phải bảo đảm, và trái giả thiết bắt buộc "DQN không có bảo đảm hội tụ tổng quát".
   *Sửa:* ghi "không". Tính chất mẫu cũ và giả thiết của nó đã nằm ở bảng kết quả (L08-6-02).
3. **Bảng phương pháp và giới hạn.** Cột "Cập nhật" chỉ nêu tham số dùng để tính mục tiêu, không nêu quy tắc cập nhật θ.
   *Sửa:* sửa chữ trong ô ("mục tiêu theo θ đang học" và "mục tiêu theo θ⁻") và đặt công thức cập nhật lên một trang riêng (phương án B ở dưới), không kéo dài ô.
4. **Bảng phương pháp và giới hạn.** Giới hạn "đổi bài toán" là cụm cụt.
   *Sửa:* "chưa Markov; đổi chính sách tối ưu".
5. **Bảng phương pháp và giới hạn.** Giới hạn mở về phía bài sau (cực đại làm mục tiêu chệch lên) không có trên sơ đồ lẫn bảng; nó bị đẩy xuống L08-6-06.
   *Sửa:* thêm một ô nét đứt "cực đại chệch lên" ở mép phải sơ đồ, mũi tên ra ngoài ghi "bài tiếp theo", không nêu tên bài.
6. **Mạch dẫn dắt.** Các khối không ghi vai trò.
   *Sửa:* ghi nhãn nhỏ trên mỗi khối: "bài toán", "cách làm thô", "thuật toán chính", "cải tiến". Khối DQN chia hai ô con "bộ nhớ phát lại" và "mạng mục tiêu"; ô "mẫu liền nhau" chỉ vào ô bộ nhớ, ô "mục tiêu di động" chỉ vào ô mạng mục tiêu, giống L08-1-04.

Mật độ: bảng ước khoảng 80–82 âm tiết, đã sát trần 80. Mọi phần thêm vào phải là nhãn hình ≤ 5 âm tiết hoặc thay chữ cũ.

### L08-6-02: Tổng kết: kết quả chính
1. **Văn phong, Liên kết ví dụ–toán.** Dòng "Trường hợp riêng: bảng Q, hàm tuyến tính của mạng Q; Q-learning trực tuyến của DQN." có ba vấn đề:
   - "Trường hợp riêng:" không thuộc danh sách nhãn được phép;
   - câu là cụm cụt;
   - mất điều kiện mà tác giả yêu cầu (mạng Q **không tầng ẩn**, đặc trưng cố định; x(o) = e_o cho bảng Q; N = |B| = N_start = F = C = 1 cho Q-learning trực tuyến).

   *Sửa:* thay bằng hình bậc thang (mô tả ở phương án B). Nhãn hình ≤ 5 âm tiết không tính vào số đếm, nên dòng này còn giải phóng khoảng 16 âm tiết.
2. **Cân bằng trực giác–chứng minh.** Ô Lý do "hành động là đối số; bước kế lấy cực đại" quá nén.
   *Sửa:* "mục tiêu chỉ là hàm của phần tiếp nối; bước kế lấy cực đại, không lấy hành động của hành vi".
3. **Liên kết ví dụ–toán.** Ở hàng 2, w₀, "mảnh hai trạng thái" và "hệ số chu kỳ" không có nghĩa trên trang. Hàng này cũng thiếu "với mọi C", mà đó là ý then chốt: đồng bộ thưa đến mấy cũng không cứu.
   *Sửa:* vẽ hình nhỏ hai nút "s₁: w", "s₂: 2w", mũi tên tím "mục tiêu γ·2w⁻", nhãn "w₀: trọng số đầu". Ô Kết quả ghi "…không ngăn phân kỳ, mọi C". Ô Lý do ghi "nhãn đứng yên trong chu kỳ, đồng bộ đẩy nhãn lên: hệ số chu kỳ lớn hơn 1".
4. Ô "kỳ vọng mục tiêu mẫu cũ không tùy hành vi" thiếu hư từ, đọc như cụm cụt. Nên ghi "…trên mẫu cũ không phụ thuộc hành vi".

Mật độ: hiện khoảng 81 âm tiết. Bỏ dòng trường hợp riêng thì đủ chỗ cho ba sửa đổi trên, vẫn khoảng 80.

### L08-6-03: Tổng kết: vấn đề trung tâm
Mặt tốt: câu hỏi khớp nguyên văn L08-1-10; có câu "DQN vẫn không bảo đảm hội tụ"; mạng mục tiêu được nói đúng là "giữ mục tiêu cố định giữa hai lần đồng bộ".

Điểm trừ (Trả lời câu hỏi trung tâm):
1. "gần Markov" mâu thuẫn với L08-6-01 ("chưa Markov") và L08-1-09 ("bốn khung chưa bảo đảm Markov"), lại là khẳng định không có cơ sở trên trang. Sửa thành "chưa bảo đảm Markov".
2. "Rút đều từ bộ nhớ giảm học liền chuyển kề nhau" thiếu điều kiện để mẫu cũ dùng được (Markov, động lực cố định). Câu chữ cũng vụng.
   *Sửa:* "Rút đều giảm tương quan, đúng khi Markov và động lực cố định." Câu này cũng giữ đúng giả thiết rằng bộ nhớ không tạo dữ liệu độc lập: nó chỉ *giảm* tương quan.
3. "Phép thử loại bỏ ủng hộ hai cơ chế" thiếu điều kiện thực nghiệm (năm trò Atari, điểm kiểm định cao nhất). Lý do không bảo đảm hội tụ cũng không được nêu.
   *Sửa:* "Trên năm trò Atari, phép thử loại bỏ ủng hộ hai cơ chế; ba yếu tố bất ổn còn đủ."
4. Câu trả lời không có nhãn kết luận. Nên mở bằng "Kết luận:" để tách khỏi câu hỏi.

Mật độ: hiện khoảng 79. Bốn câu viết lại ở trên giữ được khoảng 78.

### L08-6-04: Tổng kết: câu hỏi tự kiểm tra
Mặt tốt: câu 2, 3, 4 là câu vận dụng, mỗi câu kiểm đúng một giả thiết (động lực cố định, Markov, "với mọi C").

Điểm trừ (Câu hỏi tự kiểm tra):
1. Câu 1 chỉ hỏi nhắc lại một hệ quả.
2. Không câu nào kiểm mạch 4–5 (bộ tối ưu, cắt thưởng).
3. Không câu nào kiểm phân biệt then chốt "bước kế lấy cực đại".

*Sửa, vẫn giữ 4 mục:*
- Thay câu 1 bằng: "Thay SGD bằng Adam, trọng số trên mảnh hai trạng thái có thôi tăng không?"
- Có thể thay câu 2 bằng: "Nếu mục tiêu dùng hành động kế đã ghi trong mẫu thay cho phép cực đại, mẫu cũ còn cho đúng kỳ vọng của mục tiêu không?"
- Nếu muốn kiểm cắt thưởng: "Một trò có thưởng +1 và +100. Sau khi cắt, chính sách tối ưu có thể đổi không?"

### L08-6-05: Bài tập về nhà
Đạt. Số bài tập là tham chiếu tới ghi chú, đã dùng ở các trang bài tập, nên không phải mã nội bộ.

### L08-6-06: Tài liệu tham khảo
1. **Mạch dẫn dắt.** Khái niệm mới "độ chệch dương" xuất hiện lần đầu ở đây: sau bài tập về nhà, trên trang tài liệu tham khảo, không có trực giác. Ranh giới với Bài 09 cho phép nêu nó như một giới hạn mở, nhưng chỗ đặt nên là sơ đồ, bảng hoặc trang công thức, và cần kèm một mệnh đề lý do.
   *Sửa (phương án B):* chuyển dòng này sang trang chuỗi trường hợp riêng, gắn vào số hạng cực đại: "cực đại trên các ước lượng có nhiễu thường lớn hơn cực đại của giá trị thật, nên mục tiêu chệch lên; giới hạn này còn mở".
2. **Văn phong (nhỏ).** "Notebook", "CartPole", "Lunar Lander", "Flappy Bird" không được giải thích ở lần đầu dùng. Có thể ghi "Sổ tay mã (notebook): DQN trên ba môi trường CartPole, Lunar Lander, Flappy Bird."
3. Chi tiết nhỏ: kiểm lại vì sao dẫn Sutton–Barto §7.3. Mục này là học n bước khác chính sách. Nếu dẫn để đối chiếu với ý "không cần tỉ số lấy mẫu quan trọng" thì giữ.

---

## Kiểm trình tự NT-RL-14 cho cả bài (mười bước)

| Bước | Yêu cầu | Trang | Kết quả |
|---|---|---|---|
| 1 | Bài toán, có giới hạn của Bài 07 | L08-1-05, L08-1-06; bộ ba bất ổn ở L08-1-02 | Đạt |
| 2 | Ví dụ chung (xe đua, γ = ½, α = ¼, mạng không tầng ẩn) | L08-1-07 | Đạt; α = ¼ chỉ xuất hiện từ L08-2-08 (lệch nhỏ) |
| 3 | Ứng dụng có nguồn | L08-1-09 (Mnih và cộng sự 2015) | Đạt |
| 4 | Tính chất | Mạng Q, trường hợp riêng, hàm mất mát TD (L08-2-01 → L08-2-07); hai nguồn bất ổn đo bằng số sau cách làm thô (L08-2-11, L08-2-12, đúng thiết kế); bộ nhớ, mạng mục tiêu, mệnh đề mẫu cũ (L08-3-01 → L08-3-07) | Đạt |
| 5 | Ý tưởng kèm một cập nhật tính tay | L08-2-08, L08-3-08 | Đạt |
| 6 | Listing có hàm con, ngay sau là chạy tay hiện dần | L08-2-09 → L08-2-10; L08-3-09, L08-3-10 → L08-3-11 | Đạt |
| 7 | Cài đặt (không mã) | L08-3-13 | Lệch nhỏ: L08-3-12 (trường hợp riêng) chen giữa chạy tay và cài đặt |
| 8 | Đánh giá: hội tụ, chệch–phương sai, chi phí | Chi phí L08-3-15; phép thử loại bỏ L08-3-16; bộ ba bất ổn và mảnh hai trạng thái L08-3-17 → L08-3-19 | **Thiếu độ chệch** ở mạch 3; ý này chỉ xuất hiện ở L08-6-06 |
| 9 | Cải tiến đi vòng rút gọn (giới hạn bằng số → ý tưởng → chỗ đổi → chạy tay → kết quả) | Mạch 4: L08-4-01 → L08-4-05; mạch 5: L08-5-01 → L08-5-05 | Mạch 4 đạt; ở L08-5-01 giới hạn nêu bằng hình, không có con số đo |
| 10 | Câu hỏi và bài tập mỗi mạch; bài tập tổng hợp có lời giải ở cuối mạch nội dung cuối | L08-2-14/15, L08-3-20/21, L08-4-06/07, L08-5-06/07/08 | Đạt |
| Tổng kết | Sơ đồ neo, bảng phương pháp, trả lời câu hỏi trung tâm, tự kiểm tra (TB32) | L08-6-01 → L08-6-04 | Đủ thành phần; lệch ở chuỗi cải tiến và chỗ đặt độ chệch dương |

Các lệch ngoài mạch 6 (α, L08-3-12, L08-5-01) chỉ ghi nhận, không tính vào điểm. Hai lệch tính vào "Mạch dẫn dắt" của phần này:
- chuỗi "bộ tối ưu → tiền xử lý" thiếu lý do (L08-6-01);
- độ chệch dương xuất hiện lần đầu sau bài tập về nhà (L08-6-06), trong khi nó thuộc bước đánh giá.

**Ranh giới và giả thiết:**
- Không định nghĩa lại nội dung của Bài 06–07. Đạt.
- Không nêu DQN kép, dueling hay phát lại ưu tiên. Đạt.
- "Không bảo đảm hội tụ" và "mạng mục tiêu giữ mục tiêu cố định trong chu kỳ": đúng ở L08-6-03, nhưng ô "Bảo đảm: mẫu cũ dùng được" ở L08-6-01 có thể làm hiểu sai.
- Bộ nhớ không tạo dữ liệu độc lập: không bị nói sai, nhưng chưa nói ra.
- Số liệu Atari: mạch này không dùng số (đúng TB32), nhưng câu về phép thử loại bỏ thiếu điều kiện thực nghiệm.

---

## Đề xuất trình bày lại

Cả bài hiện có 72 trang (10 + 16 + 22 + 8 + 9 + 7), tức đã ở trần. Hai phương án dưới đây đều giữ 7 trang.

### Phương án B (khuyên dùng): đổi chức năng trang, không thêm trang

1. **L08-6-00:** sửa cụm thứ tư như đã nêu.
2. **L08-6-01 "Tổng kết: bốn phương pháp".** Sơ đồ:
   - nhãn vai trò trên các khối;
   - DQN có hai ô con, mỗi ô nhận một ô nét đứt nguồn bất ổn;
   - từ DQN tách hai nhánh cải tiến;
   - một dải nền nhạt sau DQN và hai cải tiến, nhãn "vẫn đủ ba yếu tố";
   - ô nét đứt "cực đại chệch lên" ở mép phải, mũi tên ra "bài tiếp theo".

   Bảng (khoảng 80 âm tiết):

   | Phương pháp | Cập nhật | Dữ liệu | Bảo đảm | Giới hạn |
   |---|---|---|---|---|
   | Q-learning trực tuyến | mục tiêu theo θ đang học | chuyển vừa thu | không | mục tiêu di động; mẫu liền nhau |
   | DQN | mục tiêu theo θ⁻ | lô rút đều | không | một bước học chung; một khung thiếu vận tốc |
   | RMSProp, Adam | bước riêng từng tọa độ | như DQN | không thêm | bộ ba còn nguyên |
   | tiền xử lý | như DQN | bốn khung chồng, thưởng cắt | không thêm | chưa Markov; đổi chính sách tối ưu |

3. **L08-6-02 mới, "Tổng kết: chuỗi trường hợp riêng".**
   - Hai công thức hiển thị:
     - mục tiêu $y_i=R_i+\gamma(1-Z_i)\max_{a'}Q_{\theta^-}(O'_i,a')$, với nhãn (1) thưởng, (2) mặt nạ kết thúc, (3) cực đại theo mạng mục tiêu θ⁻;
     - cập nhật $\theta\leftarrow\theta+\tfrac{\alpha}{|B|}\sum_{i\in B}(y_i-Q_\theta(O_i,A_i))\nabla_\theta Q_\theta(O_i,A_i)$, với nhãn (4) sai số TD; B rút đều từ bộ nhớ.
   - Hình bậc thang bốn khối từ trên xuống: DQN → Q-learning trực tuyến với mạng → Q-learning bán gradient tuyến tính → Q-learning bảng.
   - Nhãn mũi tên: "N = |B| = N_start = F = C = 1"; "bỏ tầng ẩn" (trong khối ghi thêm "đặc trưng x(o) cố định"); "x(o) = e_o".
   - Mỗi nhãn có một mũi tên mảnh chỉ vào số hạng bị thay: C = 1 làm θ⁻ thành θ; |B| = 1 làm tổng thành chuyển vừa thu; bỏ tầng ẩn làm ∇Q thành x(o).
   - Một câu: "Mỗi bậc là trường hợp riêng của bậc trên."
   - "Lưu ý:" về độ chệch dương, gắn vào số hạng (3).
   - Khoảng 60 âm tiết, một phần tử mới (độ chệch dương).

   Trang này trả đúng lời hứa "chuỗi trường hợp riêng" và cho sinh viên kể lại từng số hạng của quy tắc cập nhật.
4. **L08-6-03 "Tổng kết: kết quả chính":** bảng hai hàng viết lại như ở mục L08-6-02 phía trên, kèm hình nhỏ mảnh hai trạng thái (khoảng 80 âm tiết).
5. **L08-6-04 "Tổng kết: vấn đề trung tâm":** giữ hộp câu hỏi, thêm "Kết luận:" và bốn câu có điều kiện như ở mục L08-6-03 phía trên (khoảng 78).
6. **L08-6-05:** câu hỏi tự kiểm tra đã thay.
7. **L08-6-06 "Bài tập về nhà và tài liệu tham khảo":** bảng bài tập chỉ ghi số mạch, cùng danh sách tài liệu. Bỏ "Lưu ý" vì đã chuyển đi. Khoảng 70 âm tiết.

### Phương án A (tối thiểu, giữ chức năng 7 trang)
- Sửa các ô bảng ở L08-6-01 và vẽ hai nhánh.
- Ở L08-6-02, thay dòng "Trường hợp riêng:" bằng hình bậc thang nhỏ, không công thức, và sửa ba ô của bảng.
- Sửa bốn câu ở L08-6-03 và câu 1 ở L08-6-04.
- Ở L08-6-06, thêm mệnh đề lý do cho độ chệch dương. Chỗ đặt vẫn là một điểm yếu nhỏ.

---

## Câu hỏi cho tác giả

1. TB32 viết sơ đồ neo là "chuỗi bài toán → thuật toán chính → cải tiến". Sơ đồ có hai nhánh cải tiến tách từ DQN có được coi là đúng luật không? Nếu luật buộc vẽ chuỗi thẳng thì lỗi ở L08-6-01 chỉ sửa được ở cột "Giới hạn" của bảng. Điểm trừ phần sơ đồ khi đó không tính.
2. TB32 cấm dùng số của ví dụ trong Tổng kết, nên không thể nhắc κ₂ = 39/32 làm trực giác cho "mạng mục tiêu không ngăn phân kỳ". Tôi không trừ điểm vì thiếu số. Trực giác được đề xuất bằng lời ("nhãn đứng yên, đồng bộ đẩy nhãn lên"). Tác giả có muốn giữ cách này không?

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: kể được mục đích và chuỗi phương pháp từ L08-6-01 và L08-6-03, nhưng cách mỗi phương pháp chạy và nghĩa của các nhãn giới hạn phải dựa vào kiến thức ngoài trang. |
| Trả lời câu hỏi trung tâm | 7,5 | Giữa mốc 7 và 8: có điều kiện cho mạng mục tiêu và có câu "không bảo đảm hội tụ", nhưng "gần Markov" sai, rút đều thiếu điều kiện Markov và động lực cố định, phép thử loại bỏ thiếu điều kiện thực nghiệm (L08-6-03). |
| Mạch dẫn dắt | 7,5 | Giữa mốc 7 và 8: các trang đúng thứ tự TB32, nhưng chuỗi "bộ tối ưu → tiền xử lý" thiếu lý do (L08-6-01) và độ chệch dương xuất hiện lần đầu sau bài tập về nhà (L08-6-06). |
| Bảng phương pháp và giới hạn | 7,5 | Giữa mốc 7 và 8: đủ cột và hàng, nhưng giới hạn của hàng RMSProp, Adam đặt nhầm, ô "Bảo đảm" của DQN dễ đọc thành có bảo đảm, giới hạn "đổi bài toán" cụt, và thiếu giới hạn mở (L08-6-01). |
| Liên kết ví dụ–toán | 7,5 | Giữa mốc 7 và 8: θ, γ, p có nghĩa, nhưng θ⁻, w₀, "mảnh hai trạng thái", "hệ số chu kỳ" không có nghĩa trên trang và không có công thức cập nhật nào để kể từng số hạng (L08-6-01, L08-6-02). |
| Cân bằng trực giác–chứng minh | 7,5 | Giữa mốc 7 và 8: hai kết quả có cột Lý do, nhưng lý do quá nén ("hành động là đối số") hoặc chỉ nhắc lại kết luận ("hệ số chu kỳ lớn hơn 1"), không kèm trực giác (L08-6-02). |
| Câu hỏi tự kiểm tra | 8,5 | Giữa mốc 8 và 9: ba câu vận dụng kiểm đúng từng giả thiết, nhưng câu 1 chỉ nhắc lại và chưa có câu nào cho bộ tối ưu, cắt thưởng hay phép cực đại (L08-6-04). |
