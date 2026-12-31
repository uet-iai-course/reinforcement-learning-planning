# Nhận xét của Claude CLI (thay Codex): mạch 1 "Học tăng cường và lập kế hoạch · Bài 08", Bài 08 (2026-12-31)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/lecture-08-deep-q-learning.html` tại `fe37b43`; 10 trang (L08-1-01, L08-1-02, L08-1-03, L08-1-04, L08-1-05, L08-1-06, L08-1-07, L08-1-08, L08-1-09, L08-1-10).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-mach1-2026-12-31-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,0; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,0; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5 (điều kiện dừng của mạch này không xét Hiểu trực quan thuật toán, Trực quan hóa, Từ lý thuyết đến thuật toán). Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,50).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem phần "Học tăng cường và lập kế hoạch · Bài 08" (mạch 1) của bài giảng https://courses.iaidev.com/reinforcement-learning-planning/2627-1/lecture-08-deep-q-learning.html#/1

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
Ảnh đính kèm là 10 trang của phần này, đúng thứ tự trình chiếu (L08-1-01, L08-1-02, L08-1-03, L08-1-04, L08-1-05, L08-1-06, L08-1-07, L08-1-08, L08-1-09, L08-1-10), chụp từ bản hiện tại, có thể mới hơn trang web. Tệp `mach.md` trong thư mục làm việc chứa văn bản và công thức (TeX) trên mặt từng trang. Đọc theo ảnh; dùng `mach.md` để đọc chính xác công thức. Ảnh chụp trạng thái cuối của mỗi trang, khi mọi lượt bấm đã hiện; trong `mach.md`, ⟨bấm k⟩ đánh dấu phần hiện ở lượt bấm thứ k của trang.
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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L08-1-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét bản sửa: Bài 08, mạch 1 (Mở đầu), trang L08-1-01 đến L08-1-10

## Kể lại như sinh viên

Phần kể dưới đây chỉ dựa trên ảnh và chữ của mười trang, cộng với những gì Bài 06–07 đã dạy.

### 1. Ý đồ của phần này

Bài 07 dừng ở Q-learning bán gradient với hàm tuyến tính trên đặc trưng chọn trước. Với ảnh Atari (28 224 giá trị), bảng Q quá lớn, còn hàm tuyến tính cần đặc trưng chọn tay cho từng trò. Ngay trên xe đua, đặc trưng "mức nóng" cũng chỉ cho chính sách "luôn chậm" hoặc "luôn nhanh", trong khi chính sách tối ưu π\* chọn nhanh ở Mát và chậm ở Nóng. Vì vậy cần một mạng Q tự học đặc trưng. Nhưng mạng vẫn đủ bộ ba bất ổn, nên câu hỏi trung tâm là học bằng mạng thế nào cho ổn định. Mạch đi theo thứ tự: nhắc lại → mục tiêu, nội dung → giới hạn của bảng và hàm tuyến tính → định nghĩa bài toán → xe đua → câu hỏi về chính sách đạt được → ứng dụng Atari → câu hỏi trung tâm.

Những chỗ còn hụt:
- **Vì sao ví dụ chung của cả bài lại là thứ chính trang gọi là "phi ví dụ của bài toán":** không rút ra được từ trang chiếu (L08-1-07). L08-1-04 lại ghi "Atari, xe đua" cạnh khối "Bài toán quan sát lớn", tức là xếp xe đua vào ví dụ. Hai trang mâu thuẫn nhau.
- **Kết quả ở L08-1-08 chính là giới hạn của Bài 07, và mạng cần tầng ẩn để vượt qua nó:** sinh viên phải tự nối. Trang không có câu kết luận nào (L08-1-08).

### 2. Các phương pháp xuất hiện

