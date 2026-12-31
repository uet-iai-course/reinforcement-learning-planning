# Nhận xét của Claude CLI (thay Codex): mạch 2 "Mạng Q và hai nguồn bất ổn của Q-learning trực tuyến", Bài 08 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-08-deep-q-learning.html` tại `fe37b43`; 16 trang (L08-2-00, L08-2-01, L08-2-02, L08-2-03, L08-2-04, L08-2-05, L08-2-06, L08-2-07, L08-2-08, L08-2-09, L08-2-10, L08-2-11, L08-2-12, L08-2-13, L08-2-14, L08-2-15).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach2-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +5,71).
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
# Báo cáo góp ý: Mạch 2 “Mạng Q và hai nguồn bất ổn của Q-learning trực tuyến” (L08-2-00 … L08-2-15), bản sau chỉnh sửa

## Kể lại như sinh viên

### 1. Ý đồ của phần này

Bài 07 dùng hàm tuyến tính trên đặc trưng chọn tay. Mạch 1 đã cho thấy cách này không đủ cho ảnh Atari. Trên xe đua, $o\,\theta_a$ cũng chỉ cho “luôn chậm” hoặc “luôn nhanh”.

Mạch này thay hàm tuyến tính bằng một mạng Q và chỉ ra rằng hàm tuyến tính và bảng Q là trường hợp riêng của nó. Tiếp theo, mạch dựng hàm mất mát TD có dừng gradient ở mục tiêu. Sau đó mạch chạy Q-learning trực tuyến với mạng và thu lại đúng số của Bài 07, $\theta=(\tfrac58;-5)$.

Cuối cùng, mạch đo bằng số hai nguồn bất ổn, kể cả với hàm tuyến tính:
- **Mục tiêu đi theo dự đoán:** $\delta$ giữ bằng 2 và $\theta_{\mathrm{nh}}$ tăng không chặn.
- **Mẫu liền nhau ở Mát:** sáu mẫu ở Mát làm Nóng chuyển sang nhanh.

Trạm dừng L08-2-13 nêu hai việc cần làm tiếp: “giữ mục tiêu cố định” và “trộn mẫu cũ”.

Phần ý đồ kể lại được trọn từ mặt trang.

### 2. Các phương pháp

**Mạng Q (L08-2-01 → L08-2-04)**
- **Ý tưởng:** một mạng nhận quan sát và cho giá trị của mọi hành động. Tầng ẩn thay cho đặc trưng chọn tay.
- **Cách làm:**
  - Quan sát đi qua tầng ẩn, cho ra đặc trưng.
  - Tầng ra tuyến tính nhân đặc trưng với một hàng trọng số cho mỗi hành động.
  - Trên xe đua, hai nơ-ron ReLU biến mức nóng thành chỉ thị Mát hoặc Nóng. Tám tham số biểu diễn đúng $q_*$, nên tham lam là $\pi_*$.
- **Vì sao giải được vấn đề:** mạng có tầng ẩn biểu diễn được chính sách mà $o\,\theta_a$ không biểu diễn được.
- **Khác hàm tuyến tính:** bỏ tầng ẩn và giữ đặc trưng cố định thì về hàm tuyến tính; lấy đặc trưng chỉ thị thì về bảng Q.
- **Không rút ra được từ trang chiếu:**
  - **L08-2-03.** Định nghĩa ở L08-2-01 đòi mạng *nhận quan sát $o$* và cho vector $\mathbf q_\theta(o)$, còn hình L08-2-01 ghi thêm “một lần tính”. L08-2-03 lại khẳng định “Mạng nhận cặp vẫn là mạng Q” dù mạng này nhận $(o,a)$ và cần hai lần tính. Sinh viên không biết “một lần tính” có thuộc định nghĩa hay không.
  - **L08-2-04.** Trong hình, khung “Bảng Q” nằm *bên trong* khung có nhãn $o\cdot(\theta_{\mathrm{ch}};\theta_{\mathrm{nh}})$. Đọc theo hình thì bảng Q là trường hợp riêng của $x(o)=o$, điều này sai: bảng Q và $x(o)=o$ là hai cách chọn $x$ ngang hàng nhau. Ký hiệu $e_o$ chỉ được giải thích bằng một chữ “chỉ thị”.

