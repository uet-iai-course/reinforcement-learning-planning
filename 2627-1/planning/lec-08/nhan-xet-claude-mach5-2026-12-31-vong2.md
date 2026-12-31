# Nhận xét của Claude CLI (thay Codex): mạch 5 "Tiền xử lý quan sát Atari", Bài 08 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-08-deep-q-learning.html` tại `fe37b43`; 9 trang (L08-5-00, L08-5-01, L08-5-02, L08-5-03, L08-5-04, L08-5-05, L08-5-06, L08-5-07, L08-5-08).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach5-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,0; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 7,5; Trực quan hóa 8,0; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 8,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,50).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Tiền xử lý quan sát Atari" (mạch 5) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-08-deep-q-learning.html#/5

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

Trước khi góp ý, hãy đóng vai một sinh viên lần đầu học phần này, chỉ đọc mặt trang (ảnh và chữ trên trang), và viết mục **Kể lại như sinh viên**:
1. Ý đồ của phần này: vấn đề gì, vì sao cần giải quyết, phần này đi từ đâu tới đâu (2–3 câu).
2. Với mỗi phương pháp hoặc thuật toán xuất hiện: ý tưởng trong một câu; nó làm gì, kể bằng lời từng bước, không công thức; vì sao nó giải được vấn đề đã nêu; nó khác phương pháp trước ở đâu.
3. Với mỗi công thức chính xuất hiện: mỗi thành phần đo gì và làm gì với kết quả, kể bằng lời, chỉ từ mặt trang (ảnh và chữ trên trang).
Chỗ nào mặt trang (ảnh và chữ trên trang) không đủ để kể lại, ghi "không rút ra được từ trang chiếu" kèm mã trang. Đó là những chỗ cần sửa trước hết; đề xuất phải giúp sinh viên tự kể lại được ý đồ, ý tưởng và cách thuật toán chạy một cách trực quan.

---
Ảnh đính kèm là 9 trang của phần này, đúng thứ tự trình chiếu (L08-5-00, L08-5-01, L08-5-02, L08-5-03, L08-5-04, L08-5-05, L08-5-06, L08-5-07, L08-5-08), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L08-5-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Báo cáo: Mạch 5 "Tiền xử lý quan sát Atari" (L08-5-00 … L08-5-08), bản sau chỉnh sửa

Tôi đã đọc 9 ảnh trong `trang/`, `mach.md`, `cac-mach-khac.md` và `nhan-xet-truoc.md`, và tính lại mọi con số trong mạch. Các số đều đúng: $\tfrac{47}{32}$, $\tfrac{79}{32}$, bảng $q_*$ gốc và bảng sau khi cắt, $\tfrac32$, $\tfrac{65}{32}$, $-\tfrac{49}{16}$, $-\tfrac{41}{64}$, $\tfrac{25}{64}$, $-\tfrac{177}{64}$, $\tfrac{39}{32}<\tfrac{81}{64}$.

---

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Đến mạch 4, DQN nhận một quan sát. Trên Atari, một khung ảnh không cho biết bóng đang bay lên hay bay xuống, nên hai trạng thái cần xử lý khác nhau lại cho mạng cùng một đầu vào (L08-5-01). Mạch đưa vào chồng bốn khung có thứ tự để giữ hướng bay (L08-5-02). Sau đó mạch ghép chồng khung và việc cắt phần thưởng về ±1 vào listing DQN (L08-5-03), chạy tay (L08-5-04) và chỉ ra trên xe đua rằng cắt phần thưởng làm đổi tập chính sách tối ưu (L08-5-05). Mạch kết thúc bằng câu hỏi và bài tập tổng hợp có lời giải.

