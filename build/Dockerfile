FROM quay.io/redhat-services-prod/openshift/boilerplate:latest AS builder
COPY go.mod /
COPY go.sum /
RUN go mod download
COPY . /osd-metrics-exporter
WORKDIR /osd-metrics-exporter
RUN make go-build

FROM registry.access.redhat.com/ubi9/ubi-minimal:9.9-1796160797@sha256:8f9823218c47955ba8bb32eb9840a3c0ee5c95a026f301cc96d041afa9fec411
ENV OPERATOR=/usr/local/bin/osd-metrics-exporter \
    USER_UID=1001 \
    USER_NAME=osd-metrics-exporter
# install operator binary
COPY --from=builder /osd-metrics-exporter/build/_output/bin/osd-metrics-exporter ${OPERATOR}
COPY build/bin /usr/local/bin
RUN  /usr/local/bin/user_setup
ENTRYPOINT ["/usr/local/bin/entrypoint"]
USER ${USER_UID}