**Hàm mất mát TD với mục tiêu dừng gradient (L08-2-05 → L08-2-07)**
- **Ý tưởng:** viết cập nhật Q-learning thành bước hạ gradient của bình phương sai số giữa mục tiêu và dự đoán, trong đó mục tiêu được coi là hằng.
- **Cách làm:**
  - Mỗi mẫu đi qua cùng một mạng hai lần. Lần thứ nhất trên quan sát kế cho mục tiêu: thưởng cộng chiết khấu nhân giá trị lớn nhất, phần tương lai bằng 0 nếu kết thúc. Lần thứ hai trên cặp quan sát–hành động cho dự đoán.
  - Hàm mất mát là trung bình bình phương hiệu trên lô.
  - Phép dừng gradient chặn đường ngược đi qua mục tiêu. Hình L08-2-05 vẽ rõ vạch chặn này.
- **Vì sao cần:** theo L08-2-07, gradient đầy đủ còn kéo $Q_\theta(2,\mathrm{ch})$ xuống dù mẫu chỉ có hành động nhanh.
- **Khác Bài 07:** cùng là bán gradient, nhưng viết thành hàm mất mát để lan truyền ngược dùng được.
- **Không rút ra được từ trang chiếu:**
  - **L08-2-06 (b).** “Q-learning bán gradient Bài 07 là trường hợp riêng” không có dòng lý do. Sinh viên phải tự ghép công thức ở L08-2-10 với trang “Nhắc lại” của mạch 1 để thấy $\nabla_\theta q=o$ ở khối $A$.
  - **L08-2-05.** Câu đầu chưa nói vì sao phải lấy trên lô khi thuật toán của mạch chỉ dùng lô một mẫu.

**Q-learning trực tuyến với mạng (L08-2-08 → L08-2-10)**
- **Ý tưởng:** học từng chuyển ngay khi thu được. Mỗi chuyển là một lô một mẫu, tốn hai lần tính xuôi và một lần lan truyền ngược.
- **Cách làm:**
  1. Chọn hành động ε-tham lam theo vector giá trị của mạng.
  2. Thực hiện hành động, nhận thưởng, quan sát kế, cờ kết thúc và cờ cắt ngắn.
  3. Tính mục tiêu từ vector giá trị ở quan sát kế; nếu kết thúc thì mục tiêu chỉ là thưởng.
  4. Gói chuyển thành lô một mẫu và đi một bước gradient. Chỉ tham số của hành động đã làm đổi.
  5. Lặp tới khi kết thúc hoặc bị cắt ngắn. Cắt ngắn chỉ dừng lượt, không đổi mục tiêu.
- **Vì sao đáng chạy:** đây là cách làm thô. Không tầng ẩn thì nó trùng Bài 07, và chạy nó để thấy chỗ hỏng.
- **Khác Bài 07:** các dòng tô dùng cực đại trên vector đầu ra và bước gradient của mạng.
- **Khớp listing và chạy tay:** bảng L08-2-10 đi đúng các dòng 2.3–2.4. Cột cuối đo mục tiêu của $\tau_0$ sau mỗi bước, chính là cầu nối sang L08-2-11.
- Không còn chỗ không rút ra được.

**Hai nguồn bất ổn (L08-2-11 → L08-2-13)**
- **Mục tiêu di động:** lặp riêng $\tau_0$. Mục tiêu và dự đoán cùng tăng $\tfrac12$, $\delta$ giữ bằng 2, và $\theta_{\mathrm{nh}}$ vượt xa $q_*(\mathrm M,\mathrm{nh})=\tfrac72$. Với bảng Q, mục tiêu giữ bằng 2.
- **Mẫu liền nhau:** sáu chuyển liền ở Mát kéo $\theta_{\mathrm{nh}}$ từ $-5$ lên $1{,}01$. Vì $\theta_{\mathrm{nh}}$ dùng chung cho hai mức nóng, Nóng chuyển sang nhanh, và đó là hành động sai.
- **Không rút ra được từ trang chiếu:**
  - **L08-2-11.** Định nghĩa ghi “$y$ và $q$ chung $\theta$”. Nhưng bảng Q cũng là một vector tham số chung cho $y$ và $q$, vậy mà nó được dùng làm phản ví dụ. Điều phân biệt thật là bước cập nhật $q$ chạm vào tọa độ mà $y$ dùng. Trang không nói điều này.
  - **L08-2-12.** “Mẫu gần đây cùng vùng quan sát” chưa nói vì sao có hại: nhiều bước liền kéo $\theta$ cùng một hướng. Chữ “tương quan” cũng vắng mặt, dù trang tổng kết L08-6-03 dùng nó (“Rút đều giảm tương quan”). Trang chưa có phi ví dụ vi phạm đúng thuộc tính “cùng vùng”. Câu về bảng Q vi phạm thuộc tính “tham số chung”, là thuộc tính khác.
  - **L08-2-13.** Vì sao “trộn mẫu cũ” chữa được mẫu liền nhau chỉ đoán được. Lượt 1 ở L08-2-10 đã có sẵn bằng chứng: $\tau_3$ ở Nóng kéo $\theta_{\mathrm{nh}}$ về $-5$. Trang chưa chỉ ra bằng chứng đó.

