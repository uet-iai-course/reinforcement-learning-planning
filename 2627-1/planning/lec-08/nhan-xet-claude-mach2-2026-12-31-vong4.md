# Nhận xét của Claude CLI (thay Codex): mạch 2 "Mạng Q và hai nguồn bất ổn của Q-learning trực tuyến", Bài 08 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-08-deep-q-learning.html` tại `ea05aec`; 16 trang (L08-2-00, L08-2-01, L08-2-02, L08-2-03, L08-2-04, L08-2-05, L08-2-06, L08-2-07, L08-2-08, L08-2-09, L08-2-10, L08-2-11, L08-2-12, L08-2-13, L08-2-14, L08-2-15).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach2-2026-12-31-vong3.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,5; Trực quan hóa 9,0; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: có (trung bình các tiêu chí bắt buộc tăng +0,07).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Mạng Q và hai nguồn bất ổn của Q-learning trực tuyến" (mạch 2) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-08-deep-q-learning.html#/2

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
Ảnh đính kèm là 16 trang của phần này, đúng thứ tự trình chiếu (L08-2-00, L08-2-01, L08-2-02, L08-2-03, L08-2-04, L08-2-05, L08-2-06, L08-2-07, L08-2-08, L08-2-09, L08-2-10, L08-2-11, L08-2-12, L08-2-13, L08-2-14, L08-2-15), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L08-2-02). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét mạch 2 “Mạng Q và hai nguồn bất ổn của Q-learning trực tuyến” (L08-2-00 … L08-2-15), vòng sau chỉnh sửa

Báo cáo đọc theo ảnh. `mach.md` ở L08-2-11 còn ghi trục “trước bước 1, 2, 3”, còn ảnh đã ghi “lần cập nhật 1, 2, 3”. Báo cáo theo ảnh.

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Ở mạch 1, em đã thấy Atari quá lớn cho bảng Q và cho đặc trưng chọn tay. Trên xe đua, hàm $o\,\theta_a$ chỉ cho “luôn chậm” hoặc “luôn nhanh”. Mạch này thay hàm tuyến tính bằng một mạng Q có tầng ẩn tự học đặc trưng. Hai nơ-ron ReLU đã biểu diễn đúng $q_*$.

Sau đó mạch dựng hàm mất mát TD có dừng gradient ở mục tiêu. Mạch chạy Q-learning trực tuyến, tức học từng chuyển ngay khi thu được. Không tầng ẩn thì cách này cho lại đúng số của Bài 07. Cuối cùng, mạch đo bằng số hai nguồn bất ổn đã có ngay với hàm tuyến tính:
- **mục tiêu di động:** $\delta$ đứng yên ở 2;
- **mẫu liền nhau:** sáu chuyển ở Mát làm Nóng đổi sang nhanh.

Trạm dừng L08-2-13 chỉ sang hai cách chữa là “giữ mục tiêu cố định” và “trộn mẫu cũ”.

**Không rút ra được từ trang chiếu (L08-2-13):** vai trò của câu “Nóng chọn nhanh thì dữ liệu sau có Quá nhiệt.” Bản thân sự kiện thì em tự suy được từ hình xe đua ở L08-1-07. Nhưng câu đứng riêng, không có nhãn, không có kết luận. Em không biết đây là nguồn bất ổn thứ ba (“dữ liệu đổi theo chính sách”), là hệ quả của mẫu liền nhau, hay là cơ chế tự sửa giống $\tau_3$. Trang cũng không nói hai nguồn bất ổn liên quan gì tới bộ ba bất ổn đã nhắc ở L08-1-02.

### 2. Các phương pháp

