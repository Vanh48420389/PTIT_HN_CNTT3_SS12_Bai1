# Bài 1: Phân Tích & Lựa Chọn Phương Thức Truyền Tải (Transport) Cho MCP Server

> **Môn học:** IT_213 – Kiến trúc Microservices & AI Integration  
> **Chủ đề:** Model Context Protocol (MCP) – Transport Layer Analysis  
> **Doanh nghiệp giả định:** RikkeiExpress  

---

## 1. Ma Trận So Sánh Chi Tiết: Stdio Transport vs SSE Transport

| Tiêu chí kỹ thuật | **Stdio Transport** | **SSE Transport** |
|---|---|---|
| **Kênh truyền thông vật lý** | Luồng I/O tiêu chuẩn của tiến trình hệ điều hành (stdin / stdout). Client khởi tạo MCP Server như một subprocess con và giao tiếp qua pipe nội bộ OS. Không có socket, không có TCP. | Kênh HTTP dài (long-lived HTTP connection). Server gửi sự kiện đến client qua Server-Sent Events (HTTP text/event-stream). Client gửi yêu cầu ngược lại qua HTTP POST riêng biệt đến /messages endpoint. |
| **Phạm vi triển khai mạng** | Cục bộ hoàn toàn (Local Only). MCP Server và Client bắt buộc phải chạy trên cùng một máy (same process/host). Không thể vượt qua ranh giới mạng (LAN/WAN/Internet). | Đa dạng, có thể xuyên mạng. Client và Server có thể chạy trên các máy chủ khác nhau, thậm chí ở các Data Center hoặc Cloud Provider khác nhau, miễn là có kết nối HTTP/HTTPS. |
| **Độ trễ (Latency)** | Cực thấp (Ultra-low latency). Giao tiếp qua pipe nội nhân (kernel pipe) của OS. Không có overhead TCP handshake, không có HTTP header. Thường < 1ms. | Trung bình đến cao hơn. Phụ thuộc vào RTT mạng, TLS handshake, TCP congestion. Local: ~1–5ms. Cloud/WAN: 10ms – 200ms+. |
| **Mức độ phức tạp bảo mật** | Rất thấp – bảo mật tự nhiên theo OS. Chỉ tiến trình cha mới có quyền giao tiếp với tiến trình con. Không cần TLS, không cần API Key, không cần JWT. | Cao – yêu cầu cấu hình bảo mật tầng ứng dụng. Cần: HTTPS/TLS, Authentication (API Key/OAuth2/JWT), Authorization (RBAC), CORS policy, Rate Limiting. |

---

## 2. Lựa Chọn Transport Tối Ưu & Lập Luận Kỹ Thuật

### Kịch Bản A – Local IDE Tooling (PostgreSQL Schema Reader)
**Lựa chọn tối ưu: STDIO TRANSPORT**

**Lập luận:**
1. IDE (Cursor/Antigravity) spawn MCP Server như subprocess Java – pipe là kênh truyền tự nhiên, không cần hạ tầng mạng.
2. Độ trễ < 1ms giúp AI gợi ý SQL real-time, không gây lag cho developer.
3. Không mở port mạng → không có vector tấn công mạng → schema PostgreSQL được bảo vệ tự nhiên.
4. Cấu hình IDE đơn giản qua mcp.json với lệnh java -jar, không cần Docker/proxy.

### Kịch Bản B – Cloud Multi-Tenant Microservices (GPS Tracker)
**Lựa chọn tối ưu: SSE TRANSPORT**

**Lập luận:**
1. MCP Client (K8s CSKH) và MCP Server (GPS của đối tác) nằm ở hai infrastructure khác nhau – Stdio bất khả thi về mặt kỹ thuật.
2. SSE hỗ trợ server-push, phù hợp streaming dữ liệu GPS real-time liên tục.
3. HTTP/HTTPS dễ tích hợp qua API Gateway, đối tác chỉ cần expose một HTTPS endpoint.
4. JWT/OAuth2 per-request authentication phù hợp môi trường multi-tenant K8s.

### Kịch Bản C – Local Automated Testing Suite (File Log Reader/Writer)
**Lựa chọn tối ưu: STDIO TRANSPORT**

**Lập luận:**
1. Spring Boot App và MCP Server (file tool) đều chạy trên cùng một máy QA – Stdio là lựa chọn tự nhiên.
2. MCP Server chạy với quyền user của QA, truy cập C:/test-reports/ trực tiếp không cần mount/share.
3. Không mở HTTP port → các máy LAN khác không thể đọc file log test nhạy cảm.
4. Không cần quản lý HTTP server lifecycle → giảm cognitive load cho QA Tester.

---

## 3. Phân Tích Rủi Ro Khi Chọn Sai Transport

### Kịch Bản A: Nếu cố dùng SSE thay vì Stdio
| Rủi ro | Mô tả |
|---|---|
| Hạ tầng dư thừa | Phải khởi chạy HTTP server (Tomcat) chỉ để phục vụ 1 IDE local → lãng phí ~150–300MB RAM |
| Tăng độ trễ vô lý | TCP loopback tăng ~3–10x latency so với pipe, developer cảm nhận rõ sự chậm trễ |
| Mở cổng mạng không cần thiết | Port HTTP lắng nghe → các tiến trình/malware khác có thể đọc schema database nhạy cảm |
| Khó cấu hình | Phải quản lý URL, port, lifecycle thay vì chỉ một lệnh java -jar trong mcp.json |

### Kịch Bản B: Nếu cố dùng Stdio thay vì SSE
| Rủi ro | Mô tả |
|---|---|
| Bất khả thi kỹ thuật | Stdio không thể vượt qua ranh giới mạng – K8s không thể spawn subprocess trên máy đối tác |
| Vi phạm data sovereignty | Nếu bypass bằng cách deploy sang K8s, phải có credentials của đối tác → vi phạm least privilege |
| Không scale được | Stdio là 1-to-1, nhiều K8s pod không thể share state GPS → dữ liệu vị trí xe bị phân mảnh |
| Không có real-time push | Stdio là synchronous request/response, không hỗ trợ server-push liên tục cho GPS stream |

### Kịch Bản C: Nếu cố dùng SSE thay vì Stdio
| Rủi ro | Mô tả |
|---|---|
| Lãng phí tài nguyên | HTTP server cho file reader/writer → tiêu tốn ~150–300MB RAM chỉ để đọc/ghi file |
| Rủi ro bảo mật LAN | Port HTTP mở trên máy QA → các máy LAN khác đọc/ghi file log test nhạy cảm |
| Phức tạp filesystem | Nếu MCP Server trong container, cần volume mount C:/test-reports/ → thêm cấu hình phức tạp |
| Khởi động chậm | HTTP stack bind port → tăng thời gian khởi động test suite, ảnh hưởng CI pipeline |

---

## 4. Tổng Kết

| Kịch bản | Transport tối ưu | Lý do cốt lõi |
|---|---|---|
| A – Local IDE Tooling | **Stdio** | Same host, latency cực thấp, không cần mạng |
| B – Cloud Multi-Tenant | **SSE** | Cross-network, real-time push, multi-tenant auth |
| C – Local Testing Suite | **Stdio** | Same host, filesystem access, không expose port |

**Nguyên tắc quyết định:**
- Cùng máy (Same Host) → **STDIO TRANSPORT**
- Khác máy / xuyên mạng (Remote/Cross-network) → **SSE TRANSPORT**

---
*Tài liệu tham khảo: MCP Specification – Transport Layer, Spring AI MCP Integration Guide, RFC 6202 (Server-Sent Events)*