Hai chỗ **không rút ra được từ trang chiếu**:
- **L08-5-01:** vì sao "Mệnh đề 08.9 không áp". Trang mệnh đề ở mạch 3 (L08-3-06) chỉ ghi "Mệnh đề.", không có số 08.9, nên sinh viên không biết đang nói tới mệnh đề nào. Trang cũng không nói rõ giả thiết nào bị vi phạm (quan sát Markov), và không có con số nào cho thấy tỉ lệ bóng lên, bóng xuống trong bộ nhớ "tùy hành vi".
- **L08-5-03:** con số $-\tfrac{193}{16}$ "khoảng sáu lần" đã có. Nhưng trang không nói vì sao sai số gấp sáu lần là có hại, và câu sau ("điểm các trò chênh nhiều bậc") nói chuyện giữa các trò, không nối với con số trong một lô. Sinh viên vừa học ở mạch 4 rằng bước đầu của Adam là α nhân dấu của $g$, không phụ thuộc thang gradient, nên sẽ hỏi: đã có Adam thì cắt phần thưởng để làm gì?

### 2. Các phương pháp

**a) Chồng khung (L08-5-02)**
- *Ý tưởng:* đưa vào mạng $L$ khung gần nhất, giữ đúng thứ tự, thay cho một khung.
- *Cách làm:* giữ một hàng $L$ khung đã xử lý. Mỗi bước, khung mới vào cuối hàng, khung cũ nhất bị bỏ (hình L08-5-04 vẽ rõ). Cả hàng là đầu vào của mạng.
- *Vì sao giải được vấn đề:* bóng bay xuống và bóng bay lên khác nhau ở thứ tự các vị trí. Chồng khung giữ thứ tự nên hai đường bay thành hai đầu vào khác nhau. Ảnh trung bình mất thứ tự (hình có dấu ≠ và dấu =).
- *Khác phương pháp trước:* $L=1$ là DQN cũ.
- **Không rút ra được từ trang chiếu:**
  - Ví dụ cho câu "có thể thiếu tin cũ hơn: chưa bảo đảm Markov" (L08-5-02).
  - Bước "kết quả": quay lại hai trạng thái ở L08-5-01 để thấy giờ mạng cho được hai giá trị $q$ khác nhau (L08-5-04).

**b) DQN với tiền xử lý Atari (listing L08-5-03)**
- *Ý tưởng:* giữ nguyên DQN, chỉ thay quan sát bằng chồng khung và lưu phần thưởng đã cắt.
- *Các bước kể bằng lời:*
  - Đầu lượt, xử lý khung đầu và lập chồng.
  - Mỗi bước: chọn hành động ε-tham lam theo chồng khung, rồi giữ hành động trong 4 khung thô.
  - Lấy cực đại hai khung thô cuối, đổi kênh, thu nhỏ về 84×84, đẩy khung đó vào chồng.
  - Lưu mẫu với phần thưởng đã cắt, rồi làm bước tối ưu như DQN.
- **Không rút ra được từ trang chiếu (L08-5-03):**
  - "Chồng khung của lượt mới" được lập thế nào khi mới có một khung (dòng 1 và 2.3).
  - $R$ là thưởng của khung nào trong 4 khung thô.
  - "Kênh độ sáng Y" là gì.
  - "Mất một lượt chơi" khác "lượt" ở đâu: chữ "lượt" trong học phần đã là episode.
- **L08-5-04, cũng không rút ra được:** vì sao phải lấy cực đại hai khung. Hình có vẽ bóng nhấp nháy (khung thô thứ 3 không có bóng), nhưng khung thô cuối vẫn có bóng. Lấy riêng khung cuối cũng đủ, nên hình không cho thấy cần phép cực đại.

**c) Cắt phần thưởng (L08-5-03, L08-5-04, L08-5-05)**
- *Ý tưởng:* chỉ giữ dấu của phần thưởng.
- *Cách làm:* dương thành 1, âm thành −1, lưu bản đã cắt. Phần bootstrap vẫn cộng như cũ: $y(\tau_0)=\tfrac{47}{32}>1$ (L08-5-04).
- *Vì sao cần:* chỉ hiểu được một nửa (xem mục 1).
- *Cái giá:* trên xe đua, sau khi cắt, ở Mát chậm và nhanh hòa nhau. Luôn chậm cũng thành tối ưu nhưng theo thưởng gốc thì mất $\tfrac32$ (L08-5-05). Đoạn này kể lại được trọn vẹn.
- *Chỗ phải đoán:* phần thưởng 0 có giữ nguyên không. Trang không nói, dù xe đua không có thưởng 0.

