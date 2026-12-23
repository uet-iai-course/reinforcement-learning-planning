# Nhận xét của Claude CLI (thay Codex): storyboard mạch 3 "Phần thưởng và lợi tức", Bài 01 (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `a4ee3a0` cộng thay đổi chưa commit; 12 trang (L01-3-01, L01-3-02, L01-3-03, L01-3-04, L01-3-05, L01-3-06, L01-3-07, L01-3-08, L01-3-00, L01-2-08, L01-1-09, L01-4-00).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach3-2026-12-23-vong2.md`.
- Điểm: Ý đồ của mạch 9,0; Hiểu trực quan thuật toán 9,0; Mạch dẫn dắt 8,5; Trực quan hóa 8,5; Liên kết ví dụ–toán 9,0; Cân bằng trực giác–chứng minh 9,0; Từ lý thuyết đến thuật toán 9,0. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,50).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 3 "Phần thưởng và lợi tức", Bài 01: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

Phần này đã được chỉnh sửa theo nhận xét lần trước (tệp `nhan-xet-truoc.md`). Hãy nhận xét bản sau chỉnh sửa: đề xuất nào đã được thực hiện và thực hiện tốt đến đâu, còn điều gì cần sửa.

Phân tích dưới góc nhìn của sinh viên để gợi ý cách trình bày tốt hơn, trực quan hơn. Kiểm thêm trình tự của học phần (NT-RL-14): với bài khái niệm này, mạch mở đầu nêu bài toán, ví dụ chung và ứng dụng thực tế có nguồn; các mạch khái niệm đi theo vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra; mạch thuật toán có ý tưởng kèm một cập nhật tính tay, listing đủ bước chia hàm con, chạy tay hiện dần ngay sau listing, điểm cài đặt, đánh giá; mạch cải tiến mở bằng giới hạn cụ thể của thuật toán trước; mỗi mạch thuật toán có một "Câu hỏi:" và trang "Bài tập: …" cuối mạch. Nêu chỗ lệch trình tự như một điểm trừ của "Mạch dẫn dắt".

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
- Số âm tiết mỗi trang (chữ ngoài KaTeX, mỗi công thức nội dòng tính 1, nhãn hình dài hơn 5 âm tiết tính đủ; tiêu đề, công thức hiển thị, ghi chú diễn giả không tính): trang nội dung nhắm 30, trần 40; trang có hình nhắm 20, trần 30; trang "Tính đúng: …", "Hội tụ: …", "Ý tưởng chứng minh: …" trần 50; trang "Mục tiêu", "Nội dung", "So sánh …", "Bảng tổng kết", "Tổng kết …", "Tài liệu tham khảo" và trang "Bài tập: …" không có lời giải trên mặt trang trần 60 (theo `deck_lint.py`); số trong ô bảng không tính. Chữ trong khối mã giả `<pre>` không tính, giới hạn theo dòng: mỗi thủ tục ≤ 20 dòng, một trang ≤ 2 cột, mỗi cột ≤ 14 dòng.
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

Mỗi điểm trừ phải dẫn mã trang (hoặc mục) và tên tiêu chí bị trừ. Điểm trừ chỉ sửa được bằng cách trái một luật cố định ở trên thì không tính vào điểm; ghi riêng các điểm đó trong mục **Câu hỏi cho tác giả** ở cuối báo cáo, trước bảng điểm.

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-3-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
Cuối báo cáo, chấm điểm phần này trên thang 10 theo 7 tiêu chí, ghi đúng một bảng Markdown ba cột `Tiêu chí | Điểm | Mốc`, mỗi tiêu chí một dòng, điểm là một số (ví dụ 8,5), cột Mốc ghi mốc của thang đã dùng (7, 8 hay 9) kèm một câu lý do: Ý đồ của mạch; Hiểu trực quan thuật toán; Mạch dẫn dắt; Trực quan hóa; Liên kết ví dụ–toán; Cân bằng trực giác–chứng minh; Từ lý thuyết đến thuật toán. "Ý đồ của mạch" và "Hiểu trực quan thuật toán" chỉ được từ 9 trở lên khi mục Kể lại như sinh viên làm được đầy đủ chỉ từ mục "Mặt trang" và hình dự kiến. "Liên kết ví dụ–toán" chỉ được từ 9 trở lên khi ý 3 làm được đầy đủ.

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
# Nhận xét bản sửa 3: storyboard mạch 3 "Phần thưởng và lợi tức" (Bài 01)