**Mạng Q (L08-2-01 → L08-2-04)**
- **Ý tưởng:** một mạng nhận quan sát và cho giá trị của mọi hành động trong một lần tính. Tầng ẩn thay cho đặc trưng chọn tay; trên Atari, tầng ẩn là tầng tích chập (nhãn hình ở L08-2-01).
- **Cách làm:** quan sát đi qua tầng ẩn thành đặc trưng. Tầng ra tuyến tính nhân đặc trưng với một hàng trọng số cho mỗi hành động. Trên xe đua, $h(1)=(1;0)$ và $h(2)=(0;1)$. Bốn trọng số tầng ra đúng bằng $q_*$, nên tham lam cho $\pi_*$.
- **Khác hàm tuyến tính:** bỏ tầng ẩn và giữ $x(o)$ cố định thì về hàm tuyến tính. Chọn $x(o)=o$ cho phép chạy tay; chọn $x(o)=e_o$ cho bảng Q. Hình lồng ba khung ở L08-2-04 rõ.
- **Ví dụ và phi ví dụ (L08-2-03):** mạng nhận cặp là dạng khác, vì cần $\lvert\mathcal A\rvert$ lần tính. Mạng $\hat v$ là phi ví dụ, vì thiếu giá trị từng hành động.
- **Chỗ phải đoán:**
  - **L08-2-01 và L08-2-04 mâu thuẫn nhau.** Thuộc tính thứ nhất của định nghĩa là “không qua đặc trưng chọn tay”. Nhưng Hệ quả (a) ở L08-2-04 gọi hàm tuyến tính Bài 07, vốn có $x(o)$ chọn trước, là trường hợp riêng của mạng Q. Một trường hợp riêng lại vi phạm định nghĩa, nên em không biết tin vào đâu.
  - **L08-2-01, “khả vi hầu khắp nơi”.** Trang không nói thuộc tính này cần để làm gì; chỉ khi tới L08-2-06 em mới đoán là để lan truyền ngược.
  - **L08-2-02, bốn tham số tầng ẩn.** Khung tầng ẩn ghi “4 tham số” nhưng không hiện giá trị. Em phải tự đọc từ công thức $h(o)$ ra các trọng số $-1$, $+1$ và độ lệch $2$, $-1$.

**Hàm mất mát TD với mục tiêu dừng gradient (L08-2-05 → L08-2-07)**
- **Ý tưởng:** viết cập nhật Q-learning thành một bước hạ gradient của bình phương sai số, trong đó mục tiêu được coi là hằng.
- **Cách làm:**
  - Cùng một mạng được tính hai lần. Lần trên quan sát kế cho mục tiêu: thưởng cộng chiết khấu nhân giá trị lớn nhất, và phần tương lai tắt khi có cờ kết thúc. Lần trên cặp quan sát–hành động cho dự đoán.
  - Vạch sg trong hình chặn gradient đi qua mục tiêu.
  - Gradient còn lại là sai số TD nhân hướng làm tăng dự đoán của hành động đã làm. Trên $\tau_0$, bước là $(0;2)$.
- **Vì sao phải dừng gradient (L08-2-07):** gradient đầy đủ kéo cả nhánh chậm xuống $-\tfrac{17}8$, dù mẫu chỉ có hành động nhanh.
- **Khác Bài 07:** cùng là bán gradient, nhưng được viết thành hàm mất mát để lan truyền ngược tính được. Câu (b) ở L08-2-06 nói rõ: không tầng ẩn thì $\nabla q=x(O_i)$, cộng với lô một mẫu là về bán gradient Bài 07.
- **Chỗ phải đoán (L08-2-05):** câu mở chưa nói vì sao chuyển từ bộ tham số chọn tay ở L08-2-02 sang việc học, cũng chưa nói vì sao cần lô.

**Q-learning trực tuyến với mạng (L08-2-08 → L08-2-10)**
- **Ý tưởng:** mỗi chuyển vừa thu là một lô một mẫu. Mỗi cập nhật tốn hai lần tính xuôi và một lần tính ngược (hình vòng ở L08-2-08).
- **Cách làm:**
  1. Chọn hành động ε-tham lam theo vector giá trị.
  2. Thực hiện hành động, nhận thưởng, quan sát kế, cờ kết thúc và cờ cắt ngắn.
  3. Tính mục tiêu bằng cực đại của vector ở quan sát kế; nếu kết thúc thì mục tiêu chỉ là thưởng.
  4. Đi một bước gradient. Không tầng ẩn thì chỉ tham số của hành động đã làm đổi, theo sai số nhân mức nóng.
  5. Lặp tới khi kết thúc hoặc bị cắt ngắn. Cờ cắt ngắn chỉ dừng lượt, không đổi mục tiêu.
