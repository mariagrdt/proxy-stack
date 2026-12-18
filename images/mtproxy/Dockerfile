FROM golang:1.27-alpine@sha256:8a75a689dd0c842764e6df05ff6d8a06fd2c2824f3668352f747bef28e6b39fa AS build
RUN apk add --no-cache git
RUN git clone --depth 1 --branch v2.3.0 https://github.com/9seconds/mtg.git /app
WORKDIR /app
RUN go get golang.org/x/net@v0.64.0 && go mod tidy
RUN CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o /mtg

FROM gcr.io/distroless/static-debian13:nonroot@sha256:8ce6dd87e9823c5b48dcfb2c8604714ccb351ce59607327bcc4957448da279b5
COPY --from=build /mtg /mtg
ENTRYPOINT ["/mtg"]
CMD ["run", "/config/config.toml"]