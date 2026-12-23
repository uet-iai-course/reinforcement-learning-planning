# Nhận xét của Claude CLI (thay Codex): storyboard mạch 2 "Tác tử, môi trường và tín hiệu học", Bài 01 (2026-12-23)

- Nguồn: phiên Claude CLI độc lập (`claude -p`, model claude-opus-5-5, effort high, chỉ đọc, không chung ngữ cảnh với phiên điều phối), thay Codex vì Codex hết hạn mức; chạy bằng `tools/deck/codex_review.py`.
- Bản được nhận xét: `2627-1/planning/lec-01/storyboard.md` tại `a4ee3a0` cộng thay đổi chưa commit; 13 trang (L01-2-01, L01-2-02, L01-2-03, L01-2-04, L01-2-05, L01-2-06, L01-2-07, L01-2-08, L01-2-00, L01-1-10, L01-4-02, L01-4-03, L01-3-00).
- Điểm: Ý đồ của mạch 7,5; Hiểu trực quan thuật toán 7,5; Mạch dẫn dắt 7,0; Trực quan hóa 7,5; Liên kết ví dụ–toán 7,5; Cân bằng trực giác–chứng minh 8,0; Từ lý thuyết đến thuật toán 7,5. Chưa đạt điều kiện dừng (mọi tiêu chí ≥ 9).
- Đề bài có thêm: luật cố định `luat-co-dinh.md`; thang có mốc `thang-diem.md`.
- Prompt:

