# Team Project & Task Management Web App (`IT104-Project`)

Ứng dụng web quản lý dự án, thành viên và tiến độ công việc, xây dựng bằng **React 19, TypeScript, Redux Toolkit, React Router v7 & Vite**, kết hợp **Cloudinary** (lưu trữ ảnh dự án) và **json-server** làm REST API giả lập.

---

## Công nghệ sử dụng

- **Frontend:** React 19, TypeScript, Vite, Redux Toolkit (`@reduxjs/toolkit`, `react-redux`, `redux-thunk`), React Router v7
- **Mock REST API:** `json-server` (`server/db.json`)
- **Media Storage:** Cloudinary Upload API (Unsigned Preset)

---

## Tính năng chính

- **Xác thực & Phân tuyến bảo vệ (`/login`, `/register`, `ProtectedRoute`):** Đăng ký, đăng nhập tài khoản qua `AuthContext` và bảo vệ các route nội bộ.
- **Quản lý dự án (`/project-management`):** Tạo mới, chỉnh sửa, xoá dự án (`AddEditProject`, `ConfirmDeleteProject`), upload ảnh bìa dự án lên Cloudinary và phân trang (`Pagination`).
- **Chi tiết dự án & Thành viên (`/project-detail`):** Quản lý danh sách thành viên (`AddMember`, `ListMember`), tạo/sửa/xoá công việc theo dự án (`AddEditTask`, `ConfirmDeleteTask`).
- **Quản lý nhiệm vụ cá nhân (`/task-management`):** Theo dõi danh sách công việc, mức độ ưu tiên, tiến độ và cập nhật trạng thái nhanh (`UpdateStatusTask`).

---

## Cấu trúc thư mục

```text
IT104-Project/
├── client/          # Ứng dụng React + TypeScript + Redux Toolkit (Vite)
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── layouts/
│   │   ├── pages/
│   │   ├── routes/
│   │   ├── slices/
│   │   └── store/
│   └── .env.example
└── server/          # Mock backend json-server (db.json)
```

---

## Hướng dẫn chạy dự án (Local)

Yêu cầu: **Node.js >= 18**.

### 1. Khởi chạy Mock API (`server/`)
```bash
cd server
npm install
npm run server
```
API chạy mặc định tại `http://localhost:3000`.

### 2. Khởi chạy Frontend (`client/`)
```bash
cd client
cp .env.example .env
npm install
npm run dev
```
Ứng dụng chạy tại `http://localhost:5173`.
