### Kết quả thực nghiệm
Bốn thí nghiệm được thực hiện trên Fashion-MNIST với Adam và CrossEntropyLoss.

- **Learning rate (MLP):** E1 đạt 88.73%, E2 đạt 86.32%; validation accuracy giảm (-2.42 pp).
- **Kiến trúc MLP và CNN:** E1 đạt 88.73%, E3 đạt 91.68%; validation accuracy tăng (+2.95 pp).
- **Batch size (CNN):** E3 đạt 91.68%, E4 đạt 90.98%; validation accuracy giảm (-0.70 pp).

### Mô hình được chọn
**E3 – CNN** đạt validation accuracy **91.68%** tại epoch 10; validation loss 0.2357. Chênh lệch train–validation accuracy tại epoch này: +2.54 pp.
Trên tập test độc lập, mô hình đạt **91.15% accuracy**, test loss 0.2548.
Nhầm lẫn nhiều nhất: Shirt được dự đoán thành T-shirt/top (125 ảnh).

### Kết luận
Lab minh họa quy trình phân loại ảnh từ tiền xử lý, huấn luyện, validation, phân tích đồ thị, đánh giá test đến lưu và tải lại mô hình. Có thể mở rộng bằng cách lặp nhiều seed, thử regularization hoặc data augmentation và so sánh thời gian huấn luyện.