- **Vì sao là cách làm thô:** sau lượt 1, cả Mát và Nóng đều chọn chậm, khác $\pi_*$. Cột cuối của bảng chạy tay cho thấy mục tiêu của $\tau_0$ đổi sau mọi bước.
- **Khớp listing và chạy tay:** khớp. Hai dòng tô ghi rõ phần khác Bài 07.
- **Chỗ cần đoán nhẹ:** listing không nói chỗ nào thực hiện “dừng gradient”. Em phải tự nhận ra rằng $y$ được tính ở dòng 2.3 rồi truyền vào như một hằng.

**Hai nguồn bất ổn (L08-2-11 → L08-2-13)**
- **Mục tiêu di động:** bước học trên $q$ chạm vào tọa độ mà $y$ cũng dùng. Ngoặc “$\tfrac12\cdot2=1$” cho thấy $y$ tăng đúng bằng $q$, nên $\delta$ đứng yên. Phi ví dụ là bảng Q, với mục tiêu giữ bằng 2.
- **Mẫu liền nhau:** đoạn xám của lượt 1 trên hình cũng vượt vạch $\tfrac58$, nhưng ô N đỏ ($\tau_3$) kéo $\theta_{\mathrm{nh}}$ về $-5$. Sáu chuyển chỉ ở Mát thì không có gì kéo lại, và Nóng đổi sang nhanh. Ô vàng “Mát: nhanh, đúng / Nóng: nhanh, sai” cho thấy ngay cái giá phải trả.
- **Cách chữa:** “giữ 2: δ giảm” (L08-2-13), kèm con số $\tfrac74$ ở lời giải L08-2-14.
- **Còn hụt:** câu thứ ba của L08-2-13 (đã nêu ở mục 1). Mũi tên “trộn mẫu cũ” có điểm xám “xen $\tau_3$”, nhưng điểm này nằm trước đường. Hình chưa cho thấy trộn mẫu trong lúc chạy thì làm gì.

### 3. Các công thức chính

| Công thức (trang) | Kể lại bằng lời, chỉ từ mặt trang | Chỗ hụt |
|---|---|---|
| $h(o)$, $Q_\theta(o,a)=u_a^\top h(o)$ (L08-2-02) | $h$ biến mức nóng thành chỉ thị Mát/Nóng; $u_a$ là hàng tầng ra của hành động $a$. Bảng thay số cho $(\tfrac{11}4;\tfrac72)$ và $(\tfrac52;-10)$, bằng $q_*$. | Đủ. Bốn tham số tầng ẩn không ghi số. |
| $\theta_a^\top x(o)$, $x(o)=e_o$, $x(o)=o$ (L08-2-04) | Không tầng ẩn: tích trọng số với đặc trưng cố định. $e_o$ chính là $h(o)$ của trang trước. | Đủ. Mâu thuẫn với thuộc tính (1) ở L08-2-01. |
| $y_i$, $q_i$, $L_B$ (L08-2-05) | Thưởng; chiết khấu; $(1-Z_i)$ tắt tương lai (nhãn “cờ kết thúc”); cực đại ở quan sát kế; $q_i$ là thành phần $A_i$; sg giữ mục tiêu là hằng. | Hệ số $\tfrac12$ chỉ suy ra gián tiếp, vì dòng gradient không còn số 2. Đây là tinh chỉnh. |
| $-\nabla_\theta L_B=\tfrac1{\lvert B\rvert}\sum\delta_i\nabla_\theta q_i$ (L08-2-06) | Sai số TD nhân hướng tăng dự đoán; số hạng qua mục tiêu bằng 0. Thay số ở dòng đầu: $\delta=2$, $\nabla q=(0;1)$, bước $(0;2)$. | Đủ. |
| $\delta(\nabla q-\nabla y)$ (L08-2-07) | Đã kiểm lại: $\mathbf q_\theta(2)=(\tfrac54;1)$, cực đại rơi vào nhánh chậm, $\nabla y=(1;0)$, kết quả $(-\tfrac{17}8;\tfrac{17}8)$. Hình vẽ đúng đầu mũi tên tại $(-\tfrac32;\tfrac{21}8)$. | Đủ. |
| $\theta_{A_t}\leftarrow\theta_{A_t}+\alpha\delta_t\,o_t$ (L08-2-10) | Đã kiểm lại cả bốn hàng: $(0;\tfrac12)$, $(\tfrac58;\tfrac12)$, $(\tfrac58;\tfrac{33}{32})$, $(\tfrac58;-5)$. Cột $y(\tau_0)$ là $\tfrac52$, $\tfrac{21}8$, $\tfrac{97}{32}$, $\tfrac{21}8$. | Đủ. |
| $y=2+\theta_{\mathrm{nh}}$, $q=\theta_{\mathrm{nh}}$ (L08-2-11) | Mục tiêu chứa đúng số hạng của dự đoán với hệ số 1, nên hiệu không đổi. | Đủ. |
| $y=\tfrac{37}{16}$; $\theta_{\mathrm{nh}}\leftarrow\theta_{\mathrm{nh}}+\tfrac14(y-\theta_{\mathrm{nh}})$ (L08-2-12) | Đã kiểm lại: $\theta_n-\tfrac{37}{16}=(\tfrac34)^n(-\tfrac{117}{16})$ cho $-3{,}17$; $-1{,}80$; $-0{,}77$; $-0{,}001$; $0{,}58$; $1{,}01$. Ở bước 5→6, $0{,}58\le\tfrac58$ nên điều kiện vẫn đúng. | Đủ. |