**Phạm vi.** Mạch 3 là mạch khái niệm (`khai-niem`), nên các yêu cầu riêng của mạch thuật toán (listing, chạy tay, cài đặt, đánh giá, trang "Bài tập: …") không áp vào đây. Trình tự được kiểm theo chu trình vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra. Báo cáo dùng mã trang mới: câu hỏi nay là L01-3-08, luật một bước là L01-3-07, thế cờ sau nước đi là L01-3-06, giả thuyết là L01-3-05.

---

## Kể lại như sinh viên

*(Chỉ dựa trên mục "Mặt trang" và hình dự kiến của L01-3-00 … L01-3-08.)*

### 1. Ý đồ của phần này

Từ thế cờ $p$, nước X 4 dẫn tới ván thắng và nước X 1 dẫn tới ván thua. Nhưng ở cả hai ván, phần thưởng của nước đầu đều bằng 0, nên nhìn phần thưởng một bước thì không biết nước nào tốt (L01-3-01). Phần này cộng mọi phần thưởng đến sau một nước thành lợi tức và tính lợi tức ngược từ cuối ván. Kết quả là 1 và 0, nên hai nước được phân biệt (L01-3-04). Sau đó: một nước còn mở ra nhiều ván vì O đi ngẫu nhiên, nên lấy trung bình của lợi tức. Với mã hóa (1, 0, 0), trung bình đó là xác suất thắng (L01-3-05). Phần này kết thúc bằng phát biểu đầy đủ bài toán: X chọn thế cờ sau nước đi, O đi theo một quy tắc ngẫu nhiên mà X không biết, luật một bước quyết định thưởng và lúc hết ván, và X chọn nước để làm lớn kỳ vọng của lợi tức (L01-3-06, L01-3-07).

Phần này kể lại trọn được. Chỉ có một chỗ phải đoán nhẹ. Dòng dẫn ở L01-3-00 viết "Tổng phần thưởng … cho phát biểu đầy đủ của bài toán". Thoạt đọc em không hiểu tổng phần thưởng "cho" phát biểu bài toán theo nghĩa nào. Đọc hết mạch em mới thấy ý là "lợi tức thành mục tiêu của bài toán".

### 2. Các thủ tục xuất hiện trong mạch

Mạch không có thuật toán. Có ba thủ tục em phải làm lại được.

**(a) Tính lợi tức ngược (L01-3-03, L01-3-04)**
- *Ý tưởng:* một số đã tóm được cả phần ván còn lại, nên lợi tức ở mỗi bước chỉ cần cộng thêm một phần thưởng.
- *Cách làm:* ở cuối ván, lợi tức bằng 0 vì không còn thưởng. Lùi một bước thì cộng phần thưởng của chuyển đó vào số vừa có. Lặp lại tới đầu ván. Ván thắng cho 0, rồi 1, rồi 1. Ván thua cho 0, rồi 0.
- *Vì sao giải được vấn đề:* lợi tức đầu ván đã gom phần thưởng 1 đến muộn, nên ra "1 và 0, dù $R_1$ như nhau".
- *Khác cộng thẳng theo định nghĩa ở đâu:* mỗi hàng chỉ một phép cộng. Dòng robot cho thấy khi phần thưởng khác 0 ở nhiều bước thì các lợi tức khác nhau (1; 0,9; 0,8; 0,7) và mỗi số chỉ cách số sau một phép cộng. Phần này kể lại được.

**(b) Lấy kỳ vọng theo nước của O (L01-3-05)**
- *Ý tưởng:* một nước của X mở ra nhiều ván ("một nước, nhiều ván"), nên đánh giá nước bằng trung bình lợi tức.
- *Cách làm:* sau "X 1 từ p", O chọn đều một trong ba ô 4, 6, 9. Sau O 4 hay O 6, X đánh 9 và thắng, lợi tức 1. Sau O 9, O thắng, lợi tức 0. Trung bình là 2/3.
- *Vì sao giải được vấn đề:* lợi tức chỉ là 1 hoặc 0, nên trung bình của nó là tỉ lệ ván thắng.
- *Khác (a) ở đâu:* (a) tính cho một ván đã chơi, còn (b) tính trên mọi ván có thể xảy ra sau một nước.
- Chỗ phải đoán nhẹ: hình không nói vì sao X chọn đúng ô 9. Em tự hiểu là X đi nước thắng ngay. Trang chưa cho thấy trung bình còn phụ thuộc cách X đi về sau, nhưng mạch 4 sẽ nói điều này.