### 3. Các công thức chính

- **$\varphi_t=(x_{t-L+1},\dots,x_t)$ (L08-5-02):** (1) là khung cũ nhất, (2) là khung hiện tại, thứ tự mang hướng bay. Kể lại được.
- **$84\cdot84\cdot4=28\,224$ (L08-5-02):** số đầu vào của mạng, đã gặp ở L08-1-05. Kể lại được. Chi phí "gấp 4 một khung" không ghi.
- **$(2,1,2,-10)\mapsto(1,1,1,-1)$ (L08-5-04):** thưởng của lượt 1 trước và sau khi cắt. Kể lại được.
- **$y(\tau_0)=1+\tfrac12\cdot\tfrac{15}{16}=\tfrac{47}{32}$ (L08-5-04):**
  - 1 là thưởng đã cắt, $\tfrac12$ là $\gamma$, $\tfrac{79}{32}$ là mục tiêu khi không cắt.
  - $\tfrac{15}{16}$ là $\max(2\cdot\tfrac38;\,2\cdot\tfrac{15}{32})$ tại Nóng theo $\theta^-$. Trang không ghi bước này và không nói $\theta^-$ lấy từ bước $t=4$ của L08-3-11, nên phải đoán một bước.
- **Bellman sau khi cắt (L08-5-05):** 1 là thưởng đã cắt, $\tfrac12$ màu xanh là $\gamma$, hai số $\tfrac12$ trong ngoặc là xác suất (đã có chú thích (1)), 2 là giá trị trạng thái kế. Kể lại được.
- **$v_*(\mathrm M)-v_{\pi_{\mathrm{ch}}}(\mathrm M)=\tfrac72-\tfrac{1}{1-\frac12}$ (L08-5-05):** $\tfrac72$ lấy từ bảng; $\tfrac1{1-\frac12}$ là tổng chiết khấu khi "luôn chậm ở Mát được 1 mỗi bước". Kể lại được.
- **Lời giải L08-5-08:**
  - (a) $\max(\tfrac54;\tfrac{33}{16})$ là $2\theta^-$ tại Nóng, trang không ghi.
  - (c) đã có "bước $-\tfrac{41}{64}$".
  - (e) dùng lại $\kappa_C$ của L08-3-18.
  - Kể lại được, trừ một bước phải đoán ở (a).

---

## Đề xuất lần trước: đã làm gì, làm tốt đến đâu