Ý 3 làm được đầy đủ.

## Đánh giá việc thực hiện nhận xét trước

| Đề xuất trước | Trang | Đã làm | Mức độ |
|---|---|---|---|
| Ưu tiên 1 (a): thống nhất định nghĩa ở trạm dừng, nối bộ ba bất ổn và Atari, thêm hai nét hình | L08-2-13 | Đã làm: hai định nghĩa nay trùng nguyên văn với L08-2-11 và L08-2-12; hình có vạch “giữ 2: δ giảm” và điểm “xen $\tau_3$”; khẳng định chưa có bằng chứng được thay bằng câu trên ví dụ chung. Chưa làm: nối với bộ ba bất ổn và với Atari; câu thứ ba mất phần kết luận (“dữ liệu đổi theo chính sách”), nên đứng trơ. | Khá: lỗi lùi đã hết, phần nối còn thiếu |
| Ưu tiên 1 (b): con số của cách chữa thứ nhất | L08-2-14 | Đã thêm “B là $\delta$ nếu giữ $y=2$.” | Tốt |
| Ưu tiên 1 (c): điểm xuất phát, nguồn gốc mẫu, vẽ phi ví dụ | L08-2-12 | Đã làm: “kéo $\theta$ một hướng”; “Sau lượt 1, chỉ mẫu ở Mát”; nhãn “giả sử sau lượt 1 (M, nh, 2, M)”; đoạn xám lượt 1 với ô N đỏ “xen Nóng”. Làm thêm: ô vàng “Mát: nhanh, đúng / Nóng: nhanh, sai”. | Tốt, vượt đề xuất |
| Ưu tiên 2 (d): viết lại mệnh đề, lý do của (b) | L08-2-06 | Đã làm: “Mệnh đề. Nếu … thì (a)”; “Trên $\tau_0$:”. Câu (b) đã có $\nabla q=x(O_i)$, đủ làm lý do, nhưng chưa có chữ “trường hợp riêng”. | Tốt |
| Ưu tiên 2 (e): câu mở nói vì sao cần lô | L08-2-05 | Chưa làm | Chưa làm |
| Ưu tiên 2 (f): một cách ghi trục | L08-2-11, L08-2-13 | Cả hai nay ghi “lần cập nhật 1, 2, 3”, khớp L08-3-04 | Tốt |
| Tinh chỉnh L08-2-01: “một lần tính” trong chữ định nghĩa; khả vi để làm gì; nhãn Atari | L08-2-01 | Nhãn “Atari: tích chập” đã có. Hai ý kia chưa làm. | Một phần |
| Tinh chỉnh L08-2-02: “một bộ tham số” | L08-2-02 | Có (“Bộ tham số này biểu diễn đúng $q_*$”). Câu xuống dòng ngay trước dấu phẩy, nên một dòng mở đầu bằng “, nên…”. | Tốt, lỗi dàn trang nhỏ |
| Tinh chỉnh L08-2-04: nhãn khung | L08-2-04 | Có: “tầng ẩn học được”, “hàm tuyến tính” | Tốt |
| Tinh chỉnh L08-2-07: huy hiệu phi ví dụ | L08-2-07 | Không (đã ghi thành câu hỏi cho tác giả) | Không tính |
| Tinh chỉnh L08-2-09: $y$ và $y_i$ | L08-2-09 | Có (“▷ $y=(y_i)$”) | Tốt |
| Tinh chỉnh L08-2-11: rút câu bảng Q | L08-2-11 | Có, đúng nguyên văn đề xuất | Tốt |