**(c) Luật một bước (L01-3-06, L01-3-07)**
- *Ý tưởng:* một bước gồm X đi rồi O đi. X quyết định thế cờ sau nước đi, còn phần ngẫu nhiên nằm ở nước của O.
- *Cách làm, theo hình `luat-mot-buoc.svg`:*
  - X đặt quân. Nếu X thắng thì thưởng 1 và hết ván (như X 6 ở $q$).
  - Nếu chưa thắng mà bàn đầy thì thưởng 0 và hòa.
  - Nếu không, ta có thế cờ sau nước đi và O đi.
  - Nếu O thắng hoặc bàn đầy thì thưởng 0 và hết ván (như X 1, O 9).
  - Nếu không, thưởng 0 và lại đến phiên X (như X 4, O 1).
- *Vì sao cần:* luật này cho biết mỗi lá được thưởng bao nhiêu và khi nào hết ván. Đó chính là dữ kiện để tính lợi tức ở (a).
- *Kể lại được:* các nút, thứ tự xét, phần thưởng ở lá và nhánh hòa đều có trên hình. Nhãn "ví dụ: chọn đều" gỡ được mâu thuẫn cũ với "X không biết".
- Chỗ phải đoán nhẹ (L01-3-06): câu "phần ngẫu nhiên chỉ nằm ở nước của O" có trên trang, nhưng hình chỉ vẽ một nước O 1. Em chỉ biết điều này qua câu chữ, không thấy nó trên hình.

### 3. Công thức chính

- **$G_t=R_{t+1}+(R_{t+2}+\dots+R_T)$ (L01-3-02).**
  - (1) là thưởng của chuyển ngay sau bước $t$. (2) là mọi thưởng về sau, tới cuối lượt.
  - $T$ là số nước của X (L01-3-01), nên ván thắng có $T=2$ và ván thua có $T=1$, khớp số mũi tên trên hình.
  - Thay số: ván thắng $0+1=1$, ván thua $0$. Kể lại được.
- **$G_t=R_{t+1}+G_{t+1}$, $G_T=0$ (L01-3-03).**
  - (1), màu gạch, là thưởng kế tiếp. (2), màu xanh, là lợi tức từ bước sau, ứng với ngoặc trong "từ q: 1".
  - $G_T=0$ vì "hết thưởng: 0". Nhãn "từ p: 0 + 1 = 1" là dòng thay số.
  - Chỗ nhỏ: "Chứng minh. Tách $R_{t+1}$ khỏi tổng" chưa nói phần còn lại chính là $G_{t+1}$. Em phải tự nhận ra rằng chú giải "(2) về sau" giống hệt ở L01-3-02.
- **"Kỳ vọng của $G_0$ là xác suất thắng" (L01-3-05).** Lá ghi 1 hoặc 0, các nhánh ghi "O chọn đều", và trung bình là 2/3. Kể lại được.
- **$\sigma(\cdot\mid\tilde s)$ (L01-3-07).** Đây là xác suất O chọn mỗi ô trống của $\tilde s$, cố định, và X không biết. Ví dụ của bài dùng cách chọn đều. Dấu "$\cdot$" chỉ được hiểu ngầm là "ô trống", nhưng câu chữ đủ để đoán đúng.
- **"Mục tiêu của X: chọn nước để làm lớn kỳ vọng của $G_0$" (L01-3-07).** X chọn nước, và nhờ L01-3-06, chọn nước nghĩa là chọn $\tilde s$. Kể lại được.

**Kết luận của phần kể lại:** không còn chỗ nào "không rút ra được từ trang chiếu". Còn bốn chỗ phải đoán nhẹ: dòng dẫn L01-3-00, nước X 9 ở L01-3-05, tính ngẫu nhiên chưa được vẽ ở L01-3-06, và dòng chứng minh L01-3-03.

---

## Đề xuất lần trước đã được thực hiện đến đâu

