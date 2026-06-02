# LAB2 CONTEXT — JSP/Servlet

## TECH STACK (BẮT BUỘC)
- Java 17
- Jakarta EE 10 (KHÔNG dùng javax.*, CHỈ dùng jakarta.*)
- Apache Tomcat 10.1+
- Maven (WAR packaging)
- IDE target: Apache NetBeans IDE 25
- JSP/Servlet (KHÔNG dùng Spring, KHÔNG dùng Spring Boot)
- Namespace import: `jakarta.servlet.*`, `jakarta.servlet.http.*`
- Annotation: `@WebServlet` (KHÔNG dùng web.xml mapping)
- JDBC kết nối SQL Server

## CẤU TRÚC PROJECT (Maven Standard)
L2/
├── pom.xml
├── CLAUDE.md
└── src/
    └── main/
        ├── java/
        │   └── com/javaweb/
        │       ├── model/       ← JavaBean (POJO)
        │       ├── repository/  ← Lớp Repository Pattern kết nối CSDL
        │       └── servlet/     ← HttpServlet classes
        └── webapp/
            ├── WEB-INF/
            │   └── web.xml
            └── views/
                └── thu_vien/
                    └── *.jsp

## pom.xml — DEPENDENCY BẮT BUỘC
```xml
<dependency>
  <groupId>jakarta.servlet</groupId>
  <artifactId>jakarta.servlet-api</artifactId>
  <version>6.0.0</version>
  <scope>provided</scope>
</dependency>
<dependency>
  <groupId>jakarta.servlet.jsp</groupId>
  <artifactId>jakarta.servlet.jsp-api</artifactId>
  <version>3.1.0</version>
  <scope>provided</scope>
</dependency>
<dependency>
  <groupId>jakarta.servlet.jsp.jstl</groupId>
  <artifactId>jakarta.servlet.jsp.jstl-api</artifactId>
  <version>3.0.0</version>
</dependency>
```

## BÀI TẬP

### Bài 1: Hệ thống quản lý sách thư viện (Library Book Management System)
- **Mô tả**: Xây dựng hệ thống web quản lý sách thư viện cho phép đăng nhập, quản lý sách, phân quyền (Admin/User), tìm kiếm lọc dữ liệu, và cập nhật trạng thái sách thông qua Ajax.
- **File cần tạo**:
  - Model: `Book.java`, `User.java` (trong `model`)
  - Repository: `BookRepository.java`, `UserRepository.java` (trong `repository`)
  - Servlet: `LoginServlet.java`, `BookServlet.java` (trong `servlet`)
  - Filter: `AuthFilter.java` (Kiểm soát quyền truy cập)
  - View (JSP): `login.jsp`, `book-list.jsp`, `book-form.jsp` (trong `views/thu_vien`)
- **Yêu cầu kỹ thuật**:
  - **Authentication & Authorization (20 điểm)**: Đăng nhập với username/password từ database. Lưu User vào Session. Dùng Filter chặn truy cập trái phép. Admin có toàn quyền (Thêm/Sửa/Xóa sách), User chỉ được xem danh sách sách.
  - **Quản lý sách CRUD (50 điểm)**: Sách gồm `id`, `book_code`, `title`, `author`, `publisher`, `publish_year`, `quantity`, `status` (AVAILABLE, BORROWED, LOST). Hiển thị dạn bảng. Khi Thêm/Sửa cần validate: title không rỗng, book_code không trùng, quantity >= 0. Cần có popup xác nhận trước khi xóa sách.
  - **JSP + EL + JSTL (10 điểm)**: Bắt buộc sử dụng EL `${}`, `c:forEach` để in danh sách và `c:if` cho các luồng rẽ nhánh điều kiện hiển thị.
  - **Tìm kiếm & Lọc dữ liệu (10 điểm)**: Chức năng tìm kiếm theo tên sách hoặc tên tác giả, hỗ trợ lọc danh sách sách theo trạng thái (status).
  - **Ajax (5 điểm)**: Sử dụng Ajax (có thể gọi Fetch/XHR) để cập nhật trạng thái của sách mà không reload lại toàn bộ trang web.
  - **Database & Repository Pattern (5 điểm)**: Sử dụng cấu trúc Repository riêng biệt với JDBC thao tác trên 2 bảng `Users` và `Books` (Tự thiết kế khóa chính và khóa ngoại phù hợp).
- **Hình minh họa**: *(Không có hình ảnh nào được tìm thấy đính kèm trong tài liệu docx)*

## LƯU Ý CHUNG
• TUYỆT ĐỐI không import `javax.servlet` — NetBeans 25 + Tomcat 10.1 chỉ nhận `jakarta.*`
• Mọi JSP phải có: `<%@ page contentType="text/html;charset=UTF-8" %>`
• EL expression dùng trực tiếp: `${user.username}`, không cần scriptlet
• JSTL: `<%@ taglib prefix="c" uri="jakarta.tags.core" %>`
