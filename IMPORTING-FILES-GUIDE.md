# How to Import Files from Your Laptop to GitHub
# Cách nhập file từ laptop lên GitHub

<img alt="Upload files to GitHub" src="https://octodex.github.com/images/supportcat.png" align="right" height="200px" />

👋 **Xin chào! / Hello!** This guide will help you learn how to upload files from your laptop to GitHub.

**Hướng dẫn này sẽ giúp bạn học cách tải file từ laptop lên GitHub.**

## 🚀 Quick Start - Web Interface Method
## Phương pháp giao diện web - Nhanh chóng

This is the **easiest method** for beginners! / **Đây là cách dễ nhất** cho người mới bắt đầu!

### Steps / Các bước:

1. **Go to your repository** / **Vào repository của bạn**
   - Navigate to https://github.com/your-username/your-repository
   - Điều hướng đến https://github.com/your-username/your-repository

2. **Upload files** / **Tải file lên**
   - Click **"Add file"** → **"Upload files"**
   - Nhấn **"Add file"** → **"Upload files"**
   
   ![Upload files button](https://docs.github.com/assets/images/help/repository/upload-files-button.png)

3. **Choose your files** / **Chọn file của bạn**
   - **Drag and drop** files from your laptop / **Kéo thả** file từ laptop
   - Or click **"choose your files"** to browse / Hoặc nhấn **"choose your files"** để chọn

4. **Add a commit message** / **Thêm commit message**
   - Describe what you're uploading / Mô tả những gì bạn đang tải lên
   - Example: "Add my project files" / Ví dụ: "Thêm các file dự án của tôi"

5. **Commit changes** / **Commit thay đổi**
   - Click **"Commit changes"** / Nhấn **"Commit changes"**

## 💻 Advanced Method - Git Command Line
## Phương pháp nâng cao - Git Command Line

For developers who want more control / Dành cho lập trình viên muốn kiểm soát nhiều hơn:

### Prerequisites / Yêu cầu trước:
- Install Git on your laptop / Cài đặt Git trên laptop
- Have a GitHub account / Có tài khoản GitHub

### Steps / Các bước:

1. **Clone the repository** / **Clone repository**
   ```bash
   git clone https://github.com/your-username/your-repository.git
   cd your-repository
   ```

2. **Copy your files** / **Sao chép file của bạn**
   - Copy files from your laptop to the repository folder
   - Sao chép file từ laptop vào thư mục repository

3. **Add files to Git** / **Thêm file vào Git**
   ```bash
   git add .
   # Or add specific files / Hoặc thêm file cụ thể:
   # git add filename.txt
   ```

4. **Commit your changes** / **Commit thay đổi**
   ```bash
   git commit -m "Add files from my laptop"
   ```

5. **Push to GitHub** / **Đẩy lên GitHub**
   ```bash
   git push origin main
   ```

## 🖥️ GitHub Desktop Method
## Phương pháp GitHub Desktop

A user-friendly GUI application / Ứng dụng giao diện thân thiện:

1. **Download GitHub Desktop** / **Tải GitHub Desktop**
   - Visit https://desktop.github.com/
   - Truy cập https://desktop.github.com/

2. **Clone your repository** / **Clone repository của bạn**
   - File → Clone Repository → From GitHub.com
   - File → Clone Repository → From GitHub.com

3. **Add your files** / **Thêm file của bạn**
   - Copy files to the repository folder on your laptop
   - Sao chép file vào thư mục repository trên laptop

4. **Commit and push** / **Commit và push**
   - GitHub Desktop will show your changes / GitHub Desktop sẽ hiện thay đổi
   - Add a commit message and click "Commit to main"
   - Thêm commit message và nhấn "Commit to main"
   - Click "Push origin" / Nhấn "Push origin"

## 📁 What Types of Files Can You Upload?
## Loại file nào có thể tải lên?

### ✅ Supported / Được hỗ trợ:
- **Code files**: `.js`, `.py`, `.html`, `.css`, `.java`, etc.
- **Text files**: `.txt`, `.md`, `.json`, `.xml`, etc.
- **Images**: `.png`, `.jpg`, `.gif`, `.svg` (up to 25MB)
- **Documents**: `.pdf`, `.docx` (up to 25MB)
- **Archives**: `.zip`, `.tar.gz` (up to 25MB)

### ❌ Limitations / Giới hạn:
- Maximum file size: **100MB** per file
- Kích thước file tối đa: **100MB** mỗi file
- Large files need Git LFS / File lớn cần Git LFS
- Some binary formats may not display properly
- Một số định dạng binary có thể không hiển thị đúng

## 🔧 Troubleshooting / Khắc phục sự cố

### Common Issues / Lỗi thường gặp:

**Problem**: File too large / **Lỗi**: File quá lớn
- **Solution**: Use Git LFS for files > 100MB
- **Giải pháp**: Dùng Git LFS cho file > 100MB

**Problem**: Permission denied / **Lỗi**: Không có quyền
- **Solution**: Check if you have write access to the repository
- **Giải pháp**: Kiểm tra quyền ghi vào repository

**Problem**: Files not showing up / **Lỗi**: File không hiển thị
- **Solution**: Make sure you committed and pushed your changes
- **Giải pháp**: Đảm bảo đã commit và push thay đổi

## 🎯 Best Practices / Thực hành tốt nhất

1. **Organize your files** / **Tổ chức file**
   - Create folders for different types of files
   - Tạo thư mục cho các loại file khác nhau

2. **Write clear commit messages** / **Viết commit message rõ ràng**
   - Describe what you're adding / Mô tả những gì bạn thêm
   - Use present tense: "Add", "Update", "Fix"
   - Dùng thì hiện tại: "Add", "Update", "Fix"

3. **Check your files before uploading** / **Kiểm tra file trước khi tải**
   - Remove sensitive information / Xóa thông tin nhạy cảm
   - Don't upload passwords or API keys / Không tải password hoặc API keys

4. **Use .gitignore** / **Sử dụng .gitignore**
   - Exclude files you don't want to upload / Loại trừ file không muốn tải
   - Common examples: `node_modules/`, `.DS_Store`, `*.log`

## 🎉 You're All Set! / Hoàn thành!

Now you know how to import files from your laptop to GitHub! Try the web interface method first if you're a beginner.

**Bây giờ bạn đã biết cách nhập file từ laptop lên GitHub! Hãy thử phương pháp web interface trước nếu bạn là người mới.**

---

### 📚 Next Steps / Bước tiếp theo:
- Learn about [Git branches](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches)
- Explore [GitHub Issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/about-issues)
- Try [Pull Requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)

### 🆘 Need Help? / Cần giúp đỡ?
- [GitHub Documentation](https://docs.github.com/)
- [GitHub Community](https://github.community/)
- [Contact GitHub Support](https://support.github.com/)