### 3. Các công thức chính

| Công thức (trang) | Kể lại bằng lời | Chỗ hụt |
|---|---|---|
| $h(o)$, $Q_\theta(o,a)=u_a^\top h(o)$ (L08-2-02) | $h$ biến mức nóng thành chỉ thị Mát/Nóng. $u_a$ là hàng trọng số của hành động $a$. Bảng dưới hình thay số: Mát cho $(\tfrac{11}4;\tfrac72)$, Nóng cho $(\tfrac52;-10)$. | Đủ. Bốn tham số tầng ẩn đọc được từ $2-o$ và $o-1$. |
| $\theta_a^\top x(o)$; $x(o)=e_o\Rightarrow\theta_{(o,a)}$; $x(o)=o\Rightarrow o(\theta_{\mathrm{ch}};\theta_{\mathrm{nh}})$ (L08-2-04) | Mạng không tầng ẩn là tích trọng số với đặc trưng cố định. Đặc trưng chỉ thị cho bảng; đặc trưng mức nóng cho phép tính tay. | $e_o$ chỉ có chữ “chỉ thị”. Hình lồng sai cấp (xem trên). **Không rút ra được từ trang chiếu (L08-2-04).** |
| $y_i$, $q_i$, $L_B$ (L08-2-05) | $R_i$: thưởng. $\gamma$: chiết khấu. $(1-Z_i)$: tắt phần tương lai khi kết thúc. Cực đại: giá trị tốt nhất ở quan sát kế. $q_i$: đầu ra của hành động đã làm. sg giữ mục tiêu là hằng. Hình cho thấy cả hai đường đi qua cùng $\theta$. | Hệ số $\tfrac12$ không nói để làm gì; L08-2-06 cho thấy nó triệt hệ số 2. |
| $-\nabla_\theta L_B=\tfrac1{\lvert B\rvert}\sum\delta_i\nabla_\theta q_i$ (L08-2-06) | Sai số TD nhân hướng làm tăng dự đoán của hành động đã làm; phần qua mục tiêu bằng 0. Thay số: $\tau_0$ cho $\delta=2$ (L08-2-06), bước $(0;2)$ (L08-2-08). | Câu (b) thiếu dòng lý do. Ví dụ ở đầu trang dừng ở $L_B=2$, chưa đi tới gradient. |
| $\delta(\nabla q-\nabla y)$ (L08-2-07) | Gradient đầy đủ trừ thêm phần đi qua mục tiêu. Cực đại ở Nóng rơi vào chậm ($\max(\tfrac54;1)$ hiện trên trang), nên nhánh chậm bị kéo xuống. | Đủ. |
| $\theta_{A_t}\leftarrow\theta_{A_t}+\alpha\delta_t o_t$ (L08-2-10) | Chỉ tham số của hành động đã làm đổi, theo sai số nhân mức nóng. | Không ghi rằng $o_t$ chính là $\nabla_\theta q_t$ của câu (b). |
| $y=2+\tfrac12\cdot2\theta_{\mathrm{nh}}=2+\theta_{\mathrm{nh}}$, $q=\theta_{\mathrm{nh}}$ (L08-2-11) | Mục tiêu chứa đúng số hạng của dự đoán với hệ số 1, nên hiệu không đổi. | Hệ số $\tfrac12\cdot2=1$ là chỗ quyết định, nhưng trang chưa chỉ ra (Bài tập L08-2-15(c) hỏi đúng điểm này). |
| $y=\tfrac{37}{16}$ khi $\theta_{\mathrm{nh}}\le\tfrac58$; $\theta_{\mathrm{nh}}\leftarrow\theta_{\mathrm{nh}}+\tfrac14(y-\theta_{\mathrm{nh}})$ (L08-2-12) | Khi nhánh nhanh còn thấp, cực đại ở Mát là chậm, nên mục tiêu đứng yên ở $\tfrac{37}{16}$. $\theta_{\mathrm{nh}}$ đuổi theo mục tiêu đó. Sáu bước đúng với hình (đã kiểm: $-3{,}17$; $-1{,}80$; $-0{,}77$; $-0{,}001$; $0{,}58$; $1{,}01$). | Đủ. |

