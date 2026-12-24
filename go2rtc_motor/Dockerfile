FROM golang:1.27-alpine AS build
RUN apk add --no-cache git
WORKDIR /src
RUN git clone --depth 1 --branch v1.11.0 https://github.com/AlexxIT/go2rtc . \
 && test "$(git rev-parse HEAD)" = "085d6ab6dbccc86b41f6416ff6dd072ed557ca72"
COPY motor.patch /tmp/motor.patch
RUN git apply /tmp/motor.patch
RUN CGO_ENABLED=0 go test ./internal/streams ./internal/xiaomi ./pkg/xiaomi/... \
 && CGO_ENABLED=0 go build -ldflags "-s -w" -trimpath -o /go2rtc .

FROM alexxit/go2rtc:1.11.0
COPY --from=build /go2rtc /usr/local/bin/go2rtc
