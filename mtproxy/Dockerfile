FROM golang:1.27-alpine AS build
RUN apk add --no-cache git
RUN git clone --depth 1 --branch v2.3.0 https://github.com/9seconds/mtg.git /app
WORKDIR /app
RUN go get golang.org/x/net@v0.64.0 golang.org/x/crypto@latest && go mod tidy
RUN CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o /mtg

FROM gcr.io/distroless/static-debian13:nonroot
COPY --from=build /mtg /mtg
ENTRYPOINT ["/mtg"]
CMD ["run", "/config/config.toml"]