## Đánh giá việc thực hiện nhận xét trước

| Đề xuất trước | Trang | Đã làm | Mức độ |
|---|---|---|---|
| Dòng khóa nêu “gây bất ổn” | L08-2-00 | Có, đúng câu đề xuất | Tốt |
| (a) Ví dụ và phi ví dụ khớp định nghĩa | L08-2-03 | **Không.** Thêm câu “Mạng nhận cặp vẫn là mạng Q”, nên mâu thuẫn nay viết thẳng ra | Chưa đạt; tệ hơn trước |
| (b) Định nghĩa và phi ví dụ cho hai nguồn bất ổn | L08-2-11, L08-2-12 | Một phần:<br>• L08-2-11 có câu định nghĩa (không nhãn, chưa chính xác), có phi ví dụ bảng Q, đã sửa “tăng $\tfrac12$”.<br>• L08-2-12 đã thêm điều kiện cho $\tfrac{37}{16}$, nhãn dải vàng, chú thích “Mát: nhanh, đúng / Nóng: nhanh, sai”.<br>• Thiếu chữ “tương quan” và phi ví dụ xen kẽ. | Khá |
| (c) Bỏ phụ thuộc ngược của L08-2-07 | L08-2-07 | Có: $\theta=(\tfrac58;\tfrac12)$ được gọi là “tham số Bài 07”, và $\max(\tfrac54;1)$ hiện rõ | Tốt |
| (d) Gọi tên cột cuối và cách chọn hành động | L08-2-10 | Có: “Lượt 1 với hành động đã ghi”, “Cột cuối: mục tiêu của $\tau_0$ đổi sau mọi bước” | Tốt; cầu nối sang L08-2-11 đã có |
| (e) Câu đầu, phần tử mới, hình sg | L08-2-05 | Đã có hình hai đường và vạch sg (rất tốt). Câu đầu vẫn chưa nói vì sao lấy trên lô. $Z$ vẫn là phần tử mới thứ ba | Khá |
| (f) Vẽ vòng học từng chuyển | L08-2-08 | Có, đủ thành phần | Tốt |
| (g) Dòng tô và cờ $U$ | L08-2-09 | Có cả hai câu | Tốt |
| (h) Trang tổng kết thành hình | L08-2-13 | Có hình hai ô với mũi tên tới hai hộp. Chưa có dòng nối với bộ ba bất ổn và liên hệ Atari | Khá |
| Tinh chỉnh L08-2-01: khả vi để làm gì, liên hệ Atari | L08-2-01 | Không | Chưa làm |
| Tinh chỉnh L08-2-02: “một bộ tham số”, ReLU | L08-2-02 | Không (ReLU đọc được qua $\max(0;\cdot)$) | Chưa làm, nhẹ |
| Tinh chỉnh L08-2-04: $e_o$, bỏ trộn $o$ với $s$ | L08-2-04 | Đã bỏ vế $w_a^\top x(s)$; $e_o$ vẫn chưa giải thích | Một nửa |
| Tinh chỉnh L08-2-06(b): dòng lý do | L08-2-06, L08-2-10 | Không | Chưa làm |
| Tinh chỉnh L08-2-14: kết luận trả lời tiêu đề | L08-2-14 | Có | Tốt |
| Tinh chỉnh L08-2-15: số bài | L08-2-15 | Có, “Bài tập 08.3 của ghi chú” | Tốt |

Tóm lại, các đề xuất về quá trình và trực quan (c, d, f, g, h) được làm tốt. Hai đề xuất về khái niệm (a, b) mới làm một phần hoặc chưa làm, và đó là chỗ còn kéo điểm xuống.

## Kiểm trình tự NT-RL-14 cho Bài 08 theo mười bước

