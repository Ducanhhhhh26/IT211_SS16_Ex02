BÀI THỰC HÀNH: CẤU HÌNH PHÂN QUYỀN & AUDIT LOGGING VỚI AOP
1. Mục tiêu bài học
   Kiến thức: * Nắm vững cách cấu hình SecurityFilterChain để phân luồng các API công khai (Public) và API cần bảo mật (Private).
   Cấu hình danh sách người dùng tĩnh (In-Memory Authentication).
   Hiểu được cơ chế trích xuất thông tin người dùng từ SecurityContextHolder.
   Ứng dụng Advice @After trong AOP để giải quyết bài toán Audit Log (Lưu vết hệ thống).
   Kỹ năng: Viết Aspect để can thiệp vào sau quá trình thực thi API, trích xuất được định danh người dùng và tên phương thức hoàn toàn tự động.

2. Bối cảnh dự án
   Sử dụng tài nguyên source code của bài tập trước .Hệ thống HRM của chúng ta hiện đang chuyển sang kiến trúc REST API. Yêu cầu đặt ra là:

Cho phép tất cả mọi người truy cập tự do vào các API thuộc nhóm xác thực (/api/v1/auth/).
Khóa tất cả các API còn lại và yêu cầu phải đăng nhập. Ban Giám đốc cấp 2 tài khoản nội bộ (Alice, Bob) để sử dụng.
Để đảm bảo minh bạch, hệ thống cần tính năng Audit Log: Bất cứ khi nào có người gọi API lấy danh sách nhân viên thành công, hệ thống tự động ghi lại lịch sử xuống Console gồm: Tên tài khoản, tên hàm, và thời gian gọi.
Yêu cầu tiên quyết: Không sửa đổi mã nguồn bên trong các Controller hiện tại để đảm bảo Clean Code. Bắt buộc sử dụng AOP để ghi log.

3. Yêu cầu kỹ thuật
   Sinh viên thực hiện tuần tự các bước thiết lập sau:

Bước 1: Khai báo Dependency

Đảm bảo trong build.gradle đã có 2 thư viện:

implementation 'org.springframework.boot:spring-boot-starter-security'
implementation 'org.springframework.boot:spring-boot-starter-aop'





Bước 2: Tạo Controller kiểm thử

Tạo AuthController với API công khai: GET /api/v1/auth/login (Trả về chuỗi: "API Public hoạt động!").
Cập nhật EmployeeController với API nội bộ: GET /api/v1/employees (Trả về danh sách 3 nhân viên cứng).
Bước 3: Cấu hình 2 tài khoản đăng nhập (In-Memory)

Trong lớp SecurityConfig, tạo một @Bean kiểu UserDetailsService.
Sử dụng User.builder() kết hợp với BCryptPasswordEncoder để khởi tạo 2 tài khoản:
Username: alice / Password: password123 / Role: USER
Username: bob / Password: password456 / Role: USER
Bước 4: Cấu hình SecurityFilterChain (Phân quyền)

Sử dụng đối tượng HttpSecurity dạng Lambda DSL để cấu hình các quy tắc:
Tắt CSRF (csrf.disable()).
Cho phép truy cập tự do (permitAll) vào requestMatchers("/api/v1/auth/").
Yêu cầu xác thực (authenticated) với tất cả các request còn lại (anyRequest()).
Bật HTTP Basic Auth (httpBasic()) để dễ dàng test qua Postman.
Bước 5: Cài đặt AOP để Ghi log Audit (Mấu chốt)

Tạo package aspect và lớp AuditLogAspect (Đánh dấu @Aspect và @Component).
Viết phương thức logEmployeeAccess(JoinPoint joinPoint) và gắn annotation @After trỏ trực tiếp (Pointcut) vào phương thức lấy danh sách nhân viên trong EmployeeController.
Logic bên trong Aspect:
Lấy tên phương thức: joinPoint.getSignature().getName().
Lấy tên người dùng: SecurityContextHolder.getContext().getAuthentication().getName().
In ra Console log với định dạng: [AUDIT LOG] Tài khoản '{username}' đã gọi hàm '{methodName}' vào lúc {thời gian}.

4. Hướng dẫn kiểm thử (Testing)
   Khởi động ứng dụng, mở cửa sổ Console Log trên IntelliJ và dùng Postman thực hiện các kịch bản sau:

Kịch bản 1: Test API Công khai (Không cần xác thực)
Thao tác: Gọi API GET http://localhost:8080/api/v1/auth/login mà không đính kèm bất kỳ thông tin Auth nào.
Kết quả: Trả về HTTP Status 200 OK và dòng chữ "API Public hoạt động!". Không có dòng log Audit nào được in ra.
Kịch bản 2: Truy cập API Nội bộ với tài khoản Alice
Thao tác: Mở Postman, gọi API GET http://localhost:8080/api/v1/employees. Chuyển sang tab Authorization → Chọn Basic Auth và điền Username: alice, Password: password123.
Kết quả Postman: Trả về HTTP Status 200 OK và danh sách nhân viên.
Kết quả Console: Hệ thống in ra:
[AUDIT LOG] Tài khoản 'alice' đã gọi hàm 'getEmployees' vào lúc 2026-05-28T10:15:30...
Kịch bản 3: Truy cập API Nội bộ với tài khoản Bob
Thao tác: Đổi thông tin Basic Auth trên Postman thành Username: bob, Password: password456 và ấn Send.
Kết quả Postman: Trả về HTTP Status 200 OK và danh sách nhân viên.
Kết quả Console: Hệ thống tiếp tục in ra:
[AUDIT LOG] Tài khoản 'bob' đã gọi hàm 'getEmployees' vào lúc 2026-05-28T10:16:45...