**Q-learning bán gradient (nhắc lại, L08-1-02)**
- *Ý tưởng:* kéo dự đoán của cặp vừa đi về phía mục tiêu một bước.
- *Các bước:* tính dự đoán. Tính mục tiêu bằng thưởng vừa nhận cộng γ nhân giá trị tốt nhất ở bước kế. Lấy hiệu, gọi là sai số TD. Dịch w theo gradient của dự đoán, tỉ lệ với hiệu đó.
- *Vì sao gọi là "bán":* nhãn (2) "coi là hằng: bán gradient" đã nói đủ. Lần trước chỗ này không kể được, nay đã kể được.
- Ba yếu tố của bộ ba bất ổn đã được liệt kê. Kể được: dùng mạng thì vẫn mất bảo đảm hội tụ.

**Bảng Q, hàm tuyến tính, mạng Q (hình L08-1-05)**
- Kể được: bảng có một hàng mỗi quan sát, phần lớn chưa gặp. Hàm tuyến tính (gắn nhãn Bài 07) học trọng số trên đặc trưng chọn trước, có biểu tượng khóa. Mạng Q học cả đặc trưng, ra $Q_\theta(o,a)$.

**Mô hình chạy tay $Q_\theta(o,a)=o\,\theta_a$ (L08-1-07, L08-1-08)**
- Kể được: giá trị bằng mức nóng nhân một trọng số riêng của mỗi hành động. Hình L08-1-08 có hai tia $o\theta_{\mathrm{ch}}$ và $o\theta_{\mathrm{nh}}$.
- Đây là "mạng không tầng ẩn", và là trường hợp riêng trùng hàm tuyến tính Bài 07: **không rút ra được từ trang chiếu (L08-1-07)**. Ý này chỉ có ở L08-2-04.

**Chính sách tham lam từ mạng (L08-1-09):** kể được. Mạng cho một giá trị mỗi hành động, ô lớn nhất được viền là hành động tham lam.

**Q-learning trực tuyến, DQN, hai cải tiến (sơ đồ L08-1-04, mức xem trước)**
- Kể được: học từng chuyển gặp hai giới hạn. "Mẫu liền nhau tương quan" dẫn tới bộ nhớ phát lại. "Mục tiêu di động" dẫn tới mạng mục tiêu, có chú thích "mục tiêu: θ cũ". Lần trước chỗ này không kể được.
- "Bước tỉ lệ gradient" là giới hạn gì, và vì sao "bước theo tọa độ" sửa được nó: **không rút ra được từ trang chiếu (L08-1-04)**. Cụm này bị cụt.

### 3. Các công thức chính

**Cập nhật bán gradient và mục tiêu $Y_t$ (L08-1-02):** kể được hết. (1) là sai số TD, (2) là mục tiêu, được coi là hằng. Riêng $S_t$ ở trang này so với $O_t$ ở các trang sau: dòng ký hiệu chỉ ghi "θ thay w", không ghi "O thay S".

**Cỡ quan sát (L08-1-05):** kể được.
- $84\cdot84\cdot4$ là số điểm ảnh của bốn khung sau tiền xử lý.
- $2^{28\,224}$ là số quan sát khác nhau khi mỗi điểm ảnh chỉ có hai mức, tức số hàng của bảng.

**Đặc tả bài toán (L08-1-06):** kể được.
- $p(\cdot\mid O_t,A_t)$ là phân phối sinh thưởng, quan sát kế và cờ kết thúc. Nhãn đã gắn vào hình.
- "Markov: bỏ lịch sử".
- Hộp định nghĩa không nói $Q_\theta$ là một mạng. Sinh viên phải lấy chữ "mạng" từ hình L08-1-05.

**Hiệu Δ (L08-1-08):** kể được.
- $\Delta(o)=Q_\theta(o,\mathrm{nh})-Q_\theta(o,\mathrm{ch})$, với quy ước "Δ > 0: chọn nhanh".
- Vì $o>0$ nên $\Delta(2)=2\Delta(1)$, hai hiệu cùng dấu.
- Còn ba chỗ phải đoán:
  - Hai tia trong hình dùng θ cụ thể ($\theta_{\mathrm{nh}}=-5$, tia chạm đúng điểm −10). Trang không ghi θ đó lấy từ đâu.
  - Nhãn "cắt tại o ≈ 1,06" là điểm cắt của đường nội suy giữa Mát và Nóng. Quan sát không có giá trị nào ở giữa hai mức nên con số này không có nghĩa, dễ làm sinh viên tưởng nó quan trọng.
  - "Cả bốn chính sách" là bốn chính sách tất định. Phải đoán.

