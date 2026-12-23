# Nhận xét của Claude CLI (thay Codex): storyboard mạch 2 "Tác tử, môi trường và tín hiệu học", Bài 01 (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `a4ee3a0` cộng thay đổi chưa commit; 16 trang (L01-2-01, L01-2-02, L01-2-03, L01-2-04, L01-2-05, L01-2-06, L01-2-07, L01-2-08, L01-2-00, L01-1-10, L01-3-07, L01-4-01, L01-5-03, L01-4-02, L01-4-03, L01-3-00).
- Vòng sau chỉnh sửa; nhận xét trước: `nhan-xet-claude-storyboard-mach2-2026-12-23-vong1.md`.
- Điểm: Ý đồ của mạch 8,5; Hiểu trực quan thuật toán 8,5; Mạch dẫn dắt 8,0; Trực quan hóa 8,5; Liên kết ví dụ–toán 8,5; Cân bằng trực giác–chứng minh 8,5; Từ lý thuyết đến thuật toán 8,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đứng điểm so với vòng trước: không (trung bình các tiêu chí bắt buộc tăng +0,93).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 2 "Tác tử, môi trường và tín hiệu học", Bài 01: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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

Khi nêu vấn đề hoặc đề xuất, ghi mã trang (ví dụ L01-2-03). Viết báo cáo bằng tiếng Việt, định dạng Markdown; hình đề xuất thì mô tả bằng lời (thành phần, số liệu, chú thích).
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
# Nhận xét bản sửa storyboard mạch 2 "Tác tử, môi trường và tín hiệu học", Bài 01 (`L01-2-00` … `L01-2-08`)

## Kể lại như sinh viên

*Chỉ dựa vào mục "Mặt trang" và hình dự kiến.*

### 1. Ý đồ của mạch

Ở mạch trước, muốn tính cây trò chơi thì phải biết O chơi thế nào. Một ván đã chơi thì không cần biết điều đó (dòng đầu `L01-2-01`). Mạch 2 ghi ván X 4, O 1, X 6 thành một dãy: X thấy thế cờ, X chọn ô, phần còn lại (bàn cờ và O) trả lại thế cờ mới và phần thưởng. Theo `L01-2-06`, dãy đó là mọi dữ liệu X có khi chọn nước. Mạch đi từ ván cụ thể (`L01-2-01`) tới vòng tương tác (`L01-2-02`), dãy tương tác (`L01-2-03`), kiểm bằng ván thua (`L01-2-04`), rồi trạng thái, quan sát, lịch sử (`L01-2-05`, `L01-2-06`). Mạch kết bằng ý: phần thưởng không phải nhãn, đến trễ, và phụ thuộc nước X tự chọn (`L01-2-07`, `L01-2-08`).

Chỗ em còn phải đoán:
- **Vì sao bài Tic-tac-toe lại cần robot (`L01-2-05`).** Trang mở thẳng bằng "Robot chỉ thấy ô đang đứng". Ý "X thấy cả bàn" chỉ hiện ra ở dòng cuối, dưới dạng $O_t=S_t$. Em đoán robot được đưa vào để khái niệm dùng được cho bài toán không thấy hết. Trang không nói vì sao X cần phân biệt hai thứ này, nên đoạn này em kể được nhưng không thấy lý do.

### 2. Các cơ chế xuất hiện

Mạch không có thuật toán. Có ba cơ chế khái niệm.

**Vòng tương tác (`L01-2-01` … `L01-2-04`)**
- **Ý tưởng:** tách người chọn (X) khỏi mọi thứ còn lại. Mọi thứ còn lại, kể cả O, là môi trường.
- **Từng bước:** X thấy thế cờ rồi chọn ô. Bàn cờ và O đáp lại bằng thế cờ mới và một phần thưởng. Lặp lại tới hết ván. Dải bốn bàn cờ ở `L01-2-01` cho em thấy đúng quá trình này.
- **Vì sao giải được vấn đề:** `L01-2-02` định nghĩa môi trường là "mọi thứ ngoài tác tử". Vậy nước của O thuộc phản hồi, và X chỉ cần ghi lại điều đã xảy ra, không cần biết O chơi thế nào. Em kể được ý này từ trang.
- **Khác cây trò chơi:** cây cần biết O, ván đã chơi thì không (`L01-2-01`).
- **Chỗ phải đoán:** vì sao phần thưởng mang chỉ số $t+1$. Em suy ra từ thứ tự $A_0, R_1$ trong dãy. Hình `L01-2-02` không nói phần thưởng đến *sau* nước đi.

