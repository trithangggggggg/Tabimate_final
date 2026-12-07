# Tabimate

Bộ khung nền tảng du lịch Nhật Bản B2B/B2B2C, dự kiến hỗ trợ tiếng Việt, Nhật và Anh. [Cây thư mục và tệp đầy đủ](TREE.txt) ghi lại thời điểm bàn giao, kể cả .gitkeep.

## Kiểm tra cục bộ

Dùng JDK 21, Maven 3.9 và Node.js 24 với npm. Chạy từ thư mục gốc.

~~~sh
cd frontend
npm ci
npm run format:check
npm run lint
npm run build
cd ..
mvn -B -f backend/pom.xml verify
mvn -B -f backend/tourism-service/pom.xml verify
~~~

Frontend chỉ gắn React vào phần tử gốc và hiển thị trang trống. Mỗi service có hàm main, tên, cổng và cấu hình log. Chưa có route nghiệp vụ, dữ liệu, xác thực, mô hình AI hay ca kiểm thử. Lệnh npm test dùng trình chạy test của Node và hiện tìm thấy 0 test. Maven verify kiểm tra biên dịch và đóng gói.

## Phân tích E-Commerce_Nexor

| Phạm vi khảo sát | Quy ước giữ lại và điều chỉnh |
| --- | --- |
| client | React 19, Vite, TypeScript, alias, api/services, components/common, layouts, pages theo vai trò, hooks, routes, store và utils. Tabimate giữ TypeScript, chuyển Zustand sang Redux Toolkit và Oxlint sang ESLint cùng Prettier. Thêm features và locales. |
| server | Một ứng dụng Gradle Java 21, Boot 4.1.0, plugin quản lý dependency, package theo tầng, model/dto tách request và response, test song song với main. Chuyển sang Maven, đưa entity và dto trực tiếp vào từng service. Chưa cần lớp impl, scheduler hay thư viện xuất tài liệu. |
| AI | Tham chiếu dùng starter 1.0.0-M6 và có mã trong namespace org.springframework.ai. Việc trùng namespace có thể gây xung đột khi nâng cấp. Tabimate dùng BOM ổn định, chỉ thêm spring-ai-model ở ai-service và giữ mã ứng dụng trong com.tabimate. |
| Hạ tầng | Hai Dockerfile nhiều giai đoạn, backend chạy non-root. Compose nối MySQL, app và Nginx qua hai mạng, dùng volume MySQL. Nginx phân tuyến web, API và uploads. Tách proxy khỏi frontend, thêm Redis, tách mạng và môi trường. Bỏ tuyến uploads và bộ SonarQube/PostgreSQL riêng khi chưa cần. |
| .github/workflows/ci-cd.yml | Một workflow push, PR và thủ công, kiểm tra môi trường, test Gradle, build Vite, Compose, smoke test, log lỗi, GHCR, dọn tài nguyên và SSH. Tách thành bốn mẫu để giới hạn phạm vi build, tránh phát hành ngoài ý muốn và dự phòng rollback. |
| docs | Ba tài liệu đánh số cho kịch bản demo, báo cáo DevOps và báo cáo E2E. Giữ cách đánh số, chia 21 mẫu theo chủ đề để nhóm bổ sung dần. |
| Gốc | README, script Windows, image, cấu hình IDE và môi trường cục bộ. Loại khỏi bộ khung các tài nguyên riêng, thông tin môi trường, log, cache và đầu ra build. |

## Ranh giới backend

Giữ 9 service theo đề bài. backend/pom.xml chỉ gom module để kiểm tra cùng lúc. Mỗi POM con kế thừa trực tiếp Spring Boot và dùng được với riêng thư mục của nó. Cổng dưới đây là cổng ứng dụng mặc định, có thể đổi qua SERVER_PORT.

| Service | Cổng | Phạm vi dự kiến |
| --- | ---: | --- |
| api-gateway | 8080 | Gateway WebFlux, nơi định tuyến yêu cầu sau này |
| identity-service | 8081 | Tài khoản, xác thực và phân quyền |
| tourism-service | 8082 | Địa phương, điểm tham quan và vui chơi |
| culture-service | 8083 | Lịch sử, văn hóa và lễ hội |
| ai-service | 8084 | Hội thoại, trợ lý, RAG và gọi công cụ |
| itinerary-service | 8085 | Lập và gợi ý lịch trình |
| business-service | 8086 | Doanh nghiệp, đối tác và tổ chức |
| analytics-service | 8087 | Thống kê và phân tích |
| notification-service | 8088 | Email và thông báo |

- src/main/java/com/tabimate chứa mã theo service. config cho cấu hình, controller cho HTTP, service cho xử lý, repository và entity cho lưu trữ. dto/request và dto/response tách hợp đồng vào/ra, mapper chuyển đổi kiểu.
- exception dành cho lỗi, security cho bảo mật, enums cho tập giá trị, util cho tiện ích, client cho kết nối ngoài và event cho sự kiện. rag và tool chỉ giữ chỗ cho AI.
- src/main/resources chứa cấu hình Spring. src/test/java phản chiếu package chính. Gateway không sở hữu database.

## Thư mục frontend