**Tóm lại:** đã làm 9 trong 12 đề xuất, phần lớn làm tốt. L08-2-12 tiến rõ nhất: phi ví dụ nay được vẽ, và hình cho thấy cái giá của việc dùng chung $\theta_{\mathrm{nh}}$. Chỗ còn kéo điểm xuống nằm gọn ở trạm dừng L08-2-13 (câu thứ ba và phần nối với bộ ba bất ổn) và ở mâu thuẫn định nghĩa L08-2-01 ↔ L08-2-04. Mâu thuẫn này vòng trước chưa nêu.

## Kiểm trình tự NT-RL-14 cho Bài 08 theo mười bước

| Bước | Trang | Nhận xét |
|---|---|---|
| 1. Bài toán | L08-1-05, L08-1-06 | Đúng. |
| 2. Ví dụ | L08-1-07 | Xe đua, $\gamma=\tfrac12$, $\alpha=\tfrac14$, mạng không tầng ẩn là trường hợp riêng trùng Bài 07. |
| 3. Ứng dụng có nguồn | L08-1-09 | Mnih và cộng sự (2015). |
| 4. Tính chất của bài toán | L08-2-11 → L08-2-13, đo trên cách làm thô L08-2-08 → L08-2-10 | Đúng thiết kế: cách làm thô đi vòng rút gọn (ý tưởng có một cập nhật, listing, chạy tay hiện dần, một dòng đánh giá “đều chọn chậm”), rồi đo hai tính chất bằng số. |
| 5. Ý tưởng + một cập nhật tính tay | L08-3-08 | Có. |
| 6. Listing, hàm con có tên | L08-3-09, L08-3-10 | Có. |
| 7. Chạy tay hiện dần | L08-3-11 | Có, ngay sau listing. |
| 8. Cài đặt | L08-3-13 | Có. Trang trường hợp riêng L08-3-12 chen giữa, chấp nhận được. |
| 9. Đánh giá | L08-3-14 → L08-3-17 | Có cấu hình, chi phí, phép thử loại bỏ, mệnh đề mẫu cũ, mảnh hai trạng thái, bảng phần còn mở. |
| 10. Cải tiến → bài tập | Mạch 4, mạch 5 đi vòng rút gọn; bài tập tổng hợp có lời giải ở L08-5-08 | Đúng. |

**Trong mạch 2**, thứ tự đúng: khái niệm mạng Q → hàm mất mát → ý tưởng (L08-2-08) → listing (L08-2-09) → chạy tay (L08-2-10) → hai tính chất → trạm dừng → câu hỏi → bài tập.

Các chỗ lệch dưới đây được tính vào “Mạch dẫn dắt”:
1. **Khung khái niệm thiếu “liên hệ thực tế”** ở hàm mất mát TD (L08-2-05 → L08-2-07) và ở hai nguồn bất ổn (L08-2-11 → L08-2-13). Mạng Q nay đã có “Atari: tích chập”.
2. **L08-2-13:** câu thứ ba không có kết luận, và trạm dừng không nối hai nguồn với bộ ba bất ổn nêu ở L08-1-02.
3. **L08-2-04 → L08-2-05:** chỗ chuyển từ “bộ tham số này biểu diễn đúng $q_*$” sang “lan truyền ngược cần hàm mất mát” chưa có lý do (vì sao phải học $\theta$, vì sao trên lô).

## Kiểm các yêu cầu của tác giả