**Lịch sử (`L01-2-06`)**
- **Ý tưởng:** gom mọi thứ đã thấy, đã chọn, đã nhận tới lúc chọn nước. Dòng "Ý nghĩa:" nói rõ điều này và giải thích vì sao $H_t$ dừng ở $O_t$.
- **Vì sao bù được chỗ quan sát thiếu:** câu "Ở ô 3, lịch sử robot có hai lần 'phải', ở ô 1 chưa có" thì **không rút ra được từ trang chiếu** (`L01-2-06`, `L01-2-05`). Không trang nào cho biết robot có hành động "phải", cũng không cho biết robot đi từ ô 1 sang phải. Hình `L01-2-05` chỉ vẽ robot đứng ở ô 1. Kết luận "hai ô cùng quan sát nhưng khác lịch sử" em phải tự rút ra.

**Học tăng cường so với học có giám sát (`L01-2-07`, `L01-2-08`)**
- **Ý tưởng:** học từ con số đánh giá nước mình tự chọn, không học từ nhãn chỉ nước đúng.
- **Vì sao khác:** trong hình, ô "có giám sát" ghi "nhãn: ô 9". Ô "tăng cường" có X 1 và X 4 cùng nhận 0, một nước dẫn tới thua, một nước dẫn tới thắng. Em tự rút được "phần thưởng không chỉ ra nước đúng", dù trang không viết câu này.
- **Bảng `L01-2-08`:** cả bốn hàng giờ đều đọc được trên ván ("trễ, đến sau X 6", "có X 4 mới có $q$", "X 1 thì không gặp $q$").

### 3. Công thức chính

**Dãy $O_0, A_0, R_1, O_1, A_1, R_2$ và dòng thay số $p, 4, 0, q, 6, 1$ (`L01-2-03`)**
- $O_0$ là thế cờ X thấy ($p$), $A_0$ là ô X chọn (4), $R_1$ là con số đánh giá (0). Luật "Thắng cho phần thưởng 1, còn lại 0" cho em đường tính của $R_1=0$ và $R_2=1$. $t$ đếm nước của X (dòng "Trực quan.").
- **Phải đoán:** "Thắng" là ai thắng? Ở `L01-2-04` O thắng, em phải tự hiểu phần thưởng là của X nên vẫn bằng 0.
- **Phải đoán:** vì sao dãy dừng ở $R_2$, không có $O_2$. `L01-2-03` không nói. Em chỉ suy ra nhờ dòng "Ván dừng sau nước của người chơi O" ở trang sau.

**$H_t=(O_0,A_0,R_1,\dots,R_t,O_t)$ (`L01-2-06`)**
- Mỗi thành phần lấy từ dãy. $H_1=(p,4,0,q)$ khớp với `L01-2-03`. Đủ.

**Trạng thái $S_t$, quan sát $O_t$, $O_t=S_t$ (`L01-2-05`)**
- "Trạng thái quyết định phản hồi kế tiếp": em đọc thành *chỉ cần trạng thái* là biết môi trường đáp gì. Vai trò của hành động bị mất, đây là một chỗ dễ hiểu sai.
- Nhãn "còn 3", "còn 2", "còn 1": em đoán là còn bấy nhiêu bước tới rác. Nhãn không ghi đơn vị.

---

## Đề xuất lần trước đã được thực hiện đến đâu