| Đề xuất (nhận xét trước, mã cũ → mã mới) | Trạng thái | Đánh giá |
|---|---|---|
| Đặc tả hình `luat-mot-buoc.svg` (L01-3-08 → **L01-3-07**) | Làm đủ | Đúng thứ tự bốn bước của Định nghĩa 01.11. Có nhánh hòa, phần thưởng ở mỗi lá và mũi tên quay về gốc. Đây là sửa đổi có ích nhất của bản này. |
| Giải nghĩa $\sigma$, gỡ mâu thuẫn "chọn đều / không biết" | Làm đủ | "ô trống của $\tilde s$ với xác suất …" cùng nhãn "ví dụ: chọn đều" là đủ. |
| Dòng mục tiêu có "chọn nước" | Làm đủ | Đã nối sang chính sách ở mạch 4. |
| Chuyển câu hỏi ra cuối mạch, sửa lời giải | Làm đủ về vị trí | Câu hỏi thực chất vẫn chỉ kiểm cụm 1, và hàng $t=1$ của bảng L01-3-04 ($R_2=1$, $G_2=0$) đã trả lời sẵn. Lời giải dừng ở "$T=t+1$" mà chưa viết $G_{t+1}=G_T=0$ (xem Ưu tiên 1). |
| L01-3-06 → **L01-3-05**: nhãn "một nước, nhiều ván", "O chọn đều", lá "X 9, thắng: 1" | Làm đủ | Cụm 2 đã có vấn đề mở, nhưng thứ tự đọc trên trang còn ngược (xem Ưu tiên 2). |
| L01-3-07 → **L01-3-06**: dòng công dụng, nhãn ngoặc "một bước, thưởng 0", sửa "S0", "S1" thành yêu cầu dựng chính thức | Làm đủ | Công dụng đã nằm trên mặt trang. Hình chưa vẽ ra ý "phần ngẫu nhiên ở O". |
| L01-3-03: đưa $G_T=0$ vào công thức hiển thị, nhãn "từ p: 0 + 1 = 1" | Làm đủ | Hết hiểu nhầm $G_T=0$ là giả thiết. Phần tùy chọn "còn lại là $G_{t+1}$" chưa làm. |
| L01-3-01: dòng "dừng sau $T$ nước của X" | Làm đủ | $T$ hết phải đoán. |
| L01-3-04: mũi tên nối hàng | Không làm, có lý do | Lý do chấp nhận được: màu `term-b` và fragment theo thứ tự tính đã nối các hàng. |
| L01-3-04: dòng robot đủ bốn $G_t$, bỏ chữ "bước" | Làm đủ | Cho thấy điều Tic-tac-toe không cho thấy. |
| L01-3-05: câu "Giả thiết:" theo đúng ghi chú | Làm đủ | Tốt. |
| Sổ sách ký hiệu (lượt, $\sigma$) | Làm đủ | Sau khi đánh lại mã, $\sigma$ ở `L01-3-07` đã đúng. Còn một lỗi nhỏ: cột "Nhắc lại" của dòng "lượt" ghi "`L01-3-02` (tiêu đề)", nhưng tiêu đề trang đó là "Lợi tức (return)". Chữ "lượt" nằm ở dòng định nghĩa, và trang này ngay sau trang đặt, nên không phải nhắc lại cách ≥ 5 trang. |
| Mục "Câu chuyện": thống nhất "giả thuyết phần thưởng" | Làm đủ | Tốt. |

Nhìn chung, ba chỗ yếu lớn của bản trước đã được sửa đúng hướng: L01-3-07 chưa có đặc tả hình, cụm 2 chưa có vấn đề mở, và $T$ cùng $\sigma$ còn phải đoán. Chỗ còn lại dồn vào trang kiểm tra cuối mạch.

---

## Đối chiếu trình tự (chu trình khái niệm)

| Bước | Cụm 1: lợi tức | Cụm 2: mục tiêu và bài toán |
|---|---|---|
| Vấn đề | L01-3-01 | nhãn hình "một nước, nhiều ván" (L01-3-05) |
| Trực giác | "Trực quan." ở L01-3-02, L01-3-03 | hình L01-3-05; dòng công dụng L01-3-06 |
| Ví dụ | hai ván L01-3-01, thay số L01-3-02 | nhánh X 1 (L01-3-05), ván thắng (L01-3-06) |
| Phát biểu | L01-3-02, L01-3-03 | L01-3-05, L01-3-06, L01-3-07 |
| Vận dụng | bảng L01-3-04 | các nhãn ví dụ trên hình L01-3-07 |
| Kiểm tra | L01-3-08 | **mỏng**: L01-3-08 chỉ chạm nhánh "X thắng" |