| Trang | Đề xuất lần trước | Tình trạng |
|---|---|---|
| 5-00 | sửa cụm 4 | Giữ "có thể kém theo thưởng gốc". Chấp nhận được nhờ chữ "có thể". |
| 5-01 | bối cảnh Breakout | **Đã làm tốt** ("Trò đỡ bóng (Breakout)"). |
| 5-01 | vẽ vợt | **Đã làm**, nhưng vợt chỉ có ở khung kế. Hai "khung $x$" không có vợt nên trông khác khung kế. |
| 5-01 | con số cho "không $q$ nào đúng" và "tùy hành vi" (½, ¾) | **Chưa làm.** Thêm "Mệnh đề 08.9", nhưng số 08.9 không có trên trang mạch 3. |
| 5-02 | bỏ vòng tròn "vị trí cũ" trong $x_t$ | **Đã làm.** |
| 5-02 | nhãn Ví dụ / Phi ví dụ | **Chưa làm.** |
| 5-02 | $L=1$ là trường hợp riêng | **Làm một phần.** Có "$L=1$: $\varphi_t=x_t$, như DQN ở mạch trước", nhưng không có chữ "trường hợp riêng", và "mạch trước" là mạch 4 chứ không phải mạch DQN. |
| 5-02 | ví dụ cho "chưa Markov" | **Chưa làm.** Chỉ đổi lời thành "có thể thiếu tin cũ hơn". |
| 5-03 | câu dẫn có con số $\tfrac{193}{16}$ | **Đã làm**, nhưng chưa nối con số với lý do, dùng tên "lô trộn" chưa định nghĩa, và chưa nói 0 giữ nguyên. |
| 5-03 | chỉ tô hai dòng | **Đã làm tốt.** |
| 5-03 | để chi tiết của Mnih nền thường, có nhãn nguồn | **Đã làm.** Chưa có chú thích từng dòng ("Y: ảnh xám"). |
| 5-03 | thêm dòng 2.4 | **Đã làm.** |
| 5-03 | cách lập chồng đầu lượt; nghĩa của $R$; đổi "lượt chơi"; đặt tên hàm CHỮ-HOA | **Chưa làm.** |
| 5-04 | vẽ nội dung khung thô, có nhấp nháy | **Làm một phần.** Bóng nhấp nháy nhưng khung cuối vẫn có bóng, nên phép cực đại không được biện minh. |
| 5-04 | dời nhãn 84×84 khỏi nét mũi tên | **Đã làm.** |
| 5-04 | gộp thành một công thức; $y(\tau_0)=\tfrac{47}{32}$ so với $\tfrac{79}{32}$ | **Đã làm tốt.** Trang còn 2 công thức nội dòng. |
| 5-04 | lượt "kết quả" quay lại L08-5-01; dòng chi phí | **Chưa làm.** |
| 5-05 | chú thích xác suất ½ | **Đã làm tốt.** |
| 5-05 | nêu rõ phép hòa; giải thích $\tfrac1{1-\frac12}$ | **Đã làm tốt** (ô vàng, "Mát hòa", "được 1 mỗi bước"). |
| 5-05 | chuyển dòng $Z$ sang trang thuật toán | **Đã làm.** |
| 5-05 | phi ví dụ "chia cho 10"; hình đồ thị | **Chưa làm.** |
| 5-06 | đổi phương án d để kiểm thông tin thứ tự | **Đã làm**, thêm cả "tập bốn khung". Nhưng câu hỏi có lỗi mới (xem dưới). |
| 5-08 | ghi bước $-\tfrac{41}{64}$ | **Đã làm.** |
| 5-07 | bài tập tổng hợp chạm Adam | **Chưa làm.** |
| 5-08 | vạch cam lạc | Vạch giờ nằm ở dòng (e). Nếu đó là dấu lượt bấm của khung trình chiếu thì bỏ qua. |

Tóm lại, các sửa về listing, chạy tay cắt phần thưởng và trang so sánh làm tốt. Các sửa về **con số cho giới hạn ở L08-5-01**, **khung khái niệm** (nhãn phi ví dụ, ví dụ "chưa Markov", phi ví dụ của cắt phần thưởng) và **bước kết quả của chồng khung** chưa làm.

---

## Kiểm tra trình tự NT-RL-14

**Cả bài:**
1. Bài toán: L08-1-05, 1-06.
2. Ví dụ: L08-1-07.
3. Ứng dụng có nguồn: L08-1-09.
4. Tính chất: mạch 2.
5. Ý tưởng kèm một cập nhật tính tay: L08-3-08.
6. Listing: L08-3-09, 3-10.
7. Chạy tay: L08-3-11.
8. Cài đặt: L08-3-13.
9. Đánh giá: L08-3-14 … 3-19.
10. Cải tiến (mạch 4, mạch 5), rồi bài tập tổng hợp ở cuối mạch 5.

Mạch 5 đứng đúng chỗ: cải tiến thứ hai, có bài tập tổng hợp kèm lời giải.

**Vòng rút gọn trong mạch 5:**