| Trang | Đề xuất trước | Trạng thái | Đánh giá |
|---|---|---|---|
| `L01-2-01` | dải bốn bàn cờ thay bảng, quân mới viền đậm, "X chọn" / "bàn cờ và O đáp" | Đã làm | Tốt, đây là thay đổi có ích nhất của bản sửa. Còn thiếu mô tả mũi tên thứ ba (bàn $q$ → bàn thắng) và đường 4–5–6 ở bàn cuối. |
| `L01-2-01` | dòng vấn đề "cây trò chơi cần biết O" | Đã làm | Câu "ván đã chơi thì không" tỉnh lược quá mức, sinh viên phải tự điền "không cần biết O". |
| `L01-2-02` | định nghĩa môi trường là "mọi thứ ngoài tác tử" | Đã làm | Tốt. Lời giải `L01-2-04` giờ có căn cứ. |
| `L01-2-02` | nhãn hình khớp $O_{t+1}$, bỏ $S_{t+1}$ | Làm theo cách khác | Mũi tên ghi bằng chữ, không ký hiệu (NT25). Tốt hơn đề xuất. |
| `L01-2-02` | ghi "sau $A_t$" để giải thích chỉ số $t+1$ | Chưa làm | Còn chỗ phải đoán. Sửa được bằng nhãn chữ, xem góp ý dưới. |
| `L01-2-03`/`L01-2-04` | đổi chỗ (vận dụng trước kiểm tra) | Đã làm | Tốt. |
| `L01-2-03` | luật phần thưởng trên mặt trang | Đã làm | Chưa nói "X thắng". |
| `L01-2-03` | dòng thay số căn cột | Đã làm | Gộp vào một `aligned`, gọn hơn đề xuất hai công thức. |
| `L01-2-03` | "Trực quan." nêu nghĩa của $t$; tách "O 1" khỏi $O_1$ | Đã làm | Tốt. |
| `L01-2-03` | mũi tên "O đánh ô 1" giữa $A_0$ và $O_1$ | Không làm | Chấp nhận được: dòng "Trực quan." đã gánh ý này. |
| `L01-2-04` | câu hỏi vận dụng trên ván thua | Đã làm | Câu hỏi bỏ mất vế "nước của O nằm ở đâu", lời giải cũng không nói thẳng. "người chơi O 9 thắng" đọc vụng. |
| `L01-2-05` | trình tự vấn đề → hình → định nghĩa; hình "sạch/bẩn, còn 3/2/1"; bỏ "cấu hình mà luật dùng" | Đã làm | Tốt. Còn ba chỗ: thiếu đối chiếu X–robot ở đầu trang, "còn 3" thiếu đơn vị, định nghĩa trạng thái thiếu hành động. |
| `L01-2-06` | dòng "Ý nghĩa:"; dòng robot kiểm được | Đã làm | "Ý nghĩa:" tốt. Dòng robot dùng hành động "phải" chưa xuất hiện ở trang nào. |
| `L01-2-06` | đưa $H_1$ thành công thức hiển thị | Không làm (có lý do) | Chấp nhận được. |
| `L01-2-07` | hình mang "nhãn: ô 9" và "X 1: 0, thua" / "X 4: 0, rồi 1" | Đã làm | Tốt. Hình giờ mang ý chính. |
| `L01-2-08` | sửa bốn ô, bỏ "chuyển", tiêu đề cột "Ván từ $p$" | Đã làm đủ | Tốt. |
| `L01-2-08` | câu kiểm tra cho cụm tín hiệu học | Không làm (lý do: trần 72 trang, trần 60) | Lý do đúng với phương án thêm trang. Phương án fragment trên `L01-2-08` vẫn còn thử được, xem dưới. |
| Câu hỏi cho tác giả 1, 2 lần trước | robot và TB25; $O_t$ trùng tên người chơi O | Đã quyết (quyết định 4, 5) | Theo quyết định 5, viết "người chơi O" cạnh $O_1$. `L01-2-04` vẫn còn "người chơi O 9". |

Tóm lại, bản sửa xử lý gần hết các điểm "không rút ra được" của lần trước: luật phần thưởng, nghĩa của $t$, môi trường là "mọi thứ ngoài tác tử", vì sao $H_t$ dừng ở $O_t$, nghĩa của $R_1=0$ ở `L01-2-07`, các ô bảng. Chỗ còn hở dồn vào cụm robot (`L01-2-05`, `L01-2-06`) và vào các câu kết luận chưa viết ra.

---

## Kiểm trình tự (NT-RL-14)

Mạch 2 là mạch khái niệm. Các mục của mạch thuật toán (listing, chạy tay, trang "Bài tập: …") không áp dụng. Theo trình tự vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra:

- **Cụm vòng tương tác (`L01-2-01` … `L01-2-04`): đúng trình tự.** Vấn đề và trực giác ở `L01-2-01`, phát biểu ở `L01-2-02`, vận dụng ở `L01-2-03`, kiểm tra ở `L01-2-04`. Lỗi lệch của lần trước đã được sửa.
- **Cụm trạng thái, quan sát, lịch sử (`L01-2-05`, `L01-2-06`): thiếu kiểm tra.** Chỗ chuyển `L01-2-04` → `L01-2-05` còn thiếu lý do, vì robot xuất hiện trước khi trang nói X thấy cả bàn. *(Điểm trừ Mạch dẫn dắt.)*
- **Cụm tín hiệu học (`L01-2-07`, `L01-2-08`): mạch kết bằng bảng so sánh, không có kiểm tra.** Chỗ chuyển `L01-2-06` → `L01-2-07` cũng thiếu lý do: từ "lịch sử là mọi dữ liệu" sang "ba dạng tín hiệu học" không có câu nối. *(Điểm trừ Mạch dẫn dắt.)*