| Yêu cầu | Tình trạng |
|---|---|
| Dòng khóa L08-2-00 | Đạt: 5 cụm, nêu kiến thức thu được. |
| Khung định nghĩa → ví dụ → phi ví dụ → tính chất → liên hệ thực tế | **Mạng Q:** đủ năm bước, nhưng định nghĩa mâu thuẫn với Hệ quả (L08-2-01 ↔ L08-2-04). **Hàm mất mát TD:** đủ bốn bước, thiếu liên hệ thực tế. **Hai nguồn bất ổn:** đủ bốn bước, có phi ví dụ đúng thuộc tính cho từng nguồn, thiếu liên hệ thực tế. |
| “Trường hợp riêng” | Đạt ở L08-2-00 và L08-2-04. Câu (b) ở L08-2-06 có lý do nhưng chưa có chữ này. |
| Câu đủ nghĩa, có bối cảnh | Còn câu “Nóng chọn nhanh thì dữ liệu sau có Quá nhiệt.” (L08-2-13), và dòng mở đầu bằng dấu phẩy ở L08-2-02. |
| Không mã nội bộ | Đạt. |
| Tên giải thích ở lần đầu | “khả vi hầu khắp nơi” (L08-2-01) chưa nói để làm gì. Chữ tiếng Anh “(hidden layer)” đặt ở L08-2-02, trong khi “tầng ẩn” đã xuất hiện từ L08-2-01. |
| Mật độ | L08-2-04 có khoảng 5 ký hiệu nội dòng ($h(o)=e_o$, $x(o)$, $\mathcal O$, $e_o$, $Q$). L08-2-11 có hơn 4 ($q$, $y$, $\theta$, $\theta_{\mathrm{nh}}$, $\tfrac12$, $Q$, $\tau_0$). Cần kiểm bằng `deck_lint.py`. L08-2-12 và L08-2-13 ước khoảng 40 âm tiết, sát trần. |
| Ranh giới Bài 06–07, Bài 09 | Đạt. |
| Giả thiết | Đạt. Mạch không khẳng định hội tụ. “Không chặn” chỉ nói cho $\tau_0$ lặp lại, điều này đúng. |
| Câu hỏi, bài tập | Đạt. L08-2-14 có phương án nhiễu tốt; L08-2-15 ghi số bài. |

## Đề xuất theo thứ tự ưu tiên

Deck đang ở trần 72 trang (10 + 16 + 22 + 8 + 9 + 7), nên mọi đề xuất đều sửa trong trang. Số âm tiết là ước lượng tay.

### Ưu tiên 1: những chỗ sinh viên chưa kể lại được

**(a) L08-2-13: đổi hai câu lặp định nghĩa thành câu nối.** Hai câu đầu đang lặp nguyên văn L08-2-11 và L08-2-12; tên hai nguồn đã là tiêu đề hai ô hình. Nên thay cả ba câu chữ bằng:
- “Hai nguồn cùng gốc xấp xỉ hàm: các quan sát chung tọa độ của $\theta$.”
- “Bảng Q trên hai ví dụ này tránh được cả hai.”
- “Atari quá lớn cho bảng Q, nên $\theta$ chung là bắt buộc.”

Ước khoảng 40 âm tiết. Điều này đúng trên chính các số của mạch:
- với $\tau_0$, bảng Q giữ mục tiêu bằng 2 (L08-2-11);
- với chuỗi (M, nh, 2, M), bảng Q chỉ đổi ô (M, nh), nên Nóng không đổi hành động;
- mạng hai nơ-ron ở L08-2-02 có $h(o)=e_o$, nên thực chất là bảng Q.

Khi đó sinh viên kể được trọn: vì sao mạch dùng mạng không tầng ẩn để đo bất ổn, hai nguồn chạm yếu tố nào của bộ ba, và vì sao Atari buộc phải chịu chúng. Câu “Nóng chọn nhanh…” thì bỏ, hoặc chuyển về L08-2-12 với đủ kết luận: “…: chính sách đổi dữ liệu.” Nếu chuyển, phải bớt chữ ở đó để giữ trần.

