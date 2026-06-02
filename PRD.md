# Tài liệu yêu cầu sản phẩm (PRD)

## Project Camp Backend

### 1. Tổng quan sản phẩm

**Tên sản phẩm:** Project Camp Backend  
**Phiên bản:** 1.0.0  
**Loại sản phẩm:** Backend API cho hệ thống quản lý dự án

Project Camp Backend là dịch vụ API RESTful được thiết kế để hỗ trợ quản lý dự án cộng tác. Hệ thống cho phép đội nhóm tổ chức dự án, quản lý công việc với subtasks, ghi chú dự án, và xử lý xác thực người dùng với kiểm soát truy cập theo vai trò.

### 2. Đối tượng người dùng

- **Project Administrators:** Tạo và quản lý dự án, phân quyền, giám sát toàn bộ hoạt động dự án
- **Project Admins:** Quản lý công việc và nội dung dự án trong phạm vi được giao
- **Team Members:** Xem dự án, cập nhật trạng thái hoàn thành công việc, truy cập thông tin dự án

### 3. Tính năng cốt lõi

#### 3.1 Xác thực & phân quyền người dùng

- **Đăng ký người dùng:** Tạo tài khoản với xác minh email
- **Đăng nhập:** Xác thực an toàn bằng JWT
- **Quản lý mật khẩu:** Đổi mật khẩu, quên/đặt lại mật khẩu
- **Xác minh email:** Xác minh tài khoản bằng token email
- **Quản lý token:** Cơ chế làm mới access token
- **Kiểm soát truy cập theo vai trò:** Hệ thống 3 tầng quyền (Admin, Project Admin, Member)

#### 3.2 Quản lý dự án

- **Tạo dự án:** Tạo dự án mới với tên và mô tả
- **Danh sách dự án:** Xem tất cả dự án người dùng có quyền truy cập kèm số lượng thành viên
- **Chi tiết dự án:** Truy cập thông tin dự án cụ thể
- **Cập nhật dự án:** Chỉnh sửa thông tin dự án (chỉ Admin)
- **Xóa dự án:** Xóa dự án (chỉ Admin)

#### 3.3 Quản lý thành viên

- **Thêm thành viên:** Mời người dùng vào dự án qua email
- **Danh sách thành viên:** Xem tất cả thành viên dự án
- **Quản lý vai trò:** Cập nhật vai trò thành viên trong dự án (chỉ Admin)
- **Xóa thành viên:** Loại bỏ thành viên khỏi dự án (chỉ Admin)

#### 3.4 Quản lý công việc

- **Tạo công việc:** Tạo công việc với tiêu đề, mô tả, và người được giao
- **Danh sách công việc:** Xem tất cả công việc trong dự án
- **Chi tiết công việc:** Truy cập thông tin công việc cụ thể
- **Cập nhật công việc:** Chỉnh sửa thông tin và trạng thái công việc
- **Xóa công việc:** Xóa công việc khỏi dự án
- **Đính kèm tệp:** Hỗ trợ nhiều tệp đính kèm cho công việc
- **Giao việc:** Gán công việc cho thành viên cụ thể
- **Theo dõi trạng thái:** Hệ thống 3 trạng thái (Todo, In Progress, Done)

#### 3.5 Quản lý subtask

- **Tạo subtask:** Thêm subtask cho công việc hiện có
- **Cập nhật subtask:** Chỉnh sửa chi tiết và trạng thái hoàn thành subtask
- **Xóa subtask:** Xóa subtask (chỉ Admin/Project Admin)
- **Hoàn thành bởi thành viên:** Cho phép thành viên đánh dấu hoàn thành subtask

#### 3.6 Ghi chú dự án

- **Tạo ghi chú:** Thêm ghi chú vào dự án (chỉ Admin)
- **Danh sách ghi chú:** Xem tất cả ghi chú dự án
- **Chi tiết ghi chú:** Truy cập nội dung ghi chú cụ thể
- **Cập nhật ghi chú:** Chỉnh sửa ghi chú (chỉ Admin)
- **Xóa ghi chú:** Xóa ghi chú (chỉ Admin)

#### 3.7 Tình trạng hệ thống

- **Health Check:** Endpoint kiểm tra trạng thái hệ thống

### 4. Đặc tả kỹ thuật

#### 4.1 Cấu trúc API endpoints

**Authentication Routes** (`/api/v1/auth/`)

- `POST /register` - Đăng ký người dùng
- `POST /login` - Xác thực người dùng
- `POST /logout` - Đăng xuất (bảo vệ)
- `GET /current-user` - Lấy thông tin người dùng hiện tại (bảo vệ)
- `POST /change-password` - Đổi mật khẩu (bảo vệ)
- `POST /refresh-token` - Làm mới access token
- `GET /verify-email/:verificationToken` - Xác minh email
- `POST /forgot-password` - Yêu cầu đặt lại mật khẩu
- `POST /reset-password/:resetToken` - Đặt lại mật khẩu đã quên
- `POST /resend-email-verification` - Gửi lại email xác minh (bảo vệ)