| Bước | Chồng khung | Cắt phần thưởng |
|---|---|---|
| Giới hạn bằng một con số | L08-5-01: có hình, **không có số** | L08-5-03 câu dẫn: $-\tfrac{193}{16}$, gấp sáu lần. Có số nhưng thiếu lý do. |
| Ý tưởng | L08-5-02: tốt | Một vế trong câu dẫn L08-5-03 |
| Chỗ thay đổi (dòng tô) | L08-5-03: tốt | L08-5-03: tốt |
| Chạy tay trên cùng dữ liệu | L08-5-04: ví dụ phụ quả bóng | L08-5-04: xe đua lượt 1, nhưng **lấy lô khác lô ở câu dẫn** (câu dẫn dùng lô L08-3-02, chạy tay dùng bước $t=4$ của L08-3-11) |
| Kết quả hay đánh giá | **Thiếu** bước kết quả; "chưa Markov" không có ví dụ; không có chi phí | L08-5-05: tốt |
| Câu hỏi | L08-5-06: có lỗi lập luận | — |
| Bài tập kèm lời giải | — | L08-5-07, 5-08: tốt |

**Lệch trình tự (điểm trừ "Mạch dẫn dắt"):**
1. L08-5-01 chưa nêu giới hạn bằng một con số.
2. Giới hạn và ý tưởng của cắt phần thưởng dồn vào câu dẫn của trang "Thuật toán". Con số gấp sáu lần không được nối với "chênh nhiều bậc".
3. Câu dẫn L08-5-03 và chạy tay L08-5-04 dùng hai lô khác nhau, nên không đo được "trước khi cắt: gấp sáu lần, sau khi cắt: gấp bao nhiêu".
4. Chồng khung không có bước kết quả.

---

## Kiểm theo các yêu cầu khác của tác giả

- **Khung khái niệm:**
  - *Chồng khung:* có định nghĩa (công thức), ví dụ, phi ví dụ (ảnh trung bình, vi phạm đúng thuộc tính thứ tự), tính chất và liên hệ thực tế. Còn thiếu nhãn "phi ví dụ" và thiếu ví dụ cho tính chất.
  - *Cắt phần thưởng:* định nghĩa chỉ nằm trong chú thích listing ("dương về 1, âm về −1") và **thiếu phi ví dụ**.
- **Trường hợp riêng:** mạch chưa dùng chữ này (L08-5-02).
- **Tên ở lần dùng đầu và câu cụt:**
  - "Mệnh đề 08.9" (L08-5-01).
  - "Lô trộn" (L08-5-03): mạch 3 gọi là "lô rút đều".
  - "kênh độ sáng Y", "lượt chơi", `stack_frames`, `clip_reward` (L08-5-03).
  - Cụm cụt "1 …;" ở L08-5-03.
  - "khoảng sáu lần mẫu thưởng 2" thiếu chữ "sai số của".
- **Mật độ:**
  - L08-5-05 có khoảng 8 ký hiệu nội dòng ($\gamma=\tfrac12$, $v=(2;2)$, $(2;2)$, $v_*$, $\pi_{\mathrm{ch}}$, $\pi_*$, hai số ½ trong chú thích), vượt trần 4.
  - L08-5-03 có hơn một phần tử mới: cắt phần thưởng, cùng các chi tiết cực đại hai khung, Y, mất lượt chơi.
  - L08-5-01 khoảng 39 âm tiết, sát trần 40: thêm chữ thì phải thay chữ.
- **Ranh giới và giả thiết:** không nêu Bài 09; "chồng khung không bảo đảm tính Markov" đúng. Đạt.

---

## Góp ý theo trang (giữ nguyên 9 trang)

**L08-5-01: lỗi lớn nhất còn lại.**
- *Hình đề xuất:*
  - Vẽ vợt ở đáy cả bốn khung.
  - Dưới khung kế của hàng "bay lên", ghi "vợt đứng yên: bóng còn, thưởng 0".
  - Dưới khung kế của hàng "bay xuống", ghi "vợt đứng yên: mất bóng".
  - Cạnh ô "cùng $q_\theta(x)$", thêm một cột nhỏ hai dòng: "bộ nhớ ¼ mẫu bay xuống → mạng học mức ¼ mất bóng; ¾ → ¾".
