# SCUBACAT

Dự án **ScubaCat** sử dụng thị giác máy tính để nhận diện cử chỉ tay và điều khiển phát video mèo theo thời gian thực.

## Yêu Cầu Hệ Thống

- **Python:** 3.10.x (bắt buộc, do giới hạn tương thích của MediaPipe)
- **Thư viện:** OpenCV, MediaPipe, NumPy
- **Phần cứng:** Webcam và file video `gato.mp4` đặt trong thư mục gốc dự án

## Cài Đặt

### 1. Clone repository

```bash
cd Scubacat
```

### 2. Tạo và kích hoạt môi trường ảo

```bash
python -m venv .venv

# Windows:
.venv\Scripts\activate

# macOS/Linux:
source .venv/bin/activate
```

### 3. Cài đặt thư viện

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Chạy Chương Trình

Đảm bảo webcam đã kết nối và file `gato.mp4` nằm cùng thư mục với `scubacat.py`, sau đó chạy:

```bash
python scubacat.py
```

## Điều Khiển Bằng Cử Chỉ

Hệ thống theo dõi 21 điểm mốc trên bàn tay để thực hiện các thao tác sau:

| Cử chỉ | Hành động |
|---------|-----------|
| ✊ **Nắm tay** | Bật video mèo |
| 🖐️ **Mở bàn tay** | Tắt video mèo |
| **Phím Esc** | Thoát chương trình |

## Xử Lý Sự Cố

### Video không phát được
- Kiểm tra file `gato.mp4` có nằm đúng thư mục không
- Đảm bảo định dạng video tương thích với OpenCV

### Webcam không bật
- Kiểm tra không có ứng dụng nào khác (Teams, Zoom, Discord...) đang chiếm webcam

### Lỗi `AttributeError: module 'mediapipe' has no attribute 'solutions'`
- Phiên bản MediaPipe quá mới. Cài lại bản tương thích:
```bash
pip install mediapipe==0.10.14
```

### Nhận diện cử chỉ không chính xác
- Đảm bảo ánh sáng tốt
- Đưa tay vào giữa khung hình webcam
- Nắm tay thật chặt khi muốn bật video
