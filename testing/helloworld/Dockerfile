FROM golang:alpine@sha256:cf2fc05a29c7c40e7e14c6528ed5ca016d2b82daa1104c8004d9679589c7ed4d AS builder

COPY * /go/
RUN go build -o helloworld ./

FROM alpine:latest@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc

COPY --from=builder /go/helloworld /helloworld

ENTRYPOINT ["/helloworld"]