| Bước | Trang | Nhận xét |
|---|---|---|
| 1. Bài toán | L08-1-05, L08-1-06 | Đúng vị trí. |
| 2. Ví dụ | L08-1-07, L08-1-08 | Đúng; xe đua, $\gamma=\tfrac12$, $\alpha=\tfrac14$, $Q_\theta=o\,\theta_a$. |
| 3. Ứng dụng có nguồn | L08-1-09 | Có Mnih và cộng sự (2015). |
| 4. Tính chất của bài toán | L08-2-11 → L08-2-13, đo trên cách làm thô L08-2-08 → L08-2-10 | Đúng thiết kế của tác giả: cách làm thô rồi hai tính chất đo bằng số. |
| 5. Ý tưởng + một cập nhật tính tay | L08-3-08 | Có (ngoài phạm vi chấm). |
| 6. Listing, hàm con có tên | L08-3-09, L08-3-10 | Có. |
| 7. Chạy tay hiện dần | L08-3-11 | Có. |
| 8. Cài đặt | L08-3-13 | Có; L08-3-12 (trường hợp riêng) chen giữa. |
| 9. Đánh giá | L08-3-14 → L08-3-19 | Có cấu hình, chi phí, phép thử loại bỏ, bộ ba bất ổn, mảnh hai trạng thái. |
| 10. Cải tiến → bài tập | Mạch 4, mạch 5; bài tập tổng hợp có lời giải ở L08-5-08 | Có. |

**Trong mạch 2**, cách làm thô đi đúng thứ tự: ý tưởng kèm một cập nhật (L08-2-08) → listing (L08-2-09) → chạy tay hiện dần (L08-2-10) → tính chất → câu hỏi → bài tập. Phụ thuộc ngược ở L08-2-07 đã hết. Chỗ còn lệch, tính vào “Mạch dẫn dắt”:
1. **L08-2-03:** khung khái niệm đầu tiên vẫn có ví dụ trái với định nghĩa.
2. **L08-2-11, L08-2-12:** hai khái niệm tính chất chưa đủ khung.
   - Chưa có nhãn “Định nghĩa.”.
   - Phi ví dụ của “mẫu liền nhau” vi phạm sai thuộc tính.
   - Chưa có liên hệ thực tế.

## Kiểm các yêu cầu của tác giả

| Yêu cầu | Tình trạng |
|---|---|
| Dòng khóa L08-2-00 nêu kiến thức thu được | Đạt, 5 cụm. |
| Khung định nghĩa → ví dụ → phi ví dụ → tính chất → liên hệ thực tế | **Mạng Q:** thiếu liên hệ thực tế, và ví dụ ở L08-2-03 trái định nghĩa. **Hàm mất mát TD:** đủ định nghĩa (L08-2-05), ví dụ (L08-2-06), tính chất (Mệnh đề), phi ví dụ (gradient đầy đủ, L08-2-07, mang nhãn “Ví dụ”); thiếu liên hệ thực tế. **Hai nguồn bất ổn:** xem điểm 2 ở trên. |
| “Trường hợp riêng” | Đạt ở L08-2-00, L08-2-04, L08-2-06(b). Câu (b) chưa có lý do. |
| Câu đủ nghĩa | Còn ba chỗ: L08-2-04 “Bảng chạy tay dùng mạng không tầng ẩn” (chữ “bảng” dễ đọc thành bảng Q); L08-2-08 “cập nhật là bước gradient” (Bài 07 cũng là một bước gradient); nhãn hình L08-2-07 “bước học chưa nhân”. |
| Không mã nội bộ | Đạt. |
| Tên giải thích ở lần đầu | Còn thiếu: $e_o$ (L08-2-04); $Z$ chỉ có “$Z_i=1$: kết thúc” (L08-2-05, chấp nhận được); “khả vi hầu khắp nơi” chưa nói để làm gì (L08-2-01). $\theta^-$ xuất hiện ở L08-2-15 trước định nghĩa ở L08-3-03, nhưng đề có tả bằng lời “tham số cố định”, nên chấp nhận được. |
| Ranh giới Bài 06–07, Bài 09 | Đạt. |
| Giả thiết | Đạt; mạch không khẳng định hội tụ. |
| Câu hỏi, bài tập | Đạt. Câu hỏi L08-2-14 có phương án nhiễu B $=\tfrac74$ (mục tiêu cố định) rất tốt. |

## Đề xuất theo thứ tự ưu tiên