---

## Đối chiếu với nhận xét lần trước

| Đề xuất lần trước | Trạng thái | Đánh giá |
|---|---|---|
| Bìa: "Mạng Q sâu (Deep Q-Network, DQN)" | Đã làm | Tốt. |
| L08-1-02: liệt kê ba yếu tố bộ ba bất ổn | Đã làm | Tốt. "Mạng vẫn đủ bộ ba…" hơi tỉnh lược nhưng đủ nghĩa. |
| L08-1-02: nhãn dưới $Y_t$ giải thích "bán" | Đã làm | Tốt, đúng chỗ mạch 2 cần (L08-2-05, L08-2-11). |
| L08-1-02: nhãn "hướng tăng" | Bỏ nhãn | Chấp nhận được, Bài 07 đã dạy. |
| L08-1-02: "O thay S" | Chưa làm | Còn lệch ký hiệu nhỏ. |
| L08-1-03: mục tiêu 4 hẹp lại | Đã làm ("Kiểm trên phản ví dụ") | Đúng giả thiết. |
| L08-1-04: "mục tiêu: θ cũ"; "mẫu liền nhau tương quan" | Đã làm | Tốt. Sơ đồ đã kể được vai trò của mạng mục tiêu. |
| L08-1-04: "vẫn còn: một khung thiếu vận tốc" | Chưa làm | Vẫn là câu hỏi cho tác giả. |
| L08-1-05: "mỗi điểm ảnh"; nhãn "Bài 07" | Đã làm | Tốt. |
| L08-1-05: tính trên một khung để khỏi nói trước nội dung chồng khung | Làm theo cách khác ("Sau tiền xử lý, … gồm bốn khung") | Đủ để không hiểu sai rằng bốn khung là sẵn có của Atari. Lệch trình tự gần như hết. |
| L08-1-06: nhãn $p(\cdot\mid O_t,A_t)$, "Markov" | Đã làm | Tốt. |
| L08-1-06: viết lại định nghĩa, thêm "Ví dụ" | Làm một phần | Định nghĩa vẫn không gọi tên bài toán và không có chữ "mạng". Không có "Ví dụ.". |
| L08-1-07: thêm α = 1/4; chú giải ô viền; "ch, nh" | Đã làm | Tốt. $\tau_k$ vẫn chưa chú giải, nhưng đoán được. |
| L08-1-07: dời dòng mô hình sang L08-1-08 | Chưa dời; L08-1-08 lặp lại công thức | Trang 07 vẫn mang ba phần tử mới, có một dòng trùng. |
| L08-1-07: nói vì sao dùng phi ví dụ | Chưa làm | **Lỗ hổng lớn nhất còn lại.** |
| L08-1-07/08: "mạng không tầng ẩn, trường hợp riêng Bài 07" | Chưa làm ở mạch 1 | Yêu cầu của tác giả cho mạch mở đầu chưa đạt. |
| L08-1-08: sửa ký hiệu, ghi quy ước dấu, "θ_ch ≠ θ_nh" | Đã làm | Tốt. |
| L08-1-08: hình hai tia và $q_*$ | Đã làm | Mang đúng ý chính. Còn hai lỗi: điểm cắt nội suy, θ không rõ nguồn (xem dưới). |
| L08-1-08: lời giải thành kết luận của mạch | Làm một phần | Có lý do cùng dấu. Thiếu "π\* cần trái dấu" và câu nối về đặc trưng chọn trước. |
| L08-1-09: dòng kết quả có điều kiện | Đã làm | Có. Nhưng cách nói khác L08-3-15 (xem dưới). |
| L08-1-09: "mạng tích chập (convolutional network)" | Chưa làm | Tên chưa giải thích, thiếu tên tiếng Anh. |
| Tinh chỉnh: "Quá nhiệt (Q)" trùng chữ Q; giải thích Atari | Chưa làm | Nhỏ. |