- *Thay ba gạch đầu dòng* (giữ khoảng 39 âm tiết):
  - "Breakout: hai trạng thái cho cùng khung $x$, nên cùng $\mathbf q_\theta(x)$."
  - "Khung $x$ không Markov, trái giả thiết đầu của Mệnh đề mẫu cũ ở mạch 3."
  - "Mục tiêu trung bình sau $x$ theo tỉ lệ mẫu do hành vi cũ ghi."
- Bỏ số "08.9".

**L08-5-02**
- Đặt nhãn "Ví dụ." cho hai chồng khung và "Phi ví dụ: mất thứ tự" cho cột ảnh trung bình.
- Gạch đầu dòng 1: "$L=1$: $\varphi_t=x_t$; DQN của mạch 3 là trường hợp riêng."
- Gạch đầu dòng 2, thay bằng một ví dụ: "Bóng dời 1 ô sau mỗi 5 khung: bốn khung có thể giống hệt nhau, vẫn thiếu hướng, nên chưa bảo đảm Markov."
- Ghi cạnh $28\,224$: "gấp 4 một khung". Đây là đánh giá chi phí, một dòng.

**L08-5-03**
- Câu dẫn dùng đúng lô sẽ chạy tay ở L08-5-04 (bước $t=4$ của L08-3-11), và nêu lý do:
  > "Chạy tay DQN ở mạch 3, $t=4$: sai số $(2;-\tfrac{175}{16})$, mẫu Quá nhiệt gần như một mình quyết định bước. Bộ tối ưu thích nghi chia theo tọa độ, không theo mẫu. Điểm các trò chênh nhiều bậc, nên DQN cắt phần thưởng: dương về 1, âm về −1, 0 giữ nguyên."
- Dòng 1: "1 khởi tạo như DQN; $x$ ← khung đầu đã xử lý; φ ← chồng khung lặp $x$ bốn lần". Nếu ghi chú dùng cách lập khác thì ghi theo ghi chú. Dòng 2.3 nói theo cùng cách đó.
- Chú thích dòng giữ hành động: "$R$: thưởng gộp của 4 khung thô; $Z=1$ cả khi mất bóng (mất một life), dù trò chưa hết". Ghi theo đúng ghi chú. Cách nói này tránh trùng chữ "lượt" và dùng luôn ví dụ Breakout.
- Dòng cực đại: thay "kênh độ sáng Y" bằng "đổi sang ảnh xám (kênh độ sáng)".
- Đổi tên hàm: CHỒNG-KHUNG, CẮT-THƯỞNG. Chú thích "▷ CẮT-THƯỞNG(r): dấu của r".

**L08-5-04**
- *Hình đề xuất:* trong dải khung thô, bóng chỉ có ở khung thô thứ 3 (tô), **không có ở khung thứ 4** (tô). Thêm nhãn ngắn "nhấp nháy". Như vậy lấy riêng khung cuối thì mất bóng, còn phép cực đại giữ được bóng. Khung thô vẽ màu, khung $x'$ vẽ xám để thể hiện bước đổi sang ảnh xám. Bỏ mũi tên từ "chồng cũ" sang "khung mới $x'$": $x'$ đến từ khung thô, không đến từ chồng cũ.
- Thay dòng $y(\tau_0)$ bằng kết quả trên cả lô, cùng dữ liệu với câu dẫn L08-5-03:
  $$\delta=(1;-\tfrac{31}{16})\ \text{thay cho}\ (2;-\tfrac{175}{16}):\ \text{tỉ lệ từ khoảng }5{,}5\text{ xuống khoảng }2$$
  Ghi kèm $y=(\tfrac{47}{32};-1)$ và $q=(\tfrac{15}{32};\tfrac{15}{16})$, cùng chú thích "$\tfrac{15}{16}=2\theta^-_{\mathrm{nh}}$, $\theta^-$ ở $t=4$ của mạch 3". Như vậy giới hạn đo bằng một con số đi kèm kết quả đo bằng một con số.

