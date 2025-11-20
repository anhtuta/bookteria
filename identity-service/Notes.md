# Notes about this project

Phần này sẽ giải thích code hoặc note lại những thứ quan trọng từ youtube của tác giả

Sẽ không comment trực tiếp vào code vì không muốn sửa đổi code của tác giả

Playlist: https://youtube.com/playlist?list=PL2xsxmVse9IaxzE8Mght4CFltGOqcG6FC&si=C3-koTia8WKNJV0z

## Lombok, MapStruct

`Lombok` sẽ gen code class gồm các method setter, getter,... ở thư mục `target`, vào mà xem

Tương tự, `mapstruct` cũng gen code class mapper ở `target` folder như `lombok`

## Config Spring security

[SecurityConfig](./src/main/java/com/devteria/identity/configuration/SecurityConfig.java)

```java
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity httpSecurity) throws Exception {
        httpSecurity.authorizeHttpRequests(request -> request.requestMatchers(HttpMethod.POST, PUBLIC_ENDPOINTS)
                .permitAll()
                .anyRequest()
                .authenticated());

        // Khi dùng oauth2 resource server, thì ta chỉ cần config như này, spring security sẽ tự động handle:
        // - Auth header của request phải có dạng "Bearer <token>" để spring security lấy token ra xác thực
        // - Token jwt này khi decode sẽ có các claim như: scope, authorities...
        // - Ex: scope: "ROLE_ADMIN CREATE_POST REJECT_POST". Scope này gồm cả rple và permission
        // - Spring security sẽ lấy các giá trị trong claim scope và set vào authorities của user
        // - Sau đó ta có thể dùng @PreAuthorize("hasRole('ROLE_ADMIN')"), hoặc @PreAuthorize("hasAuthority('CREATE_POST')")
        // để check quyền
        // - Nhược điểm: nếu nhét quá nhiều permission, thì token sẽ quá dài ko gửi được qua header
        // Ref: https://youtu.be/vtnUYg5xYu4?si=DC5yIrTXgGvgaZNZ
        httpSecurity.oauth2ResourceServer(oauth2 -> oauth2.jwt(jwtConfigurer -> jwtConfigurer
                        .decoder(customJwtDecoder)
                        .jwtAuthenticationConverter(jwtAuthenticationConverter()))
                .authenticationEntryPoint(new JwtAuthenticationEntryPoint()));
        httpSecurity.csrf(AbstractHttpConfigurer::disable);

        return httpSecurity.build();
    }
    // ...
}
```

Service Identity này sẽ dùng RBAC, tức là dùng cả role và permission để phân quyền, mỗi quan hệ như sau:

- User - Role: many to many
- Role - Permission: many to many

Thông tin role và permission sẽ được lưu vào payload của JWT, spring security sẽ tự biết đọc chúng ra và phân quyền

Update: khi chưa có api-gateway thì sẽ làm như vậy, nhưng giờ có api-gateway thì khả năng cao sẽ xác thực và phân quyền ở api-gateway

Refresh token, logout: đều phải invalidate token cũ, hiện tại đang dùng cách là lưu các invalid token ở database, bảng `invalidated_token`

Refresh token dùng khi nào:

- Khi client (webapp, mobile app) gọi tới backend và bị lỗi 401
- Client lúc này KHÔNG forward lỗi 401 cho user, thay vào đó nó sẽ dùng refreshToken, gọi API refresh để lấy token mới
- Nhưng nếu refreshToken bị hết hạn, user phải login lại

## Message for validation

Có thể dùng custom message cho field validation như sau, bên [GlobalExceptionHandler](./src/main/java/com/devteria/identity/exception/GlobalExceptionHandler.java) sẽ parse string này sang kiểu `ErrorCode` và xử lý:

```java
public class UserCreationRequest {
    // Bên GlobalExceptionHandler sẽ ép string USERNAME_INVALID sang kiểu ErrorCode và xử lý
    @Size(min = 4, message = "USERNAME_INVALID")
    String username;
}

@ControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(value = MethodArgumentNotValidException.class)
    ResponseEntity<ApiResponse> handlingValidation(MethodArgumentNotValidException exception) {
        String enumKey = exception.getFieldError().getDefaultMessage();
        ErrorCode errorCode = ErrorCode.INVALID_KEY;
        try {
            errorCode = ErrorCode.valueOf(enumKey);
        } catch (IllegalArgumentException e) {
        }

        ApiResponse apiResponse = new ApiResponse();
        apiResponse.setCode(errorCode.getCode());
        return ResponseEntity.badRequest().body(apiResponse);
    }
    //...
}
```
