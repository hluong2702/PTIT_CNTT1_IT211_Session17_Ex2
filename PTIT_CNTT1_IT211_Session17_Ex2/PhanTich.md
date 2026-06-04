Điểm mấu chốt nằm ở sự mâu thuẫn về trình tự thực hiện trong phương thức doFilterInternal:

Sự phụ thuộc vòng lặp: Trong mã nguồn lỗi, bạn gọi tokenProvider.validateToken(jwt, null). Tuy nhiên, để xác thực một Token đầy đủ (kiểm tra tính toàn vẹn + kiểm tra xem username trong token có khớp với Database hay không), phương thức validateToken thường yêu cầu đối tượng UserDetails.

Giá trị null tai hại: Khi truyền null vào tham số UserDetails, phương thức validateToken bên trong JwtTokenProvider (theo logic chuẩn) sẽ thực hiện lệnh kiểm tra: username.equals(userDetails.getUsername()). Vì userDetails là null, nó sẽ ném ra NullPointerException hoặc trả về false.

Hậu quả: * Khối mã bên trong if không bao giờ được thực hiện hoàn chỉnh.

Quan trọng nhất: Lệnh SecurityContextHolder.getContext().setAuthentication(...) chưa bao giờ được gọi.

Trong Spring Security, nếu SecurityContextHolder trống, hệ thống mặc định coi người dùng là vô danh (Anonymous), dẫn đến lỗi 403 Forbidden khi truy cập các API yêu cầu quyền hạn.