FROM archlinux:latest

COPY . /app
WORKDIR /app

RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o main.