---

## Góp ý theo trang (các chỗ còn cần sửa)

### `L01-2-01`
- **Viết đủ câu vấn đề:** "Cây trò chơi cần biết O; ghi một ván đã chơi thì không cần." Khoảng 26/30.
- **Ghi rõ hình:** mũi tên thứ ba (bàn $q$ → bàn cuối) cũng ghi "X chọn". Bàn cuối kẻ đường 4–5–6, nhãn "X 6: thắng" (4 âm tiết, không tính). Quân O vẽ bằng ○.

### `L01-2-02`
- **Sửa nhãn mũi tên dưới (nhãn ≤ 5 âm tiết, không tính):**
  - "phần thưởng" → "phần thưởng, sau nước đi". Nhãn giải thích chỉ số $t+1$ mà không cần ký hiệu trong hình (NT25).
  - "quan sát" → "quan sát: thế cờ". Nhãn nối với "thế cờ mới" ở `L01-2-01` và với $O_1=q$ ở `L01-2-03`.
- **Văn phong (nit):** "hành động" chưa có "(action)" ở lần đầu. Trang đang 30/30, nên muốn thêm thì rút "trả về" thành "trả".

### `L01-2-03`
- **Luật phần thưởng:** "**X** thắng cho phần thưởng 1, còn lại 0." Thêm 1 âm tiết, và đường tính $R_1=0$ ở `L01-2-04` không còn mơ hồ.
- **Thêm dòng kết thúc dãy:** "X 6 thắng, ván dừng: không có $O_2$." (8). Dòng này chuẩn bị $T$ cho mạch 3.
- **Tùy chọn:** chú giải "(1) X thấy · (2) X chọn · (3) đánh giá", nhấn ý chỉ X chọn. Tổng khoảng 40/40, tối đa 3 ký hiệu nội dòng. Nếu đo vượt trần, bỏ chữ "X" ở chú giải.

### `L01-2-04`
- **Câu hỏi:** "**Câu hỏi:** từ $p$, X đánh ô 1, rồi người chơi O đánh ô 9 và thắng. Viết dãy tương tác." Câu này không còn chuỗi "O 9" dễ đọc thành một ký hiệu.
- **Lời giải (fragment):** thay "Ván dừng sau nước của người chơi O." bằng "O đánh ô 9 nằm trong phản hồi, không là $A_1$; ván dừng." Lời giải giờ nói thẳng hiểu nhầm mà câu hỏi nhắm tới. Khoảng 36/40, 2 ký hiệu nội dòng.

### `L01-2-05`
- **Đối chiếu bằng hình, không tốn chữ (nhãn ≤ 5 âm tiết):** đặt cạnh dãy bốn ô một bàn cờ nhỏ ghi "X thấy cả bàn", dưới dãy ô ghi "robot thấy một ô". Sinh viên thấy ngay vì sao chuyển sang robot.
- **Nhãn dưới ô 1–3:** "còn 3 bước", "còn 2 bước", "còn 1 bước".
- **Mũi tên giữa các ô:** ghi "phải" (từ ô 1 tới ô 4). Hành động "phải" của robot cần xuất hiện ở đây để `L01-2-06` có chỗ dựa.
- **Định nghĩa trạng thái:** "Trạng thái (state) $S_t$: cùng $A_t$ quyết định phản hồi." Bản hiện tại bỏ mất vai trò của hành động. Bản sửa khoảng 28/30, 4 ký hiệu nội dòng, đúng trần.

### `L01-2-06`
- **Thay dòng robot (15 âm tiết) bằng hình nhỏ** dùng lại dãy bốn ô:
  - robot ở ô 1 và ô 3 (bản mờ), cả hai có bong bóng "sạch";
  - ngoặc trên hai ô ghi "cùng quan sát";
  - dưới ô 1 ghi "chưa có phải", dưới ô 3 ghi "phải, phải";
  - ngoặc dưới ghi "khác lịch sử".
- **Mật độ:** trang thành trang có hình, chữ còn khoảng 24/30. Kết luận "lịch sử phân biệt điều quan sát không phân biệt" nằm ngay trong hình. Trang cũng không còn dồn sát hai trần cùng lúc như bản hiện tại (39/40, 4/4 ký hiệu nội dòng).

