FROM quay.io/redhat-services-prod/openshift/boilerplate:latest@sha256:7188e5a95a71e7c62a7806da5c0daaa272cf7f93a7c60f73e547cbf0f003a341 AS builder
COPY go.mod /
COPY go.sum /
RUN go mod download
COPY . /osd-metrics-exporter
WORKDIR /osd-metrics-exporter
RUN make go-build

FROM registry.access.redhat.com/ubi9/ubi-minimal:9.9-1796101129@sha256:5b61e076a4f213441175e0b7b48f4c0ddd574760d78fddb098c426e0417d1fe3
ENV OPERATOR=/usr/local/bin/osd-metrics-exporter \
    USER_UID=1001 \
    USER_NAME=osd-metrics-exporter
# install operator binary
COPY --from=builder /osd-metrics-exporter/build/_output/bin/osd-metrics-exporter ${OPERATOR}
COPY build/bin /usr/local/bin
RUN  /usr/local/bin/user_setup
ENTRYPOINT ["/usr/local/bin/entrypoint"]
USER ${USER_UID}