Tóm lại, khoảng hai phần ba đề xuất đã làm, phần lớn làm tốt. Hai đề xuất ưu tiên 1 có tác động lớn nhất vẫn còn: lý do dùng phi ví dụ, và quan hệ "trường hợp riêng".

---

## Kiểm trình tự NT-RL-14 (mười bước) cho cả bài

Chỉ các bước nằm trong mạch 1 được tính vào điểm.

| # | Bước | Trang | Nhận xét |
|---|---|---|---|
| 1 | Bài toán | L08-1-06 | Có. Giả thiết Markov và $p$ đã gắn vào hình. Định nghĩa chưa gọi tên bài toán, chưa có chữ "mạng". |
| 2 | Ví dụ | L08-1-07 | Có, nhưng tự nhận "phi ví dụ" mà không nói lý do dùng. L08-1-04 lại xếp xe đua vào bài toán. **Trừ ở Mạch dẫn dắt.** |
| 3 | Ứng dụng có nguồn | L08-1-09 | Có, kèm dòng kết quả. Nhưng đứng **sau** L08-1-08, mà L08-1-08 là một tính chất (giới hạn biểu diễn của đặc trưng chọn trước). Thứ tự quy định là ví dụ → ứng dụng → tính chất. **Lệch nhẹ, trừ ở Mạch dẫn dắt.** |
| 4 | Tính chất | L08-2-11 đến L08-2-13 | Khớp: hai nguồn bất ổn được đo bằng số sau vòng rút gọn L08-2-08 đến L08-2-10. |
| 5 | Ý tưởng kèm một cập nhật tính tay | L08-3-08 | Có. |
| 6 | Listing | L08-3-09, L08-3-10 | Có, chia hàm con có tên. |
| 7 | Chạy tay hiện dần | L08-3-11 | Có. |
| 8 | Cài đặt | L08-3-13 | Có, dạng bảng, không có mã. |
| 9 | Đánh giá | L08-3-14 đến L08-3-19 | Có phép thử loại bỏ thành phần và phản ví dụ hai trạng thái. Mệnh đề về mẫu cũ (L08-3-06, L08-3-07) nay nằm trong phần đánh giá: đã sửa so với lần trước. L08-3-17 nêu chệch lên của phép cực đại như giới hạn mở. |
| 10 | Cải tiến, bài tập | Mạch 4, 5 (vòng rút gọn); bài tập L08-2-15, L08-3-21, L08-4-07, L08-5-07; lời giải tổng hợp L08-5-08 | Có. Câu "Sau tiền xử lý" ở L08-1-05 đã gỡ phần lớn chỗ nói trước nội dung chồng khung. |

Khung mở đầu (bìa, tiên quyết, mục tiêu, nội dung, bài toán, vấn đề trung tâm) đủ và đúng thứ tự. Bìa không có câu luận điểm.

## Kiểm yêu cầu của tác giả cho mạch 1

| Yêu cầu | Tình trạng |
|---|---|
| Giới hạn Bài 07: đặc trưng chọn trước không đủ | L08-1-05 nêu cho Atari. L08-1-08 cho bằng chứng trên xe đua, nhưng không có câu nào gọi đó là giới hạn của Bài 07. |
| Bộ ba bất ổn vẫn còn với hàm phi tuyến | Đạt (L08-1-02). |
| Bài toán học $Q_\theta(o,a)$ bằng mạng nơ-ron | Gần đạt. L08-1-06 không có chữ "mạng", phải ghép với hình L08-1-05. |
| Xe đua: γ = 1/2, α = 1/4, quan sát là mức nóng | Đạt (L08-1-07). |
| Chạy tay bằng mạng không tầng ẩn, trùng Bài 07 ("trường hợp riêng") | **Chưa đạt ở mạch 1.** |
| Ứng dụng có nguồn | Đạt (L08-1-09). |
| "Câu hỏi:" | Đạt (L08-1-08). |
| Khung khái niệm: định nghĩa → ví dụ → phi ví dụ → tính chất → liên hệ thực tế | Có định nghĩa (06), phi ví dụ (07), tính chất (08), liên hệ thực tế (09). Thiếu một ví dụ dương gắn nhãn sau định nghĩa. Phi ví dụ không nói nó vi phạm thuộc tính nào ("hầu hết $O_t$ chỉ gặp một lần"). |
| Mọi tên được giải thích ở lần dùng đầu | Còn "mạng tích chập" (09), "Atari" (04, 05), "bước tỉ lệ gradient" (04). |
| Không có cụm cụt | Còn "bước tỉ lệ gradient", "bước theo tọa độ" (04). Lời giải L08-1-08 thiếu vế "nên cùng dấu". |
| Giả thiết đúng | Mục tiêu 4 đã đúng. L08-1-09 "thắng các phương pháp dùng đặc trưng chọn tay ở 43 trò" khác cách nói ở L08-3-15 ("hơn phương pháp học tăng cường tốt nhất trước đó ở 43 trò"). Chữ "thắng các phương pháp" dễ hiểu thành thắng mọi phương pháp. |
| Ranh giới với Bài 06–07 và Bài 09 | Đúng. |