**(b) L08-2-13, ô phải: vẽ tác dụng của “trộn mẫu cũ”.** Thay điểm xám “xen $\tau_3$” đứng trước đường bằng một đường răng cưa xám, nhãn “trộn $\tau_3$” (≤ 5 âm tiết):
- các giá trị lần lượt là $-5 \to -3{,}17 \to -1{,}80 \to -5 \to -3{,}17 \to -1{,}80 \to -5$;
- đường luôn dưới vạch $\tfrac58$.

Số này đúng vì với $\alpha=\tfrac14$ và $o=2$ ta có $\alpha o^2=1$. Mỗi lần học $\tau_3$, $\theta_{\mathrm{nh}}\leftarrow\theta_{\mathrm{nh}}+\tfrac12(-10-2\theta_{\mathrm{nh}})=-5$, bất kể giá trị trước đó. Cũng chính vì thế bảng chạy tay L08-2-10 kết thúc đúng tại $-5$. Hình khi đó đọc được mà không cần lật lại L08-2-12.

**(c) L08-2-01: gỡ mâu thuẫn với L08-2-04.**
- Gạch đầu dòng 1: “nhận quan sát $o$ làm đầu vào;”. Bỏ “không qua đặc trưng chọn tay”; ý này đã có ở câu dẫn “Tầng ẩn tự học đặc trưng.”
- Gạch đầu dòng 2: “cho giá trị mọi hành động trong một lần tính, $\mathbf q_\theta(o)$;”. Câu này làm “dạng khác” ở L08-2-03 khác đúng ở thuộc tính này.

Hàm tuyến tính khi đó là mạng có tầng đầu cố định, nên đúng là trường hợp riêng. Số âm tiết gần như không đổi (−3, +4). Có thể chuyển “(hidden layer)” từ L08-2-02 lên câu dẫn ở đây.

### Ưu tiên 2: dòng lý do và câu mở

**(d) L08-2-05: câu mở.** Đổi thành “Để học $\theta$ từ mẫu, lan truyền ngược (backpropagation) cần hàm mất mát trên lô (minibatch) $B$.” Câu này thêm khoảng 5 âm tiết, nối với “bộ tham số này” của L08-2-02 và trả lời vì sao phải học.

**(e) L08-2-09: nối dừng gradient với listing.** Ghi chú dòng 2.3: “▷ $y$ tính trước, giữ hằng: dừng gradient”. Khi đó mọi dòng listing gắn với một tính chất đã nêu.

**(f) L08-2-02: nối với câu hỏi của mạch 1 và sửa dàn trang.** Viết “Bộ tham số này cho đúng $q_*$: tham lam là $\pi_*$, điều $o\,\theta_a$ không đạt.” Câu này dài thêm khoảng 1 âm tiết, tránh được dòng mở đầu bằng dấu phẩy và gọi lại kết luận của L08-1-08.

### Ưu tiên 3: tinh chỉnh

- **L08-2-02:** ghi số trên hai cạnh vào tầng ẩn ($-1$, $+1$; độ lệch $2$, $-1$) để “4 tham số” hiện ra trên hình.
- **L08-2-04, L08-2-11:** viết “bảng Q” bằng chữ thường thay cho $\tD Q$ trong KaTeX, để về ≤ 4 ký hiệu nội dòng.
- **L08-2-06 (b):** “lô một mẫu: bán gradient Bài 07 là trường hợp riêng.”
- **L08-2-12:** vạch $\theta_{\mathrm{ch}}=\tfrac58$ chỉ đúng từ sau $\tau_1$. Nên bắt đầu vạch từ $n=0$, hoặc vẽ nhạt trên đoạn lượt 1. Câu định nghĩa có thể nói rõ “mẫu liền nhau theo thời gian” thay cho “mẫu gần nhau”.
- **L08-2-01:** “khả vi hầu khắp nơi” → “khả vi hầu khắp nơi, để lan truyền ngược”. Câu dài thêm khoảng 4 âm tiết, nên cần bớt chỗ khác (xem (c)).

## Điểm trừ theo tiêu chí