Các điểm trừ của **Mạch dẫn dắt**:
1. **L01-3-08: cụm 2 gần như không được kiểm.** Câu hỏi hỏi về một trường hợp mà bảng L01-3-04 đã cho đáp số. Nó không đòi dùng luật một bước ở một nhánh chưa có ví dụ, cũng không đòi dùng $\tilde s$ hay $\sigma$.
2. **L01-3-05: thứ tự đọc ngược chu trình.** Mặt trang mở bằng "Giả thiết:" (phát biểu), rồi mới đến mã hóa và hình (ví dụ). Vấn đề "một nước, nhiều ván" nằm trong hình, sau cùng.

---

## Góp ý theo trang

Mọi đề xuất giữ nguyên 72 trang. Số âm tiết là ước tính, cần đo lại bằng `dem_mat_do.py`.

### Ưu tiên 1

**L01-3-08 (Mạch dẫn dắt, Hiểu trực quan thuật toán).** Thay câu hỏi bằng một tình huống mà bảng không trả lời sẵn. Tình huống mới vẫn giữ hiểu nhầm cần kiểm ("số 1 thuộc $G_{t+1}$") và thêm một nhánh của luật một bước chưa có ví dụ: hòa sau nước của O. Ván này có trong ghi chú: ở $q$, X 9, O 6, bàn đầy, hòa.
- Tiêu đề: "Lợi tức sau chuyển cuối".
- "**Câu hỏi:** ở $q$, X 6 thắng; X 9 thì O 6, hòa. $G_{t+1}=0$ ở (A) chỉ X 9, (B) chỉ X 6, (C) cả hai?"
- "**Lời giải:** (C): cả hai nhánh hết ván, $G_{t+1}=G_T=0$; số 1 của X 6 thuộc $G_t$." (fragment)
- Khoảng 38/40 âm tiết, 4 ký hiệu nội dòng.
- Sinh viên nghĩ số 1 thuộc $G_{t+1}$ sẽ chọn (A). Sinh viên chưa nắm nhánh "O thắng hay đầy?" ở L01-3-07 sẽ chọn (B). Lời giải viết thẳng $G_{t+1}=G_T=0$, không để sinh viên tự nối "$T=t+1$" với $G_T=0$.
- Nếu tác giả muốn giữ đề cũ thì ít nhất sửa lời giải thành "… $T=t+1$, nên $G_{t+1}=G_T=0$; số 1 nằm trong $G_t$."

### Ưu tiên 2

**L01-3-05 (Mạch dẫn dắt). Đảo thứ tự trên mặt trang, không đổi số âm tiết:**
1. hình `loi-tuc-sau-x1.svg` trước (cột trái hoặc phía trên), với nhãn "một nước, nhiều ván" đọc đầu tiên;
2. "Với $(1,0,0)$ cho (thắng, hòa, thua), kỳ vọng của $G_0$ là xác suất thắng.";
3. "**Giả thiết:** mọi mục tiêu viết được thành làm lớn kỳ vọng tổng phần thưởng." ở cuối, như bước khái quát.

Trang khi đó đi đúng vấn đề → ví dụ → phát biểu. Tùy chọn: đổi lá thành "X 9 thắng ngay: 1" (5 âm tiết, không tính) để thấy X chọn 9 vì 9 thắng ngay.

**L01-3-06 (Trực quan hóa). Vẽ ra ý "phần ngẫu nhiên chỉ nằm ở nước của O".**
- Từ bàn viền đậm "sau nước đi", vẽ thêm hai mũi tên mờ, nhãn "O 6" và "O 9", tỏa ra cạnh mũi tên đậm "O 1" dẫn tới $q$. Hai mũi tên mờ kết thúc bằng dấu "…".
- Ngoặc "môi trường" trùm cả ba mũi tên.
- Hình khi đó cho thấy X chỉ quyết định tới bàn viền đậm, còn sau đó rẽ nhánh. Hình cũng nối với chùm ba nhánh O ở L01-3-05, vì gốc "X 1 từ p" ở đó cũng là một thế cờ sau nước đi.
- Tùy chọn: vẽ bàn gốc ở L01-3-05 cùng kiểu viền đậm, để khi sang L01-3-06 sinh viên nhận ra kiểu đó.

