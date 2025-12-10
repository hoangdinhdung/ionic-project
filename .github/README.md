# GitHub Actions Workflows

Dự án này có 3 workflow GitHub Actions để build ứng dụng:

## 1. Build Android (`build-android.yml`)
- Build APK cho Android
- Chạy trên Ubuntu
- Tạo file APK debug

## 2. Build iOS (`build-ios.yml`)
- Build ứng dụng iOS
- Chạy trên macOS
- Cần Apple Developer account để build release

## 3. Build All (`build-all.yml`)
- Build cả Android và iOS cùng lúc
- Chạy song song trên Ubuntu và macOS

## Cách sử dụng

### Bước 1: Khởi tạo Git repository
```bash
git init
git add .
git commit -m "Initial commit"
```

### Bước 2: Tạo repository trên GitHub
1. Đăng nhập vào https://github.com
2. Tạo repository mới
3. Copy URL của repository

### Bước 3: Push code lên GitHub
```bash
git remote add origin <URL-của-repository>
git branch -M main
git push -u origin main
```

### Bước 4: Xem kết quả build
1. Vào tab **Actions** trên GitHub repository
2. Chọn workflow đã chạy
3. Tải APK từ **Artifacts**

## Kích hoạt workflow

Workflows sẽ tự động chạy khi:
- Push code lên branch `main`, `master`, hoặc `develop`
- Tạo Pull Request
- Chạy thủ công từ tab **Actions** > **Run workflow**

## Lưu ý

- **Android**: Build tự động, không cần cấu hình thêm
- **iOS**: Cần cấu hình signing nếu muốn build release
- **Artifacts**: Được lưu 30 ngày, sau đó tự động xóa