Deck đang ở đúng trần 72 trang (10 + 16 + 22 + 8 + 9 + 7). Mọi đề xuất dưới đây sửa trong trang. Số âm tiết là ước lượng tay, cần kiểm lại bằng `deck_lint.py`.

### Ưu tiên 1: những chỗ sinh viên chưa kể lại được

**(a) L08-2-03: gỡ mâu thuẫn bằng nhãn “Dạng khác:”.** Giữ nguyên định nghĩa ở L08-2-01, vì mọi listing và hình Atari (L08-1-09) đều dùng dạng vector $\mathbf q_\theta(o)$.
- Đổi huy hiệu ô trái từ “ví dụ” sang “dạng khác”.
- Thay câu “Mạng nhận cặp vẫn là mạng Q, nhưng cần …” bằng: “Dạng khác: mạng nhận cặp $(o,a)$ cho cùng các giá trị, nhưng cần $\lvert\mathcal A\rvert$ lần tính cho phép cực đại.”
- Ô phải giữ nguyên. $\hat v$ vi phạm đúng một thuộc tính: “cho giá trị mọi hành động”.
- Ở L08-2-01, thêm “một lần tính” vào gạch đầu dòng thứ hai: “cho giá trị mọi hành động trong một lần tính, $\mathbf q_\theta(o)$”.

Khung khái niệm khi đó thành: định nghĩa (L08-2-01) → ví dụ (L08-2-02) → phi ví dụ và dạng khác (L08-2-03) → tính chất (L08-2-04). Số âm tiết gần như không đổi.

**(b) L08-2-11: định nghĩa chính xác “mục tiêu di động”.**
- Thay câu mở bằng: “Định nghĩa. Mục tiêu di động: học $q$ đổi cả $y$, vì $q$ và $y$ dùng chung tọa độ của $\theta$.”
- Dòng bảng Q hiện có trở thành phi ví dụ đúng nghĩa: $q$ dùng ô $(\mathrm M,\mathrm{nh})$, còn $y$ dùng hàng Nóng, nên hai bên không chung tọa độ nào.
- Đưa “lặp riêng $\tau_0$ từ $\theta=0$” vào nhãn hình, thay cho nhãn dài “chuyển lặp lại: (Mát, nhanh, 2, Nóng)”.
- Rút câu bảng Q thành “Bảng Q: $\tau_0$ chỉ đổi ô $(\mathrm M,\mathrm{nh})$, $y(\tau_0)$ giữ $2$.”
- Đặt một ngoặc dưới $\tfrac12\cdot2\theta_{\mathrm{nh}}$ ghi “hệ số 1”. Ngoặc này nằm trong KaTeX nên không tốn âm tiết. Nó chỉ ra vì sao $\delta$ đứng yên, và chuẩn bị cho Bài tập L08-2-15(c), nơi hệ số là $\tfrac14$.

Trang hiện ước khoảng 43 âm tiết, vượt trần 40. Sau khi sửa ước khoảng 40.

**(c) L08-2-12: định nghĩa có chữ “tương quan” và phi ví dụ vi phạm đúng thuộc tính “cùng vùng”.**
- Câu mở: “Định nghĩa. Mẫu liền nhau tương quan: chuyển gần nhau cùng vùng quan sát, kéo $\theta$ cùng một hướng.”
- Đưa “sáu chuyển $(\mathrm M,\mathrm{nh},2,\mathrm M)$ sau lượt 1” vào nhãn trục hình, thay cho “lặp Mát–nhanh–Mát”.
- Thay câu “Với bảng Q, chỉ ô $(\mathrm M,\mathrm{nh})$ đổi” bằng phi ví dụ lấy từ L08-2-10: “Lượt 1 xen Nóng: sau $\tau_2$ Nóng cũng chọn nhanh, $\tau_3$ kéo $\theta_{\mathrm{nh}}$ về $-5$.” Số $2\cdot\tfrac{33}{32}=\tfrac{33}{16}>\tfrac54$ có sẵn ở bảng chạy tay.
- Nối ý bảng Q vào câu trước: “Do $\theta_{\mathrm{nh}}$ chung cho Mát và Nóng, Nóng chuyển sang nhanh; bảng Q thì không.”

Ước khoảng 38 âm tiết.