---

## Góp ý theo trang, xếp theo ưu tiên

Đếm từ hai tệp, cả bài có 72 trang, đúng trần. Mọi đề xuất dưới đây giữ nguyên 10 trang, chỉ đổi chữ, đổi hình hoặc đổi thứ tự.

### Ưu tiên 1: L08-1-07 nói rõ vai trò của xe đua và quan hệ với Bài 07

- **Bỏ** dòng "Chạy tay dùng $Q_\theta(o,a)=o\,\theta_a$", **thay** bằng: "Chạy tay: mạng không tầng ẩn $Q_\theta(o,a)=o\,\theta_a$, trường hợp riêng trùng hàm tuyến tính Bài 07."
- **Thay** dòng cuối bằng: "Hai quan sát gặp lại nhiều lần, nên xe đua là phi ví dụ; đủ nhỏ để tính tay." Câu này nêu đúng thuộc tính bị vi phạm và lý do vẫn dùng.
- Ước lượng: khoảng 40–42 âm tiết, sát trần. Nếu vượt, có hai cách:
  - Chuyển chú giải "ch: chậm, nh: nhanh" thành nhãn ngắn ngay dưới chuỗi chuyển.
  - Hoặc rút "viền: tối ưu" thành "viền: π\*".
- **L08-1-04:** đổi nhãn "Atari, xe đua" thành "Atari · tính tay: xe đua", để khỏi mâu thuẫn với L08-1-07.

### Ưu tiên 2: L08-1-08 sửa hình và viết lời giải thành kết luận

**Hình**
- Bỏ hai đường nội suy $q_*$ và nhãn "cắt tại o ≈ 1,06".
- Ở mỗi mức $o=1$ và $o=2$, giữ hai điểm rỗng của $q_*$ và vẽ một ngoặc đứng ghi hiệu:
  - Mát: "nhanh − chậm = 7/2 − 11/4 = +3/4";
  - Nóng: "nhanh − chậm = −10 − 5/2 = −25/2".
- Gắn một nhãn cho hai tia: "θ = (5/8; −5): sau lượt 1, Bài 07".
- Ở $o=1$ và $o=2$ ghi "Δ = −45/8" và "Δ = −45/4".
- Chú giải: "tia: Δ(2) = 2Δ(1), cùng dấu · $q_*$: đổi dấu".
- Như vậy hình có dòng thay số từ ví dụ. Nó cũng cho thấy chính Q-learning bán gradient của Bài 07 dừng ở "luôn chậm", tức là giới hạn của Bài 07 được đo trên ví dụ chung.

**Chữ**
- Bỏ dòng "$Q_\theta(o,a)=o\,\theta_a$" (đã có ở L08-1-07 và trong công thức Δ). Giữ "Δ(o) > 0: chọn nhanh".
- Lời giải: "Lời giải: B. Hai hiệu cùng dấu, còn π\* cần trái dấu; đặc trưng chọn trước không đủ."
- Đổi phương án A thành "cả bốn chính sách tất định".
- Sau khi bỏ dòng trùng, trang còn ≤ 4 ký hiệu nội dòng. Hiện trang có 5, vượt trần 4.