**L01-3-00 (Ý đồ của mạch). Sửa dòng dẫn** thành "Tổng phần thưởng sau một nước phân biệt ván thắng với ván thua, và thành mục tiêu của bài toán." (20 âm tiết, ≤ 25). Câu mới nói rõ vì sao nửa sau của mạch cần lợi tức. Dòng khóa nên thêm "thế cờ sau nước đi" trước "bài toán Tic-tac-toe", vì mạch 5 dựng bảng $V$ trên khái niệm này.

### Ưu tiên 3: tinh chỉnh

- **L01-3-03:** đổi dòng chứng minh thành "**Chứng minh.** Tách $R_{t+1}$, phần còn lại là $G_{t+1}$." (khoảng 30/30, 3 ký hiệu nội dòng). Trên nhãn "từ p: 0 + 1 = 1", tô số 0 màu `term-a` và số 1 màu `term-b` cho khớp hai số hạng.
- **L01-3-07:** hình có ba nút hỏi, bốn lá và một vòng lặp, cộng 28 âm tiết chữ (mức nhắm của trang có hình là 20). Nên đặt đường chính "không" theo một hàng ngang, các lá "có" rủ xuống dưới, mũi tên cong quay về gốc nằm trên cùng. Đặt dòng $\sigma$ thẳng dưới mũi tên "O đi" để mắt đọc liền.
- **Sổ sách:** sửa cột "Nhắc lại" của dòng "lượt, $T$" trong bảng ký hiệu (xem bảng trạng thái).

---

## Câu hỏi cho tác giả

1. **L01-3-07 có một hay ba phần tử mới?** Ngoài $\sigma$, trang còn có luật một bước và mục tiêu của X. Nếu cổng NT coi luật một bước (luật cờ đã biết, viết thành sơ đồ) và mục tiêu (hệ quả của giả thuyết ở L01-3-05) là phần tử mới, thì cách sửa duy nhất là tách thêm một trang. Deck đang ở trần 72 trang, nên điểm này không tính vào điểm. Báo cáo này coi trang chỉ có một phần tử mới.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 9 | Mốc 9: vấn đề (L01-3-01), lý do chuyển sang kỳ vọng ("một nước, nhiều ván") và đích của mạch (L01-3-07) đều kể lại được từ mặt trang; dòng dẫn L01-3-00 chỉ cần tinh chỉnh câu chữ. |
| Hiểu trực quan thuật toán | 9 | Mốc 9: tính ngược, lấy kỳ vọng và luật một bước kể lại được từng bước kèm lý do, khớp bảng fragment và sơ đồ có nhãn ví dụ; còn lại là tinh chỉnh ở L01-3-05, L01-3-06. |
| Mạch dẫn dắt | 8,5 | Giữa 8 và 9: mọi chỗ chuyển đã có lý do, nhưng kiểm tra L01-3-08 không chạm cụm 2 ngoài nhánh "X thắng" và L01-3-05 đặt phát biểu trước ví dụ. |
| Trực quan hóa | 8,5 | Giữa 8 và 9: hai ván, ngoặc lồng nhau, chùm nhánh O và sơ đồ luật một bước đều được vẽ; ý "ngẫu nhiên chỉ ở nước O" ở L01-3-06 còn nằm trong chữ. |
| Liên kết ví dụ–toán | 9 | Mốc 9: $R_{t+1}$, phần về sau, $G_{t+1}$, $G_T$, $T$, kỳ vọng và $\sigma$ đều có nghĩa trên trang, kèm thay số ("từ p: 0 + 1 = 1", bảng, 2/3, "ví dụ: chọn đều"). |
| Cân bằng trực giác–chứng minh | 9 | Mốc 9: định nghĩa, mệnh đề và giả thuyết đều có trực giác trên ví dụ chung, mệnh đề có dòng chứng minh và hình; dòng chứng minh chỉ cần nói thêm phần còn lại là $G_{t+1}$. |
| Từ lý thuyết đến thuật toán | 9 | Mốc 9: mỗi hàng bảng là một lần dùng hệ thức đệ quy, $\tilde s$ gắn với việc chọn nước, mục tiêu "chọn nước để làm lớn kỳ vọng" dẫn thẳng sang chính sách ở mạch 4. |