```text
Xem storyboard của mạch 2 "Tác tử, môi trường và tín hiệu học", Bài 01: tệp `storyboard-mach.md`. Đây là kịch bản lập trước khi dựng trang chiếu.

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
- Mỗi trang: ≤ 2 công thức hiển thị, ≤ 4 ký hiệu nội dòng, ≤ 4 mục danh sách, ≤ 1 phần tử mới (ký hiệu, khái niệm hoặc phép biến đổi). Không thu nhỏ chữ, không thay chữ bằng ký hiệu để vừa trần.
- Ghi chú bài giảng: phần chính ≤ 16 000 từ; mục "Đọc thêm" thu gọn ≤ khoảng 4 000; khối mã không tính.

Trình tự và bố cục (NT-RL-14)
- Mỗi bài toán theo thứ tự: bài toán → ví dụ → ứng dụng thực tế có nguồn → tính chất của bài toán → ý tưởng thuật toán (kèm một cập nhật tính tay) → trang "Thuật toán." với listing đủ bước, chia hàm con có tên → ngay sau là chạy tay hiện dần (fragment) → điểm cần lưu ý khi cài đặt (không đoạn mã trên trang) → đánh giá (điểm bất động và điều kiện hội tụ, độ chệch–phương sai, chi phí) → cải tiến (vòng mới từ ý tưởng) → bài tập.
- Mạch 1 giới thiệu các bài toán trong khung mở đầu (bìa một dòng ≤ 22 âm tiết, tiên quyết và quy ước, mục tiêu, nội dung, vấn đề trung tâm). Mỗi bài toán một mạch "tính chất + thuật toán chính", tiếp theo một mạch "cải tiến"; rồi "Tổng kết"; "Phụ lục" nếu có. Thuật toán chính đi vòng đầy đủ; cải tiến và thuật toán phụ đi vòng rút gọn (ý tưởng, listing hoặc dòng đổi được tô, một bước chạy tay, đánh giá một dòng). Không đòi vòng đầy đủ cho cải tiến.
- Mỗi mạch thuật toán có một "Câu hỏi:" nhanh và, cuối mạch, một trang "Bài tập: …" nêu đề một bài của tệp bài tập (lời giải không trên mặt trang). Bài tập tổng hợp có lời giải ở cuối mạch nội dung cuối.
- Một ví dụ chung cho cả bài, một cách tham số hóa (TB25). Không đề xuất thêm ví dụ thứ hai có tính tay đầy đủ; ví dụ khác chỉ còn một dòng kết quả.
- Tổng kết định tính (TB32): không dùng số của ví dụ; sơ đồ neo là chuỗi bài toán → thuật toán chính → cải tiến; bảng phương pháp (quy tắc cập nhật, dữ liệu dùng, bảo đảm, giới hạn); câu hỏi tự kiểm tra khái niệm và vận dụng.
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
# Nhận xét storyboard Bài 01, mạch 2 "Tác tử, môi trường và tín hiệu học" (`L01-2-00` … `L01-2-08`)

## Kể lại như sinh viên

*Phần này chỉ dựa vào mục "Mặt trang" và hình dự kiến.*

### 1. Ý đồ của mạch

Ở mạch 1, muốn tính cây trò chơi thì phải biết O chơi thế nào. Mạch 2 cho thấy dù không biết O, một ván vẫn viết được thành dãy: X chọn, phần còn lại phản hồi. Ý này em lấy từ dòng dẫn ở `L01-2-00`. Mạch đi từ ván X 4, O 1, X 6 (`L01-2-01`), qua vòng tương tác, dãy tương tác, trạng thái, quan sát, lịch sử, rồi kết bằng bảng so sánh phần thưởng với nhãn (`L01-2-08`).

Có bốn chỗ em không kể được:
- Vì sao viết ván thành dãy lại giúp X học: không rút ra được từ trang chiếu (`L01-2-00`, `L01-2-01`). Dòng dẫn chỉ nói "viết được", không nói dãy đó là dữ liệu X có trong tay. Cũng không trang nào nhắc rằng cây trò chơi cần biết O.
- Vì sao phải tách trạng thái với quan sát: không rút ra được từ trang chiếu (`L01-2-05`). Trang chỉ ghi robot "ở ô 1, 2, 3 đều thấy sạch". Trang không nói hệ quả: robot không biết còn mấy bước tới rác.
- Vì sao cần lịch sử: không rút ra được từ trang chiếu (`L01-2-06`). Trang không nói lịch sử là toàn bộ dữ liệu tác tử có khi chọn hành động.
- Câu "X 1 và X 4 cùng nhận $R_1=0$" (`L01-2-07`) có ý đồ "phần thưởng không phân biệt nước dẫn tới thua với nước dẫn tới thắng". Em không rút ra được từ trang chiếu: mạch 2 chưa trang nào nói X 1 dẫn tới ván thua, cũng không nói nhãn sẽ ghi "ô 9".

### 2. Phương pháp hoặc cơ chế xuất hiện

Mạch này không có thuật toán. Có ba cơ chế khái niệm.

**Vòng tương tác** (`L01-2-02`, `L01-2-04`)
- Ý tưởng: tách người ra quyết định (X) khỏi mọi thứ phản hồi lại (bàn cờ và O).
- Từng bước: tác tử nhận quan sát rồi chọn hành động. Môi trường trả về phần thưởng và quan sát mới. Lặp lại cho tới hết ván.
- Vì sao giải được vấn đề: nước của O nằm gọn trong phản hồi, nên X không cần mô hình O. Ý này em chỉ đoán được từ nhãn hình "bàn cờ và O" và lời giải ở `L01-2-03` ("vì chỉ X chọn hành động"). Lời giải đó vòng vo: trang không định nghĩa môi trường là "mọi thứ ngoài tác tử". Lý do "X không điều khiển được O" không rút ra được từ trang chiếu (`L01-2-02`).
- Khác cây trò chơi ở mạch 1: cây cần xác suất các nước của O ở mỗi nhánh, còn dãy chỉ ghi lại điều đã xảy ra. Không rút ra được từ trang chiếu (`L01-2-01`, `L01-2-02`).

**Lịch sử** (`L01-2-06`)
- Ý tưởng: ghép mọi thứ đã thấy, đã chọn, đã nhận cho tới bước $t$.
- Vì sao giải được chuyện quan sát thiếu: hai ô cho cùng quan sát vẫn có lịch sử khác nhau. Câu "khác lịch sử" có trên trang, nhưng em không kiểm được: trang không có lịch sử nào của robot. Không rút ra được từ trang chiếu (`L01-2-06`).

**Học tăng cường so với học có giám sát** (`L01-2-07`, `L01-2-08`)
- Ý tưởng: học từ con số đánh giá hành động mình tự chọn, không từ đáp án.
- Bốn khác biệt kể được từ bảng ở `L01-2-08`. Ô "$(q,6)$ không đứng trước $(p,4)$" thì không rút ra được từ trang chiếu: trang không nói hai cặp này là (quan sát, hành động), cũng không nói vì sao thứ tự này không thể xảy ra. Từ "chuyển" trong ô "số 1 ở chuyển thứ hai" chưa được định nghĩa ở đâu.

### 3. Công thức chính

**Dãy $O_0, A_0, R_1, O_1, A_1, R_2$ (`L01-2-04`)**
- $O_0$ là cái tác tử thấy, ở đây là $p$. $A_0$ là cái tác tử chọn, ở đây là ô 4. $R_1$ là môi trường đánh giá, ở đây là 0.
- Vì sao $R_1=0$ và $R_2=1$: không rút ra được từ trang chiếu (`L01-2-04`). Không trang nào của mạch nêu luật "thắng được 1, còn lại 0".
- Chỉ số $t$ đếm gì: không rút ra được (`L01-2-02` đã bỏ "Ở bước $t$"). Em chỉ đoán được từ $A_0=4$, $A_1=6$.
- Vì sao phần thưởng mang chỉ số $t+1$: không rút ra được (`L01-2-02`, `L01-2-04`).
- Vì sao dãy dừng ở $R_2$, không có $O_2$: không rút ra được (`L01-2-04`).
- Dòng "O 1 nằm trong quan sát $O_1$" đặt "O 1" (người chơi O đánh ô 1) sát cạnh "$O_1$" (quan sát ở bước 1). Em dễ đọc lẫn hai thứ này.

**$H_t=(O_0,A_0,R_1,\dots,R_t,O_t)$ (`L01-2-06`)**
- Thành phần nào cũng lấy từ dãy. Dòng thay số $H_1=(p,4,0,q)$ nối được với `L01-2-04`.
- Vì sao $H_t$ dừng ở $O_t$ mà không có $A_t$: không rút ra được (`L01-2-06`).

**$O_t=S_t$ (`L01-2-05`)**
- Cụm "cấu hình mà luật dùng" không cho em biết "luật" là luật chơi hay luật của môi trường. Trạng thái dùng để làm gì (quyết định phản hồi kế tiếp) cũng không rút ra được (`L01-2-05`).

---

## Kiểm trình tự (NT-RL-14) cho mạch khái niệm

Mạch 2 là mạch khái niệm, nên các mục dành cho mạch thuật toán (listing, chạy tay, "Câu hỏi:", trang "Bài tập: …") không áp dụng và không trừ điểm. Theo thứ tự vấn đề → trực giác → ví dụ → phát biểu → vận dụng → kiểm tra, có ba chỗ lệch, tính vào điểm trừ của **Mạch dẫn dắt**:

1. **Cụm vòng tương tác (`L01-2-01` … `L01-2-04`): kiểm tra đứng trước vận dụng.** `L01-2-03` hỏi "nước O 1 là gì trong dãy tương tác" khi dãy chưa xuất hiện (dãy là phần tử mới của `L01-2-04`). Câu hỏi giải được bằng cách đoán theo hình thức: chỉ phương án (B) không phải ký hiệu. Câu hỏi cũng không kiểm việc chuyển sang tình huống mới.
2. **Cụm trạng thái, quan sát, lịch sử (`L01-2-05`, `L01-2-06`): mở thẳng bằng "Định nghĩa."** Không có vấn đề, không có trực giác, cụm này cũng không có kiểm tra. Ví dụ robot đứng sau định nghĩa, chỉ một dòng, không hình. Chỗ chuyển từ Tic-tac-toe sang robot (`L01-2-04` → `L01-2-05`) không có lý do.
3. **Cụm tín hiệu học (`L01-2-07`, `L01-2-08`): thiếu vấn đề và thiếu kiểm tra.** Trang không nêu nhãn sẽ ghi gì ở $p$ (ô 9) trước khi đưa phần thưởng ra so. Sau bảng so sánh không có câu kiểm tra nào, dù ghi chú có sẵn Bài tập 01.2 (nhận dạng tín hiệu học).

---

## Góp ý theo trang

### `L01-2-01` Một ván từ thế cờ $p$
- **Vấn đề:** bảng ghi "X 4 | đến phiên O" trong cột "Thế cờ sau nước", nhưng ô đó không chứa thế cờ nào. Hình chỉ vẽ $q$, không cho thấy quân nào mới đặt. Trang cũng không nói vì sao cần nhìn ván theo kiểu này.
- **Đề xuất hình (thay bảng):** một dải bốn bàn cờ nhỏ:
  - "$p$": X ở ô 3, 5; O ở ô 2, 7, 8;
  - "X 4": quân X mới ở ô 4 tô đậm;
  - "$q$": quân O mới ở ô 1 tô đậm;
  - "X 6: thắng": kẻ hàng 4–5–6.

  Mũi tên giữa bàn 1 và 2 ghi "X chọn". Ngoặc trùm mũi tên từ bàn 2 sang bàn 3 ghi "bàn cờ và O đáp". Mọi nhãn ≤ 5 âm tiết. Vẽ quân O bằng hình tròn ○, không bằng chữ "O", để khỏi lẫn với $O_t$.
- **Chữ:** giữ "X chọn ô, bàn cờ và O trả lại thế cờ mới." (12). Thêm dòng vấn đề "Cây trò chơi cần biết O; ván đã chơi thì không cần." (khoảng 12). Tổng khoảng 24/30, vì đã bỏ 17 chữ của bảng.

### `L01-2-02` Vòng tương tác
- **Vấn đề:** trang không định nghĩa môi trường là "mọi thứ ngoài tác tử". Vì thế lời giải ở `L01-2-03` thiếu căn cứ. Hình trong ghi chú (`agent-environment.svg`) ghi $S_{t+1}$ ở mũi tên dưới, trong khi mặt trang viết $O_{t+1}$. Nếu giữ nguyên tệp hình, sinh viên gặp $S$ trước khi nó được định nghĩa ở `L01-2-05`.
- **Đề xuất chữ:** "Môi trường (environment): mọi thứ ngoài tác tử, trả về phần thưởng (reward) $R_{t+1}$ và $O_{t+1}$." Tổng khoảng 30/30, vẫn 4 ký hiệu nội dòng.
- **Đề xuất hình:**
  - mũi tên trên ghi $A_t$, mũi tên dưới ghi $R_{t+1}, O_{t+1}$, khớp đúng chữ trên trang;
  - trong hộp môi trường vẽ bàn cờ nhỏ và quân ○ kèm nhãn "O đi ở đây";
  - trên mũi tên dưới ghi nhỏ "sau $A_t$" để giải thích chỉ số $t+1$.

### `L01-2-03` và `L01-2-04`: đổi chỗ, đổi câu hỏi (giữ 9 trang)
- **Trang dãy lên trước (mã mới `L01-2-03`):**
  - mở bằng "Ván ở trang trước, viết theo vòng tương tác:";
  - thêm "Thắng cho phần thưởng 1, còn lại 0." (8);
  - sửa dòng Trực quan thành "**Trực quan.** $t$ đếm nước của X; O đánh ô 1 nằm trong phản hồi tạo ra $O_1$.";
  - viết công thức thay số thứ hai căn cột ngay dưới công thức có nhãn, mỗi giá trị nằm dưới ký hiệu của nó; giữa $A_0=4$ và $O_1=q$ đặt mũi tên nhỏ ghi "O đánh ô 1". Hai công thức hiển thị, tổng chữ khoảng 38/40.
- **Trang câu hỏi xuống sau (mã mới `L01-2-04`):**
  - "**Câu hỏi:** ván X 1, rồi O đánh ô 9 và thắng. Viết dãy tương tác; nước của O nằm ở đâu?"
  - "**Lời giải:** $O_0=p,\ A_0=1,\ R_1=0$; ván dừng ở $T=1$; nước O đánh ô 9 nằm trong phản hồi sau $A_0$." (fragment)
- **Lợi ích:** câu hỏi vẫn nhắm vào hiểu nhầm "nước của O là một hành động" nhưng đòi vận dụng. Nó cũng sinh luôn ván thua mà `L01-2-07` và mạch 3 cần dùng.
- **Lỗi đọc nhầm:** ở mọi trang có $O_t$, viết "O đánh ô 1" thay cho "O 1". Chuỗi "O 1 nằm trong quan sát $O_1$" là chỗ sinh viên dễ đọc nhầm nhất của mạch.

### `L01-2-05` Trạng thái và quan sát
- **Đề xuất trình tự trên trang:** vấn đề → hình → định nghĩa.
  - Dòng mở: "X thấy cả bàn: $O_t=S_t$. Robot dọn dãy bốn ô chỉ thấy ô đang đứng."
  - Hình `robot-four-cells.svg` (đã có trong ghi chú), sửa lại: dãy bốn ô; rác ở ô 4; robot mờ dần ở ô 1, 2, 3; trên ô 1–3 bong bóng "sạch", trên ô 4 "bẩn"; dưới ô 1–3 ghi "còn 3", "còn 2", "còn 1". Hình nói được ý chính mà không cần chữ: cùng quan sát, khác số bước tới rác.
  - Định nghĩa: "Trạng thái (state) $S_t$: cấu hình quyết định phản hồi kế tiếp." Cụm này thay cho "cấu hình mà luật dùng", vốn mơ hồ.
- **Mật độ:** bỏ dòng robot hiện có (12) vì hình đã thay nó. Tổng khoảng 29/30. Xem câu hỏi 1 cho tác giả.

### `L01-2-06` Lịch sử
- **Đề xuất:**
  - thêm "**Ý nghĩa:** $H_t$ là mọi dữ liệu tác tử có khi chọn $A_t$." Dòng này giải thích vì sao $H_t$ dừng ở $O_t$;
  - đưa $H_1=(p,4,0,q)$ thành công thức hiển thị thứ hai, căn từng thành phần dưới $H_t$;
  - thay dòng robot bằng một kết quả kiểm được: "Ở ô 3, lịch sử robot có hai lần “phải”; ở ô 1 thì chưa có." Câu này vẫn là một dòng kết quả.
- **Mật độ:** khoảng 33/40, 3 ký hiệu nội dòng.

### `L01-2-07` Ba dạng tín hiệu học
- **Vấn đề:** hình ba ô chỉ có chữ, nên chỉ minh họa. Câu "X 1 và X 4 cùng nhận $R_1=0$" mất ý chính vì trang không nói nước nào dẫn tới thua, nước nào dẫn tới thắng.
- **Đề xuất hình** (nhãn ngắn, không tính âm tiết):
  - ô "có giám sát" vẽ cặp $(p,\ \text{ô }9)$ kèm nhãn "đáp án";
  - ô "tăng cường" vẽ hai dãy ngắn từ $p$: "X 1 → 0, thua" và "X 4 → 0, thắng", số 0 tô cùng màu `term-a`; dãy thứ hai kéo tới "X 6 → 1";
  - ô "không giám sát" giữ cụm điểm không nhãn.
- **Chữ:** giữ nguyên, khoảng 28/30. Thông tin thắng/thua và "ô 9" nằm trong nhãn hình.

### `L01-2-08` So sánh: học có giám sát và Học tăng cường
- **Đề xuất sửa ô** (≤ 6 chữ mỗi ô):
  - "trễ, số 1 ở chuyển thứ hai" → "trễ, đến sau X 6", vì "chuyển" chưa được định nghĩa;
  - "$(q,6)$ không đứng trước $(p,4)$" → "có X 4 mới có $q$";
  - "cách chọn của X" → "X 1 thì không gặp $q$";
  - tiêu đề cột "Học tăng cường, ván từ $p$" → "Ván từ $p$".
- **Kiểm tra cho cụm tín hiệu học:** đề xuất thêm `L01-2-09` "Câu hỏi: nhận dạng tín hiệu học", đề lấy từ Bài tập 01.2 (c) và (d), lời giải ở fragment. Deck lên 72 trang, vẫn trong trần.
  - Nếu tác giả muốn giữ 71 trang: đặt câu (d) làm fragment cuối `L01-2-08` sau khi rút gọn ô như trên. Tổng cần đo lại, khoảng 58–60/60.

---

## Bố cục đề xuất (giữ 9 trang, tùy chọn 10)

| Mã | Vai trong trình tự | Thay đổi chính |
|---|---|---|
| `L01-2-00` | tiêu đề mạch | giữ |
| `L01-2-01` | vấn đề + ví dụ | dải bốn bàn cờ thay bảng; dòng "cây cần biết O" |
| `L01-2-02` | phát biểu | "mọi thứ ngoài tác tử"; nhãn hình khớp $O_{t+1}$ |
| `L01-2-03` | vận dụng | dãy căn cột, luật phần thưởng, nghĩa của $t$ |
| `L01-2-04` | kiểm tra | Câu hỏi: dãy của ván X 1, O đánh ô 9 |
| `L01-2-05` | vấn đề + trực giác + phát biểu | hình robot "sạch/bẩn, còn 3/2/1" |
| `L01-2-06` | phát biểu + vận dụng | Ý nghĩa của $H_t$; $H_1$ căn dưới $H_t$ |
| `L01-2-07` | vấn đề + phát biểu | hình tín hiệu mang "đáp án ô 9" và "0, thua / 0, thắng" |
| `L01-2-08` | tính chất (so sánh) | ô bảng rõ nghĩa |
| (`L01-2-09`) | kiểm tra | Câu hỏi nhận dạng tín hiệu học (tùy chọn, deck 72) |

---

## Câu hỏi cho tác giả

1. **Hình robot ở `L01-2-05` và TB25.** Luật cố định chỉ cho ví dụ phụ "một dòng kết quả". Hình dãy bốn ô có nhãn "sạch/bẩn, còn 3/2/1" có được tính là một dòng kết quả vẽ thành hình không? Nếu không, phần lý do "vì sao phải tách trạng thái với quan sát" chỉ còn một câu chữ, và điểm trừ ở `L01-2-05` (Trực quan hóa, Ý đồ) không sửa được trong luật. Khi đó cách duy nhất là dựng một tình huống quan sát thiếu ngay trên Tic-tac-toe, mà ghi chú hiện không có.
2. **Ký hiệu $O_t$ trùng chữ với người chơi O.** Ghi chú dùng $O_t$ cho quan sát. Nếu chỉ sửa lời ("O đánh ô 1", quân vẽ ○) mà vẫn còn nhầm, tác giả có cân nhắc đổi cách gọi người chơi trong ghi chú không, chẳng hạn "đối thủ"? Mặt trang không được lệch khỏi nguồn, nên việc này nằm ngoài storyboard.

---

## Bảng điểm

| Tiêu chí | Điểm | Mốc |
|---|---|---|
| Ý đồ của mạch | 7,5 | Giữa mốc 7 và 8: dòng dẫn `L01-2-00` cho thấy vì sao cần viết ván thành dãy, nhưng vì sao cần trạng thái/quan sát (`L01-2-05`) và lịch sử (`L01-2-06`) thì phải dựa vào kiến thức ngoài trang. |
| Hiểu trực quan thuật toán | 7,5 | Giữa mốc 7 và 8 (áp cho cơ chế vòng tương tác): kể được các bước, nhưng lý do "nước của O thuộc môi trường" chỉ có dạng vòng vo ở `L01-2-03`, còn nghĩa của $t$ và chỉ số $t+1$ không có trên trang. |
| Mạch dẫn dắt | 7 | Mốc 7: các trang đúng nhưng trình tự lệch ba chỗ (kiểm tra trước vận dụng ở `L01-2-03`; `L01-2-05`, `L01-2-06` mở bằng định nghĩa; cụm tín hiệu học không có kiểm tra), và chuyển sang robot đột ngột. |
| Trực quan hóa | 7,5 | Giữa mốc 7 và 8: hình vòng tương tác mang ý chính, nhưng `L01-2-07` chỉ là ô chữ, $q$ ở `L01-2-01` không cho thấy quân mới, còn robot và dãy chỉ viết bằng chữ. |
| Liên kết ví dụ–toán | 7,5 | Giữa mốc 7 và 8: dãy có nhãn và dòng thay số, nhưng $R_1=0$, $R_2=1$ không có đường tính (thiếu luật phần thưởng), còn $t$ và việc $H_t$ dừng ở $O_t$ chưa có nghĩa trên trang. |
| Cân bằng trực giác–chứng minh | 8 | Mốc 8: "phần thưởng không chỉ ra nước đúng" có ví dụ số, nhưng "quan sát ít hơn trạng thái" thiếu trực giác về hệ quả (`L01-2-05`); mạch không có kết quả cần chứng minh. |
| Từ lý thuyết đến thuật toán | 7,5 | Giữa mốc 7 và 8: thấy được "phản hồi trễ" ở `L01-2-08` mở sang lợi tức của mạch 3, nhưng vai trò của lịch sử với chính sách và giá trị chỉ nằm ở phần "Lý do", không có trên mặt trang. |