| Tiêu chí | Điểm trừ (mã trang) | Cách sửa |
|---|---|---|
| Ý đồ của mạch | Mục Kể lại còn một chỗ “không rút ra được” ở L08-2-13 (câu thứ ba, phần nối bộ ba bất ổn). Theo điều kiện chấm, tiêu chí chưa lên 9. | (a) |
| Hiểu trực quan thuật toán | Thuật toán kể lại đủ, khớp listing và chạy tay. Điểm bị chặn vì mục Kể lại còn hụt ở L08-2-13. Listing chưa chỉ chỗ dừng gradient (L08-2-09). | (a), (e) |
| Mạch dẫn dắt | Hai khái niệm thiếu liên hệ thực tế (L08-2-05, L08-2-11 → L08-2-13). Câu trơ ở L08-2-13. Chỗ chuyển L08-2-04 → L08-2-05 thiếu lý do. Định nghĩa L08-2-01 mâu thuẫn với Hệ quả L08-2-04. | (a), (c), (d) |
| Trực quan hóa | Điểm “xen $\tau_3$” ở L08-2-13 chưa cho thấy tác dụng của trộn mẫu. Tầng ẩn ở L08-2-02 không hiện tham số. | (b), tinh chỉnh |
| Liên kết ví dụ–toán | Không có điểm trừ đáng kể. Hệ số $\tfrac12$ của $L_B$ chỉ suy ra gián tiếp. | Tinh chỉnh |
| Cân bằng trực giác–chứng minh | Không có điểm trừ đáng kể. | — |
| Từ lý thuyết đến thuật toán | Dòng 2.3 và lời gọi BƯỚC-GRADIENT chưa ghi là chỗ thực hiện dừng gradient. | (e) |

## Câu hỏi cho tác giả

1. **Huy hiệu “phi ví dụ” trong hình (L08-2-03).** “Phi ví dụ” không có trong danh sách nhãn được phép, trong khi yêu cầu của tác giả đòi phi ví dụ cho mỗi khái niệm. Huy hiệu trong hình có được coi là hợp lệ không? Báo cáo không trừ điểm vì việc này.
2. **L08-2-05 có hai đến ba phần tử mới** (lô, $L_B$, sg). Tách trang thì vượt trần 72 trang. Tác giả có chấp nhận mật độ này cho trang định nghĩa hàm mất mát không? Báo cáo không trừ điểm.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích và lý do kể lại được từ L08-2-00 và trạm dừng, nhưng câu thứ ba và phần nối bộ ba bất ổn ở L08-2-13 không rút ra được, nên chưa đủ điều kiện lên 9. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: Q-learning trực tuyến kể lại được ý tưởng, các bước, lý do và khớp listing với chạy tay; điểm bị chặn vì mục Kể lại còn hụt ở L08-2-13, và listing L08-2-09 chưa chỉ chỗ dừng gradient. |
| Mạch dẫn dắt | 8,5 | Giữa mốc 8 và 9: các chỗ chuyển L08-2-11 → L08-2-12 → L08-2-13 đã liền, nhưng còn chỗ chuyển L08-2-04 → L08-2-05 thiếu lý do, mâu thuẫn định nghĩa L08-2-01 ↔ L08-2-04, và hai khái niệm thiếu liên hệ thực tế. |
| Trực quan hóa | 9 | Mốc 9: mạng, hình lồng, sg, vòng học, phi ví dụ “xen Nóng” và lý do của hai cách chữa đều đã vẽ, trục đã thống nhất; còn vẽ lại tác dụng trộn mẫu ở L08-2-13 là tinh chỉnh. |
| Liên kết ví dụ–toán | 9 | Mốc 9: mỗi công thức chính có nghĩa từng số hạng và dòng thay số từ xe đua (đã kiểm L08-2-07, L08-2-10, L08-2-11, L08-2-12); chỉ còn tinh chỉnh hệ số $\tfrac12$ của $L_B$. |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: mệnh đề gradient, gradient đầy đủ, Hệ quả trường hợp riêng, mục tiêu di động và mẫu liền nhau đều có dòng tính và hình trực giác trên ví dụ. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi dòng listing L08-2-09 gắn với hàm mất mát, mệnh đề gradient, lô một mẫu hoặc cờ $U$; ghi chú “$y$ giữ hằng” ở dòng 2.3 chỉ là tinh chỉnh. |