**L08-5-05**
- Thêm một câu lý do: "Cắt làm +2 của nhanh bằng +1 của chậm, nên ở Mát hai hành động hòa."
- Thêm phi ví dụ một dòng: "Chia mọi thưởng cho 10: $q_*$ chia 10, $\pi_*$ giữ nguyên."
- Hạ số ký hiệu nội dòng xuống 4: bỏ "$\gamma=\tfrac12$" trong câu dẫn (số ½ màu xanh đã có trong công thức), và viết chú thích (1) bằng lời: "nửa sang Mát, nửa sang Nóng".
- *Hình đề xuất* (nếu thay bảng): đồ thị xe đua thu nhỏ.
  - Mỗi cạnh ghi "gốc → đã cắt": +2→1, +1→1, −10→−1.
  - Nút M và N ghi $v=2$.
  - Hai cạnh rời Mát tô cùng màu, ghi "hòa 2 = 2".

**L08-5-06: lỗi mới, cần sửa.** Với ↓ 2→3→4→5 và ↑ 5→4→3→2, *chỉ khung cuối* (5 so với 2) đã phân biệt được hai đường bay. Vì vậy phương án d đúng vì nội dung khác, không phải "vì giữ thứ tự", và câu hỏi đi ngược thông điệp của L08-5-01. Đề xuất dùng hai cặp đường bay:
- **Cặp 1, cùng khung hiện tại:** ↓ 2→3→4→5 và ↑ 8→7→6→5.
- **Cặp 2, đảo ngược:** ↓ 2→3→4→5 và ↑ 5→4→3→2.
- Hỏi: "Đầu vào nào phân biệt được cả hai cặp?"
  - a. khung hiện tại (sai ở cặp 1)
  - b. ảnh trung bình bốn khung (sai ở cặp 2)
  - c. chồng bốn khung
  - d. chồng hai khung cuối
- Lời giải: "c và d: có ít nhất hai khung và giữ thứ tự, nên hai trạng thái có hai đầu vào khác nhau, điều một khung ở L08-5-01 không làm được." Câu này cũng là bước "kết quả" mà chồng khung đang thiếu.

**L08-5-07, L08-5-08.**
- Dòng (a) nên ghi $\max(2\cdot\tfrac58;\,2\cdot\tfrac{33}{32})$.
- Ở dòng "không cắt", có thể nói lô này chính là lô rút đều ở L08-3-02 ($\theta_{\mathrm{nh}}=-\tfrac{111}{64}$), để sinh viên thấy cùng dữ liệu.
- Tinh chỉnh, không bắt buộc: thêm vào (d) một vế "bước đầu của Adam có cắt và không cắt", để nối với mạch 4.

---

## Điểm trừ theo tiêu chí

- **Ý đồ của mạch:**
  - L08-5-01: vì sao mệnh đề mẫu cũ không áp (không có số mệnh đề trên trang mạch 3, không nêu giả thiết bị vi phạm, không có con số).
  - L08-5-03: con số gấp sáu lần không nối với lý do cắt.
  - *Sửa:* như góp ý ở L08-5-01 và L08-5-03.
- **Hiểu trực quan thuật toán:**
  - L08-5-03: cách lập chồng đầu lượt, nghĩa của $R$, Y, "lượt chơi" chưa rõ.
  - L08-5-04: phép cực đại không được biện minh bằng hình.
- **Mạch dẫn dắt:**
  - L08-5-01: giới hạn không có số.
  - L08-5-03: cắt phần thưởng dồn vào trang thuật toán.
  - L08-5-03 và L08-5-04 dùng hai lô khác nhau.
  - Chồng khung thiếu bước kết quả.
  - L08-5-06: câu hỏi có lời giải sai lý do.