### Ưu tiên 3: đổi chỗ L08-1-08 và L08-1-09

- Thứ tự mới: xe đua (07) → ứng dụng Atari (09) → câu hỏi giới hạn biểu diễn (08) → vấn đề trung tâm (10).
- Thứ tự này đúng NT-RL-14 (ví dụ → ứng dụng → tính chất).
- Kết luận "đặc trưng chọn trước không đủ" của L08-1-08 khi đó đứng ngay trước câu hỏi "khi quan sát quá lớn để thiết kế đặc trưng…". Chỗ chuyển đột ngột từ câu hỏi trắc nghiệm sang ứng dụng biến mất.

### Ưu tiên 4: L08-1-06 viết định nghĩa có chủ ngữ

- Viết lại hộp: "Định nghĩa. Điều khiển từ quan sát lớn: hầu hết $O_t$ chỉ gặp một lần; từ tương tác, học mạng $Q_\theta(o,a)$ để chính sách tham lam có lợi tức kỳ vọng cao."
- Nếu còn chỗ (trang hiện khoảng 35 âm tiết), thêm "Ví dụ. Ảnh Atari, $2^{28\,224}$ quan sát." để khung định nghĩa → ví dụ hiện rõ.
- Có thể chuyển "p cố định, chưa biết" thành nhãn trên khung phân phối của hình để có chỗ.

### Ưu tiên 5: L08-1-09 và L08-1-04, tên và cách nói

**L08-1-09**
- Câu kết quả: "Ở 43 trên 49 trò, DQN hơn phương pháp học tăng cường tốt nhất trước đó, vốn dùng đặc trưng chọn tay." Câu này khớp L08-3-15 và đúng điều kiện của Mnih và cộng sự (2015).
- Trong hình: "mạng tích chập (convolutional network)".

**L08-1-04**
- Đổi "bước tỉ lệ gradient" thành "bước tỉ lệ thang gradient", "bước theo tọa độ" thành "bước chia theo từng tọa độ".
- Đổi "vận tốc" thành "hướng bay" cho khớp L08-5-01.
- Dưới khối Tiền xử lý thêm "cắt phần thưởng". Mục tiêu 5 (L08-1-03) và mạch 5 đều có nội dung này, mà sơ đồ chưa có.

### Tinh chỉnh

- **L08-1-02:** "Ký hiệu: θ thay w; quan sát O thay trạng thái S." Để bù chỗ, rút nhãn (1) thành "(1) sai số TD".
- **L08-1-02:** "Với mạng, vẫn đủ ba yếu tố của bộ ba bất ổn (deadly triad): …" đọc trọn câu hơn "Mạng vẫn đủ…".
- **L08-1-07:** viết đủ "Quá nhiệt" ở cuối chuỗi chuyển, vì chữ "Q" trùng hàm Q.
- **L08-1-04:** hai hộp giới hạn dưới cùng xếp ngược thứ tự mũi tên ("một khung…" nằm trên "bước…") và sát chân trang. Nên dàn lại cho đều.

---

## Điểm trừ