**Project Routes** (`/api/v1/projects/`)

- `GET /` - Danh sách dự án của người dùng (bảo vệ)
- `POST /` - Tạo dự án (bảo vệ)
- `GET /:projectId` - Lấy chi tiết dự án (bảo vệ, theo vai trò)
- `PUT /:projectId` - Cập nhật dự án (bảo vệ, chỉ Admin)
- `DELETE /:projectId` - Xóa dự án (bảo vệ, chỉ Admin)
- `GET /:projectId/members` - Danh sách thành viên dự án (bảo vệ)
- `POST /:projectId/members` - Thêm thành viên dự án (bảo vệ, chỉ Admin)
- `PUT /:projectId/members/:userId` - Cập nhật vai trò thành viên (bảo vệ, chỉ Admin)
- `DELETE /:projectId/members/:userId` - Xóa thành viên (bảo vệ, chỉ Admin)

**Task Routes** (`/api/v1/tasks/`)

- `GET /:projectId` - Danh sách công việc dự án (bảo vệ, theo vai trò)
- `POST /:projectId` - Tạo công việc (bảo vệ, Admin/Project Admin)
- `GET /:projectId/t/:taskId` - Lấy chi tiết công việc (bảo vệ, theo vai trò)
- `PUT /:projectId/t/:taskId` - Cập nhật công việc (bảo vệ, Admin/Project Admin)
- `DELETE /:projectId/t/:taskId` - Xóa công việc (bảo vệ, Admin/Project Admin)
- `POST /:projectId/t/:taskId/subtasks` - Tạo subtask (bảo vệ, Admin/Project Admin)
- `PUT /:projectId/st/:subTaskId` - Cập nhật subtask (bảo vệ, theo vai trò)
- `DELETE /:projectId/st/:subTaskId` - Xóa subtask (bảo vệ, Admin/Project Admin)

**Note Routes** (`/api/v1/notes/`)

- `GET /:projectId` - Danh sách ghi chú dự án (bảo vệ, theo vai trò)
- `POST /:projectId` - Tạo ghi chú (bảo vệ, chỉ Admin)
- `GET /:projectId/n/:noteId` - Lấy chi tiết ghi chú (bảo vệ, theo vai trò)
- `PUT /:projectId/n/:noteId` - Cập nhật ghi chú (bảo vệ, chỉ Admin)
- `DELETE /:projectId/n/:noteId` - Xóa ghi chú (bảo vệ, chỉ Admin)

**Health Check** (`/api/v1/healthcheck/`)

- `GET /` - Trạng thái hệ thống

#### 4.2 Ma trận phân quyền

| Tính năng                   | Admin | Project Admin | Thành viên |
| --------------------------- | ----- | ------------- | ---------- |
| Tạo dự án                   | ✓     | ✗             | ✗          |
| Cập nhật/Xóa dự án          | ✓     | ✗             | ✗          |
| Quản lý thành viên dự án    | ✓     | ✗             | ✗          |
| Tạo/Cập nhật/Xóa công việc  | ✓     | ✓             | ✗          |
| Xem công việc               | ✓     | ✓             | ✓          |
| Cập nhật trạng thái subtask | ✓     | ✓             | ✓          |
| Tạo/Xóa subtask             | ✓     | ✓             | ✗          |
| Tạo/Cập nhật/Xóa ghi chú    | ✓     | ✗             | ✗          |
| Xem ghi chú                 | ✓     | ✓             | ✓          |

#### 4.3 Mô hình dữ liệu

**Vai trò người dùng:**

- `admin` - Quyền truy cập toàn hệ thống
- `project_admin` - Quyền quản trị cấp dự án
- `member` - Quyền thành viên cơ bản

**Trạng thái công việc:**

- `todo` - Công việc chưa bắt đầu
- `in_progress` - Công việc đang thực hiện
- `done` - Công việc đã hoàn thành

### 5. Tính năng bảo mật

- Xác thực JWT với refresh token
- Middleware phân quyền theo vai trò
- Xác thực đầu vào cho mọi endpoint
- Xác minh email để bảo vệ tài khoản
- Chức năng đặt lại mật khẩu an toàn
- Bảo mật upload tệp bằng Multer middleware
- Cấu hình CORS cho các request khác nguồn

### 6. Quản lý tệp

- Hỗ trợ nhiều tệp đính kèm cho công việc
- Tệp được lưu trong thư mục public/images
- Theo dõi metadata tệp (URL, MIME type, kích thước)
- Xử lý upload tệp an toàn

### 7. Tiêu chí thành công

- Hệ thống xác thực và phân quyền người dùng an toàn
- Quản lý vòng đời dự án đầy đủ
- Tổ chức công việc và subtask theo cấp bậc
- Triển khai kiểm soát truy cập theo vai trò
- Tính năng đính kèm tệp để tăng cường cộng tác
- Hệ thống thông báo email cho xác minh người dùng và đặt lại mật khẩu
- Tài liệu API đầy đủ thông qua cấu trúc endpoint