- **Trực quan hóa:**
  - L08-5-04: khung thô cuối vẫn có bóng.
  - L08-5-05: còn chữ và bảng, chưa có hình.
  - L08-5-02: phi ví dụ chưa có nhãn.
- **Liên kết ví dụ–toán:**
  - L08-5-04: $\tfrac{15}{16}$ và nguồn của $\theta^-$ phải đoán.
  - L08-5-08 (a): phải tự nhận ra $2\theta^-$.
  - L08-5-06: các con số không kiểm được điều cần kiểm.
- **Cân bằng trực giác–chứng minh:**
  - L08-5-02: "chưa Markov" không có ví dụ.
  - L08-5-01: "không $q$ nào đúng cho cả hai" không có phép tính.
  - Kết quả cắt phần thưởng (L08-5-05) có cả kiểm tra Bellman lẫn con số: tốt.
- **Từ lý thuyết đến thuật toán:**
  - L08-5-03: các dòng giữ 4 khung, cực đại, Y, $Z$ khi mất lượt chơi không gắn với tính chất nào trên trang.
  - Hai dòng tô thì gắn được, với L08-5-01 và với con số gấp sáu lần.

## Câu hỏi cho tác giả

1. **Ví dụ phụ quả bóng ở L08-5-04.** Ví dụ này được dùng cho một lượt chạy tay bằng hình. Quyết định đã chốt chỉ cho ví dụ phụ "như một hình kết quả, không tính tay". Tác giả có coi L08-5-04 là hình kết quả không? Xe đua quan sát mức nóng đã Markov nên khó dựng phản ví dụ tự nhiên trên đó. Tôi không trừ điểm.
2. **Tên mạch.** Gần nửa mạch là cắt phần thưởng, không phải tiền xử lý quan sát. Tác giả có muốn đổi tên (trang tiêu đề, trang Nội dung L08-1-04, sơ đồ) thành "Tiền xử lý Atari: chồng khung và cắt phần thưởng" không?
3. **Huy hiệu số trang.** Huy hiệu "5 . 1" … "5 . 9" ở góc trang là phần của giao diện trình chiếu. Nó có thuộc lệnh "không có huy hiệu số" không? Tôi không trừ điểm.

---

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8 | Mốc 8: thấy vì sao cần chồng khung và có con số cho cắt phần thưởng, nhưng lý do mệnh đề mẫu cũ không áp (L08-5-01) và lý do cắt (L08-5-03) vẫn cần kiến thức ngoài trang. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: hai dòng tô kể được cả bước lẫn lý do, nhưng lập chồng đầu lượt, $R$, Y (L08-5-03) và phép cực đại hai khung (L08-5-04) vẫn phải đoán. |
| Mạch dẫn dắt | 7,5 | Giữa 7 và 8: listing và trang so sánh đã gọn, nhưng giới hạn ở L08-5-01 chưa có số, cắt phần thưởng dồn vào trang thuật toán với lô khác lô chạy tay, và L08-5-06 có lời giải sai lý do. |
| Trực quan hóa | 8 | Mốc 8: hình L08-5-01, 5-02, 5-04 mang ý chính, nhưng hình nhấp nháy không biện minh được phép cực đại và đánh giá ở L08-5-05 vẫn là bảng và chữ. |
| Liên kết ví dụ–toán | 8,5 | Giữa 8 và 9: hầu hết số hạng có nghĩa và có dòng thay số, chỉ còn $\tfrac{15}{16}=2\theta^-_{\mathrm{nh}}$ (L08-5-04, L08-5-08) phải tự suy ra. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: kết quả về cắt phần thưởng có cả trực giác lẫn kiểm tra, còn "chưa bảo đảm Markov" (L08-5-02) chưa có ví dụ. |
| Từ lý thuyết đến thuật toán | 8 | Mốc 8: dòng chồng khung và dòng cắt thưởng sinh ra từ L08-5-01 và từ con số gấp sáu lần, còn các dòng chi tiết của Mnih ở L08-5-03 không gắn với tính chất nào. |
