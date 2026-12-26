# The tools of templates/init.gitlab-ci.yml. Changing this folder publishes a new image; the CI pins it by digest.
FROM golang:1.26-alpine@sha256:4d2cf55d41880773be5cf6ad35fbdd53d3555d44e476a7892594482eac973bbe AS enry
# Go checks the module against sum.golang.org
RUN CGO_ENABLED=0 go install -trimpath -ldflags='-s -w' github.com/go-enry/go-enry/v2/cmd/enry@v2.9.6

FROM aldanial/cloc:2.08@sha256:f4159515ece7b8d7c3729db25ef613b2f9c3e8c368f772ae5348bd6452bd57b3 AS cloc

FROM alpine:3.24@sha256:f59abe656b692d901e184be3445e084786602108599d2a51d229c0f5a48c71bf
RUN apk add --no-cache git~2.54 curl~8.23 jq~1.8 perl~5.42
COPY --from=enry /go/bin/enry /usr/local/bin/enry
COPY --from=cloc /usr/src/cloc /usr/local/bin/cloc
RUN git --version && curl --version && jq --version && cloc --version && enry --version