### `L01-2-07`
- **Nối với trang trước bằng tiêu đề** (không tính âm tiết, vẫn là cụm danh từ): "Phần thưởng trong lịch sử và ba dạng tín hiệu học".
- **Viết kết luận vào hình:** dưới ô "tăng cường" thêm nhãn "không chỉ ô 9" (4 âm tiết), đặt đối xứng với "nhãn: ô 9" của ô "có giám sát". Câu "phần thưởng không chỉ ra nước đúng" khi đó có trên mặt trang.

### `L01-2-08`
- **Kiểm tra cuối mạch không thêm trang:** thêm fragment cuối trang:
  - "**Câu hỏi:** điểm tổng kết chỉ có cuối kỳ: dạng tín hiệu nào?"
  - "**Lời giải:** tăng cường."

  Đây là Bài tập 01.2 (d), một câu vận dụng sang tình huống mới.
- **Rút ô để bù chữ:** "Thứ tự dữ liệu" → "Thứ tự"; "số 0 hoặc 1" → "số 0, 1"; "ngay với mỗi mẫu" → "ngay từng mẫu". Ước lượng khoảng 59/60, cần đo bằng `deck_lint.py`. Nếu không vừa, xem câu hỏi 1 dưới.

---

## Câu hỏi cho tác giả

1. **Kiểm tra cuối mạch.** Nếu đo xong mà fragment ở `L01-2-08` vẫn vượt trần 60, hoặc `deck_lint.py` coi trang có "Lời giải:" thì không còn hưởng trần 60, thì cách còn lại là thêm trang thứ 73, tức là trái trần 72. Tác giả chấp nhận mạch kết không có kiểm tra (`L01-2-04` đứng làm kiểm tra duy nhất), hay gộp một trang ở mạch khác? Điểm trừ tương ứng ở Mạch dẫn dắt chỉ tính phần sửa được trong luật.
2. **Một phần tử mới ở `L01-2-02`.** Trang đưa ra cùng lúc tác tử, môi trường, hành động, phần thưởng, quan sát; storyboard gọi chung là "vòng tương tác". Nếu đếm chặt thì phải tách trang, tức là thêm trang khi deck đã ở trần. Tác giả xác nhận cách đếm "một khái niệm gộp" chứ? Báo cáo này không trừ điểm cho chỗ này.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 8,5 | Giữa mốc 8 và 9: mục đích và lý do của cụm vòng tương tác, lịch sử, tín hiệu học kể lại được từ `L01-2-00`, `L01-2-01`, `L01-2-06`, nhưng vì sao cần robot và tách trạng thái với quan sát (`L01-2-05`) vẫn phải đoán. |
| Hiểu trực quan thuật toán | 8,5 | Giữa mốc 8 và 9 (áp cho cơ chế): vòng tương tác kể được ý tưởng, các bước và lý do, nhưng dòng robot ở `L01-2-06` dùng hành động "phải" không có trên trang nào, và chỉ số $t+1$ chỉ suy ra từ thứ tự trong công thức. |
| Mạch dẫn dắt | 8 | Mốc 8: cụm đầu đã đúng trình tự, nhưng hai cụm sau không có kiểm tra, và hai chỗ chuyển `L01-2-04`→`L01-2-05`, `L01-2-06`→`L01-2-07` thiếu lý do. |
| Trực quan hóa | 8,5 | Giữa mốc 8 và 9: dải bàn cờ, vòng tương tác, robot, ba ô tín hiệu đều mang ý chính, nhưng phép so sánh lịch sử ở `L01-2-06` vẫn viết bằng chữ và hình `L01-2-05` chưa vẽ đối chiếu X–robot. |
| Liên kết ví dụ–toán | 8,5 | Giữa mốc 8 và 9: dãy có nhãn, luật phần thưởng và dòng thay số căn cột, $H_1$ thay số đúng, nhưng "thắng" chưa rõ của ai và chỗ dãy dừng (không có $O_2$) chưa có trên `L01-2-03`. |
| Cân bằng trực giác–chứng minh | 8,5 | Giữa mốc 8 và 9: mỗi kết quả khái niệm đều có trực giác trên ví dụ, nhưng hai kết luận ("phần thưởng không chỉ ra nước đúng", "lịch sử phân biệt điều quan sát không phân biệt") chưa được viết thành dòng trên trang. |
| Từ lý thuyết đến thuật toán | 8,5 | Giữa mốc 8 và 9: "$H_t$ là mọi dữ liệu tác tử có khi chọn $A_t$" và "trễ, đến sau X 6" nối thẳng sang chính sách và lợi tức, nhưng vai trò của $O_t=S_t$ với các mạch sau không thấy trên mặt trang. |