**(d) L08-2-04: sửa hình lồng và nối với L08-2-02.**
- Khung giữa đổi nhãn thành “$x(o)$ cố định: $\theta_a^\top x(o)$”.
- Bên trong khung giữa đặt hai khung ngang hàng: “$x(o)=o$: chạy tay xe đua” và “$x(o)=e_o$: bảng Q, chỉ thị $(1;0)$, $(0;1)$”.
- Thay câu mở bằng: “Chạy tay dùng $x(o)=o$; tầng ẩn ở trang trước cho đúng $e_o$.”

Câu này làm được ba việc cùng lúc:
- giải thích $e_o$ bằng số đã thấy ($h(1)=(1;0)$, $h(2)=(0;1)$);
- cho thấy mạng ở L08-2-02 với tầng ẩn cố định chính là bảng Q trên hai quan sát, nên biểu diễn được $q_*$;
- nói rõ phép tính tay dùng nhánh nào.

Ước khoảng 35 âm tiết.

**(e) L08-2-10 (lý do cho L08-2-06(b)).** Đặt ngoặc dưới $o_t$ trong công thức hiển thị: $\theta_{A_t}\leftarrow\theta_{A_t}+\alpha\,\delta_t\underbrace{o_t}_{\nabla_\theta q_t}$. Không tốn âm tiết. Sinh viên thấy ngay Mệnh đề (a) với $x(o)=o$ và lô một mẫu cho đúng cập nhật Bài 07, tức là dòng lý do của câu (b).

### Ưu tiên 2: trạm dừng và hàm mất mát

**(f) L08-2-13: thay hai dòng chữ lặp định nghĩa bằng liên hệ với bộ ba bất ổn và với Atari.** Hình đã nói đủ phần số. Hai dòng chữ mới:
- “Mục tiêu di động: bootstrap trên $\theta$ chung; trên Atari, mục tiêu do chính mạng đang học tính.”
- “Mẫu liền nhau tương quan: dữ liệu theo đường đi; trên Atari, khung liền nhau gần như trùng nhau.”

Hai dòng này nối với trang “Nhắc lại” của mạch 1 (bộ ba bất ổn) và lấp chỗ thiếu “liên hệ thực tế” của hai khái niệm. Ước khoảng 35 âm tiết.

**(g) L08-2-05: giảm phần tử mới.**
- Câu đầu: “Lan truyền ngược (backpropagation) cần hàm mất mát vô hướng; lấy trung bình trên lô (minibatch) $B$, ở mạch này một mẫu.”
- Bỏ “$Z_i=1$: kết thúc” khỏi dòng chú giải. Nhãn hình “$(R_i, Z_i)$” đổi thành “$(R_i, Z_i)$: thưởng, cờ kết thúc”.
- Khi đó trang còn hai phần tử mới (lô, sg). Xem thêm mục Câu hỏi cho tác giả.

### Ưu tiên 3: tinh chỉnh

- **L08-2-01:** “khả vi hầu khắp nơi, để lan truyền ngược”. Hình có thể ghi thêm “trên Atari: mạng tích chập” để nối với L08-1-09.
- **L08-2-02:** “Ví dụ. Một bộ tham số: tầng ẩn ReLU biến mức nóng thành chỉ thị.” Câu này gỡ mâu thuẫn với “tự học” ở L08-2-01.
- **L08-2-06:** trong dòng ví dụ, thay “$L_B=\tfrac12\cdot2^2=2$” (không dùng lại ở đâu) bằng “$\nabla_\theta q=(0;1)$, $-\nabla L_B=(0;2)$”. Mệnh đề sẽ có dòng thay số ngay trên trang.
- **L08-2-07:** thêm huy hiệu “phi ví dụ: gradient đầy đủ” cạnh mũi tên nét đứt, cùng kiểu với L08-2-03. Đổi nhãn “bước học chưa nhân” thành “chưa nhân $\alpha$”.
- **L08-2-08:** “… cập nhật là bước gradient của $L_B$, tính bằng lan truyền ngược.”
- **L08-2-11, L08-2-13:** đổi trục “trước bước 1, 2, 3” và “số bước” thành “lần cập nhật 1, 2, 3”. Như vậy trùng với ô trái của L08-3-04, nơi vẽ lại đúng đồ thị này. Sinh viên sẽ nhận ra L08-3-04 là L08-2-11 cộng mạng mục tiêu. Cách ghi này cũng tránh dạng chữ “bước 1”.
- **L08-2-09:** BƯỚC-GRADIENT nhận $y$ nhưng dùng $y_i$; nên ghi thống nhất.

