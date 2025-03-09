```java
@Slf4j
@RequiredArgsConstructor
public class FeignClientErrorDecoder {

    private final ObjectMapper objectMapper;

    @Bean
    public ErrorDecoder decoder() {

        return (methodKey, response) -> {
            GlobalErrorResponse errorResponse = extractError(response);
            loggingError(methodKey, response, errorResponse);

            // throws CustomException
            throw new BusinessException(
                HttpStatus.valueOf(response.status()),
                errorResponse.getCode(),
                errorResponse.getMessage()
            );
        };
    }

    // parse to CustomErrorResponse
    private GlobalErrorResponse extractError(Response response) {
        try (InputStream responseBodyStream = response.body().asInputStream()) {
            String body = StreamUtils.copyToString(responseBodyStream, StandardCharsets.UTF_8);
            return objectMapper.readValue(body, GlobalErrorResponse.class);
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }

    private void loggingError(String methodKey, Response response, GlobalErrorResponse errorResponse) {
        Request request = response.request();

        log.error(""" 
                    \s
                        Request Fail: {}
                        URL: {} {}
                        Status: {}
                        Request Header: {}
                        Request Body: {}
                        Response Body: {}
                    \s""",
            methodKey,
            request.httpMethod(),
            request.url(),
            response.status(),
            extractRequestHeader(request),
            extractRequestBody(request),
            errorResponse
        );
    }

    private static String extractRequestHeader(Request request) {
        Map<String, Collection<String>> headers = request.headers();

        if (Objects.nonNull(headers)) {
            return headers.toString();
        }
        return EMPTY;
    }

    private static String extractRequestBody(Request request) {
        byte[] body = request.body();

        if (Objects.nonNull(body)) {
            new String(body, StandardCharsets.UTF_8);
        }
        return EMPTY;
    }
```