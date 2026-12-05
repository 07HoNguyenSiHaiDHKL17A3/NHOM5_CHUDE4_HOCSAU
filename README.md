# Dịch máy Đức–Anh với Seq2Seq, Attention và Transformer

Bài tập lớn Học sâu · Chủ đề 4 · Nhóm 5 · Trường Đại học Kinh tế – Kỹ thuật Công nghiệp (UNETI)

Nhóm huấn luyện ba mô hình từ đầu trên IWSLT 2017 để trả lời hai câu hỏi. LSTM giữ được nội dung câu dài tốt hơn bao nhiêu khi bổ sung Luong Attention? Khi giảm lượng dữ liệu huấn luyện, Transformer còn đạt điểm dịch cao hơn LSTM có Attention hay không?

## Thiết kế thực nghiệm

Sau khi làm sạch, bộ dữ liệu còn **204.187 cặp huấn luyện, 879 cặp xác thực và 8.079 cặp kiểm thử**. Nhóm dùng chung bộ tách SentencePiece BPE 8.000 đơn vị, học từ tập con 25%. Ba tập huấn luyện lồng nhau có lần lượt 51.046, 102.093 và 204.187 cặp câu. [Phiên bản dữ liệu Parquet đã dùng](https://huggingface.co/datasets/IWSLT/iwslt2017/tree/3eb0e19d5a784d65463db627682886bf66dd4d51/iwslt2017-en-de)

- **Q1 – Ảnh hưởng của Attention.** So sánh hai LSTM ở mức 100% dữ liệu. Hai mô hình đều có 8.388.672 tham số. Mô hình thứ nhất dùng ngữ cảnh cố định, mô hình thứ hai dùng Luong Attention để chọn thông tin nguồn ở từng bước dịch.
- **Q2 – Ảnh hưởng của quy mô dữ liệu.** So sánh LSTM có Attention với Transformer ở cả ba mức 25%, 50% và 100%. Transformer có hai tầng ở mỗi phía, bốn đầu Attention và 9.839.424 tham số.
- **Huấn luyện và chấm điểm.** Mỗi cấu hình chạy 15 epoch với ba seed 42, 123 và 2026. Nhóm chọn checkpoint theo BLEU xác thực, dịch bằng giải mã tham lam và chấm trên cùng tập kiểm thử bằng SacreBLEU. Khoảng tin cậy 95% cho chênh lệch BLEU được tính bằng 1.000 lần bootstrap ghép cặp.

## Kết quả trên tập kiểm thử

Các điểm dưới đây là trung bình của ba seed. BLEU được tính trên toàn bộ tập kiểm thử của từng lượt chạy.

| Dữ liệu huấn luyện | Mô hình | BLEU | chrF++ |
|---:|---|---:|---:|
| 25% | LSTM có Attention | 12,071 | 33,821 |
| 25% | Transformer | 19,635 | 42,336 |
| 50% | LSTM có Attention | 16,348 | 39,027 |
| 50% | Transformer | 24,508 | 47,080 |
| 100% | LSTM không Attention | 5,887 | 25,681 |
| 100% | LSTM có Attention | 19,147 | 41,959 |
| 100% | Transformer | **27,736** | **50,211** |

**Q1.** Attention giúp LSTM tăng **13,26 BLEU** trên toàn tập kiểm thử. Mức tăng là 12,32 BLEU ở nhóm câu có tối đa 10 từ và 13,47 BLEU ở nhóm trên 30 từ. Chênh lệch giữa hai mức tăng là 1,15 BLEU (khoảng tin cậy 95% từ 0,08 đến 2,15). Ở hai nhóm giữa, mức tăng lần lượt là 13,54 và 13,33 BLEU, cho thấy lợi ích không tăng đều theo độ dài.

**Q2.** Transformer cao hơn LSTM có Attention **7,56, 8,16 và 8,59 BLEU** ở các mức 25%, 50% và 100%. Kết luận áp dụng cho ngân sách 15 epoch và ba mức dữ liệu đã thử. Mức nhỏ nhất vẫn có 51.046 cặp câu.

## Phân tích lỗi

Kết luận kiểm duyệt **120 bản dịch** ở seed 42, mức 100% dữ liệu. Mẫu điểm thấp gồm 20 bản có chrF++ thấp của mỗi mô hình. Mẫu đối chiếu gồm 20 câu nguồn (5 câu mỗi nhóm độ dài), mỗi câu có bản dịch từ cả ba mô hình.

| Kết luận | Mẫu điểm thấp | Mẫu đối chiếu | Tổng |
|---|---:|---:|---:|
| Có lỗi | 52 | 59 | **111** |
| Chấp nhận được | 7 | 1 | **8** |
| Cần ngữ cảnh | 1 | 0 | **1** |

Các số đếm trên chỉ mô tả 120 bản dịch được lấy mẫu. Trong mục 12, ô **“Kết quả kiểm duyệt 120 bản dịch”** trình bày kết luận và ví dụ. Ô **“Đối chiếu đúng cùng một câu giữa các mô hình”** cho phép so sánh cách ba mô hình dịch cùng một đầu vào.

## Nhóm thực hiện

**Giảng viên hướng dẫn** Trần Quốc Hưng · **Lớp** DHKL17A3HN

| Thành viên | Mã sinh viên |
|---|---|
| Hồ Nguyễn Sĩ Hải | 23174600134 |
| Lê Tuấn Anh | 23174600059 |
| Bùi Đức Hiệp | 23174600109 |
| Hoàng Quốc Việt | 23174600126 |

## Tài liệu phương pháp

- Luong, Pham và Manning (2015). [Effective Approaches to Attention-based Neural Machine Translation](https://aclanthology.org/D15-1166/).
- Vaswani và cộng sự (2017). [Attention Is All You Need](https://arxiv.org/abs/1706.03762).
- Post (2018). [A Call for Clarity in Reporting BLEU Scores](https://aclanthology.org/W18-6319/).
