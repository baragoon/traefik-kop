FROM golang:alpine@sha256:d2a2953d97dbb8118f3cb2bb1e6984f85449b4439aca1be3a0882f2df21af8c3 AS builder

COPY * /go/
RUN go build -o helloworld ./

FROM alpine:latest@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc

COPY --from=builder /go/helloworld /helloworld

ENTRYPOINT ["/helloworld"]