- public chứa tệp tĩnh. src/assets/images và styles dành cho hình ảnh và kiểu hiển thị. components/common chứa thành phần dùng chung. components, layouts và pages tách traveler, business, admin theo đối tượng sử dụng.
- app dành cho cấu hình ứng dụng và store. features nhóm theo auth, user, tourism, culture, chatbot, itinerary, business, analytics, admin. hooks dành cho React hooks, routes cho điều hướng, utils cho hàm tiện ích.
- api/services dành cho gọi HTTP theo dịch vụ. services dành cho phối hợp các thao tác phía trình duyệt. locales/vi, ja, en dành cho bản dịch. Chưa khởi tạo store, slice, router, client HTTP hoặc bản dịch.

## Công nghệ và dependency

Spring Boot 4.1.3 quản lý starter Web MVC, test và plugin đóng gói. Gateway dùng Spring Cloud 2025.1.5 với Gateway Server WebFlux. AI dùng Spring AI 2.0.3. Tham khảo [tương thích Spring Cloud với Boot 4.1](https://spring.io/blog/2026/06/11/spring-cloud-2025-1-2-aka-oakwood-has-been-released/) và [Spring AI 2.0](https://spring.io/blog/2026/06/12/spring-ai-2-0-0-GA-available-now/).

Các profile Maven mặc định tắt. persistence thêm Spring Data JPA và MySQL Connector/J cho tám service nghiệp vụ. security thêm Spring Security cho gateway và identity. redis thêm Spring Data Redis cho identity và tourism, bản reactive cho gateway. Phải chuẩn bị cấu hình kết nối hoặc chính sách bảo mật trước khi dùng. Profile Maven chọn dependency lúc build, khác với profile Spring dev/prod lúc chạy.

| Nhóm npm | Phiên bản trong lockfile |
| --- | --- |
| dependencies | @reduxjs/toolkit 2.16.0, axios 1.22.0, i18next 25.10.10, react 19.3.1, react-dom 19.3.1, react-i18next 16.6.6, react-redux 9.3.1, react-router-dom 7.18.7 |
| devDependencies | @eslint/js 10.0.1, @types/node 24.19.4, @types/react 19.3.3, @types/react-dom 19.3.0, @vitejs/plugin-react 6.3.1, eslint 10.16.0, prettier 3.10.2, typescript 6.0.3, typescript-eslint 8.74.0, vite 8.4.1 |

## Dữ liệu và hạ tầng

- database/init dành cho khởi tạo MySQL ở dev. migrations và seeds chia theo tám service. backups giữ bản sao ngoài Git, restore dành cho quy trình phục hồi. Có thể dùng chung MySQL 8.4 ở dev, mỗi service cần database và tài khoản riêng chỉ được cấp quyền trong database đó. Chưa tạo schema hay quyền. Trao đổi dữ liệu qua API hoặc sự kiện.
- infrastructure/docker/mysql và redis dành cho cấu hình bổ sung. Redis 7.4 dự kiến phục vụ cache, session và giới hạn tần suất. nginx/dev và nginx/prod chứa reverse proxy. monitoring và scripts giữ chỗ cho quan sát hệ thống và vận hành.
- Compose dev build từ từng thư mục. Compose prod độc lập dùng IMAGE_PREFIX và tag riêng từng thành phần. Hai môi trường dùng project và volume riêng. Mạng edge phục vụ proxy, services nối backend, data và cache cô lập MySQL và Redis. Chỉ proxy ánh xạ cổng loopback. Cần bổ sung TLS, quản lý secret, kiểm tra readiness và ghim digest trước khi triển khai.
- docs gồm requirements, architecture, database, api, ai, security, testing, deployment, project-management, decisions và diagrams. Tên từng mẫu nêu phạm vi tài liệu.

## Danh mục cấu hình

| Vị trí | Tệp |
| --- | --- |
| Gốc | .editorconfig, .gitignore, .dockerignore, .env.example, docker-compose.yml, docker-compose.prod.yml |
| frontend | package.json, package-lock.json, tsconfig.json, vite.config.ts, eslint.config.js, .prettierrc.json, .prettierignore, Dockerfile, .dockerignore, default.conf |
| backend | pom.xml tổng hợp |
| Mỗi service | pom.xml, Dockerfile, .dockerignore, src/main/resources/application.yml, application-dev.yml, application-prod.yml |
| infrastructure/nginx | dev/default.conf, prod/default.conf |
| .github/workflows | frontend-ci.yml.example, backend-ci.yml.example, image-build.yml.example, cd.yml.example |

Các workflow có đuôi .example nên GitHub Actions không chạy. CI frontend lọc theo đường dẫn. CI backend chỉ gọi Maven khi module thay đổi hoặc POM tổng thay đổi. Mẫu image chọn một thành phần và gắn tag SHA. Push GHCR chỉ ở dạng chú thích. CD bị khóa, chừa bước SSH, smoke test và khôi phục digest trước. Không chứa thông tin máy chủ hoặc khóa.

## Hướng mở rộng

1. Thống nhất hợp đồng API, kiểm thử và ranh giới dữ liệu trước khi thêm migration. Chỉ chọn broker khi có luồng sự kiện liên dịch vụ.
2. Dùng DNS của Compose ban đầu. Cân nhắc Service Discovery và Config Server khi có nhiều bản sao hoặc cấu hình dùng chung. Thêm distributed tracing khi cần theo dõi yêu cầu qua nhiều service.
3. Đánh giá nguồn dữ liệu, quyền sử dụng, chất lượng truy xuất vi/ja/en và chi phí trước khi chọn vector database cho RAG.
4. Trước khi bật CD, kiểm chứng image, phân quyền GHCR, xác minh host SSH, thử smoke test và diễn tập rollback trên môi trường thử nghiệm.