1. **L08-1-07 và L08-1-04, Mạch dẫn dắt:** ví dụ chung tự nhận là phi ví dụ mà không nói lý do dùng, cũng không nói nó vi phạm thuộc tính nào. Sơ đồ L08-1-04 lại xếp xe đua vào bài toán. Sửa theo ưu tiên 1.
2. **L08-1-07, L08-1-08, Từ lý thuyết đến thuật toán:** thiếu "mạng không tầng ẩn, trường hợp riêng trùng Bài 07". Kết quả cùng dấu không được nối thành "đặc trưng chọn trước không đủ, cần đặc trưng học được". Sửa theo ưu tiên 1 và 2.
3. **L08-1-08, Liên kết ví dụ–toán:** θ của hai tia không có nguồn trên trang. Không có dòng thay số cho Δ, cũng không có hiệu của $q_*$. Sửa theo ưu tiên 2.
4. **L08-1-08, Trực quan hóa:** đường nội suy và điểm cắt o ≈ 1,06 không có nghĩa với quan sát rời rạc, dễ gây hiểu sai. Sửa theo ưu tiên 2.
5. **L08-1-08 đứng trước L08-1-09, Mạch dẫn dắt (lệch NT-RL-14):** tính chất đứng trước ứng dụng. Chỗ chuyển từ lời giải trắc nghiệm sang Atari thiếu lý do. Sửa theo ưu tiên 3.
6. **L08-1-06, Hiểu trực quan thuật toán (đặc tả bài toán):** định nghĩa không gọi tên bài toán, không nói $Q_\theta$ là mạng, không có ví dụ dương gắn nhãn. Sửa theo ưu tiên 4.
7. **L08-1-07, mật độ:** mang ba phần tử mới ($\tau_k$, mô hình $o\theta_a$, nhận định phi ví dụ), khoảng 39 âm tiết, có một dòng trùng với L08-1-08.
8. **L08-1-04, Hiểu trực quan thuật toán:** "bước tỉ lệ gradient" bị cụt, không kể được đó là giới hạn gì. "Vận tốc" lệch thuật ngữ với mạch 5.
9. **L08-1-09, giả thiết và tên:** cách nói số 43 trò lệch với L08-3-15. "Mạng tích chập" chưa giải thích.

## Câu hỏi cho tác giả

1. Ô xám "1 . k" ở góc phải dưới mỗi trang là số trang của reveal.js. Nếu đó chỉ là phần tử điều hướng của khuôn trang, không phải "huy hiệu số", thì không trừ điểm. Câu hỏi này lặp lại lần trước vì chưa có trả lời.
2. Sơ đồ neo phải là chuỗi tuyến tính, nên hộp "một khung thiếu vận tốc" treo dưới mũi tên đi ra từ bộ tối ưu. Thực ra đó là giới hạn của DQN trên Atari, và bảng ở L08-6-01 cũng đặt nó ở hàng DQN. Có được treo hộp này từ khối DQN không? Nếu không, chỉ đổi chữ thành "vẫn còn: một khung thiếu hướng bay". Điểm này không tính vào điểm.

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa 8 và 9: lý do cần mạng và cần học ổn định đã kể được từ L08-1-02, L08-1-05, L08-1-08, nhưng vai trò của xe đua (tự nhận là phi ví dụ) vẫn không rút ra được từ L08-1-07. |
| Hiểu trực quan thuật toán | 8 | Mốc 8: đặc tả bài toán và sơ đồ xem trước đã kể được (có "Markov", $p$, "mục tiêu: θ cũ"), còn phải đoán ở hai chỗ: định nghĩa L08-1-06 không có chữ "mạng", "bước tỉ lệ gradient" ở L08-1-04 bị cụt. |
| Mạch dẫn dắt | 8 | Mốc 8: mỗi trang đẩy câu hỏi thêm một bước, nhưng ví dụ chung tự nhận là phi ví dụ mà không có lý do, và L08-1-08 đứng trước ứng dụng, lệch NT-RL-14. |
| Trực quan hóa | 8,5 | Giữa 8 và 9: mọi cấu trúc và so sánh đều đã có hình, kể cả hình mới ở L08-1-08, nhưng hình đó còn điểm cắt nội suy vô nghĩa và θ không rõ nguồn. |
| Liên kết ví dụ–toán | 8 | Mốc 8: Δ đã đúng ký hiệu, có quy ước dấu và nối được với $q_*$, nhưng θ của hai tia chưa có nghĩa trên trang và chưa có dòng thay số cho Δ hay cho hiệu $q_*$. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa 8 và 9: cỡ bảng có dòng tính, giới hạn biểu diễn có cả dòng chứng minh lẫn hình; chỉ còn thiếu câu kết luận nối giới hạn đó về đặc trưng chọn trước. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa 8 và 9: sơ đồ L08-1-04 nối mỗi giới hạn với thành phần sửa nó, nhưng kết quả L08-1-08 chưa được nối tới nhu cầu cần tầng ẩn tự học đặc trưng. |