## Điểm trừ theo tiêu chí

| Tiêu chí | Điểm trừ (mã trang) | Cách sửa |
|---|---|---|
| Ý đồ của mạch | Ý đồ kể lại được trọn. Theo điều kiện chấm, mục Kể lại còn chỗ hụt ở L08-2-03, L08-2-04, L08-2-11 nên chưa lên 9. | (a), (b), (d) |
| Hiểu trực quan thuật toán | L08-2-03: “mạng Q” có cần một lần tính hay không chưa rõ. L08-2-06(b): trường hợp riêng không có lý do trên trang. | (a), (e) |
| Mạch dẫn dắt | L08-2-03: ví dụ trái định nghĩa ngay ở khái niệm đầu. L08-2-11, L08-2-12: hai khái niệm tính chất thiếu nhãn định nghĩa, phi ví dụ đúng thuộc tính và liên hệ thực tế. | (a), (b), (c), (f) |
| Trực quan hóa | L08-2-04: hình lồng đặt bảng Q dưới $x(o)=o`. L08-2-11 và L08-2-13 ghi trục khác nhau cho cùng một đại lượng. | (d), tinh chỉnh trục |
| Liên kết ví dụ–toán | L08-2-04: $e_o$. L08-2-11: định nghĩa “chung $\theta$” không phân biệt được bảng Q. L08-2-06: Mệnh đề chưa có dòng thay số tại trang. | (b), (d), tinh chỉnh L08-2-06 |
| Cân bằng trực giác–chứng minh | L08-2-06(b): kết luận không có dòng lý do. | (e) |
| Từ lý thuyết đến thuật toán | Không có điểm trừ đáng kể. Chỉ còn ghi $y$ và $y_i$ chưa thống nhất ở L08-2-09. | Tinh chỉnh |

## Câu hỏi cho tác giả

1. **Huy hiệu “phi ví dụ” trong hình** (L08-2-03, và đề xuất ở L08-2-07). “Phi ví dụ” không có trong danh sách nhãn được phép, nhưng yêu cầu của tác giả đòi phi ví dụ cho mỗi khái niệm. Huy hiệu trong hình có được coi là hợp lệ không? Báo cáo không trừ điểm vì việc này.
2. **L08-2-05 còn hai phần tử mới (lô và sg)** sau đề xuất (g). Tách thành hai trang sẽ vượt trần 72 trang. Muốn tách thì phải gộp một trang khác, chẳng hạn gộp dòng ví dụ của L08-2-06 vào L08-2-05, nhưng L08-2-05 đã dày. Tác giả chấp nhận hai phần tử mới trên trang này, hay chọn một trang để gộp? Báo cáo không trừ điểm chỗ này.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: ý đồ và lý do kể lại được từ dòng khóa và trạm dừng L08-2-13, nhưng mục Kể lại còn chỗ hụt ở L08-2-03, L08-2-04 và L08-2-11 nên chưa đủ điều kiện lên 9. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9: Q-learning trực tuyến kể lại đủ bước, lý do và khớp listing với chạy tay, còn khái niệm mạng Q (L08-2-03) và lý do của câu (b) (L08-2-06) phải đoán. |
| Mạch dẫn dắt | 8 | Mốc 8: đã hết phụ thuộc ngược ở L08-2-07 và có cầu nối L08-2-10 → L08-2-11, còn ví dụ trái định nghĩa ở L08-2-03 và hai khái niệm tính chất thiếu khung. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: sg, vòng học từng chuyển, hai nguồn bất ổn và trạm dừng đều được vẽ, chỉ còn hình lồng L08-2-04 đặt sai cấp. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: gần mọi công thức có dòng thay số từ xe đua, còn $e_o$ (L08-2-04) và định nghĩa “chung $\theta$” (L08-2-11) chưa có nghĩa chính xác trên trang. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: Mệnh đề (a) và hai tính chất có cả dòng chứng minh lẫn hình trực giác, riêng kết luận trường hợp riêng ở L08-2-06(b) chưa có dòng lý do. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi dòng của listing L08-2-09 gắn với hàm mất mát, Mệnh đề gradient, ý tưởng lô một mẫu hoặc câu về cờ $U$, và trạm dừng nối hai tính chất với hai cơ chế cần có. |
