# GENERATED L-009 hermetic Erlang build (--network=none, SBOM+SLSA-attestation-producing).
# Pinned bases from BASE_IMAGE_DIGESTS.lock; vendored erlang.mk deps/ + source-dist tarball + debs from Dockerfile.vendor.
FROM ubuntu:24.04@sha256:71ce974fca8456629225ce15108a7d8907a5a24da3afc1d45936d043dbf0d8eb AS otpbuild
ENV DEBIAN_FRONTEND=noninteractive LANG=C.UTF-8 LC_ALL=C.UTF-8
# dpkg-install the vendored build toolchain (gcc/g++/make/perl/libssl-dev/libncurses-dev/...) — no apt, fully offline.
RUN --mount=type=bind,source=vendored/build-debs,target=/tmp/bdebs \
    set --; for f in /tmp/bdebs/*.deb; do [ -e "$f" ] && set -- "$@" "$f"; done; \
    for pass in 1 2 3 4 5; do [ $# -eq 0 ] || dpkg -i --skip-same-version "$@" >/dev/null 2>&1 && break; done; \
    dpkg --configure -a && bad= && for d in "$@"; do p=$(dpkg-deb -f "$d" Package) v=$(dpkg-deb -f "$d" Version); \
      case "$(dpkg-query -W -f='${Version} ${db:Status-Abbrev}' "$p" 2>/dev/null)" in "$v ii"*) ;; *) bad="$bad $p=$v" ;; esac; done && \
    { [ -z "$bad" ] || { echo "vendored debs not installed at their vendored version:$bad" >&2; false; }; }
COPY vendored/otp-src/ /tmp/otp-src/
ARG SOURCE_DATE_EPOCH=1797444068
ENV SOURCE_DATE_EPOCH=${SOURCE_DATE_EPOCH}
# Erlang/OTP 28.5.0.8 from source into /usr/local, linked against this base's OpenSSL/ncurses/zlib.
RUN : "${SOURCE_DATE_EPOCH:?the OTP build needs SOURCE_DATE_EPOCH}" && \
    echo "8a696e15bcbe5d57197b1f4c03c92d415f9fd9af70f9222a05911c8a5463cba6  /tmp/otp-src/otp_src_28.5.0.8.tar.gz" | sha256sum -c - && \
    echo "2f87be1702583ecbeee82c0ad4d6353de96463cfa0fa6e7557e05f68d90da869  /tmp/otp-src/elixir-1.20.4.tar.gz" | sha256sum -c - && \
    mkdir -p /usr/src/otp && tar -xzf /tmp/otp-src/otp_src_28.5.0.8.tar.gz -C /usr/src/otp --strip-components 1 --no-same-owner && \
    cd /usr/src/otp && export ERL_TOP=/usr/src/otp && \
    ./configure --prefix=/usr/local --without-javac --without-wx --without-odbc --disable-sctp --enable-jit && \
    make -j"$(nproc)" && make install && \
    find /usr/local/lib/erlang -type d -name examples -exec rm -rf '{}' + && \
    cd / && rm -rf /usr/src/otp
# Elixir 1.20.4 from source into /opt/elixir: a BUILD tool only (the product bundles what it needs).
ENV ERL_COMPILER_OPTIONS=deterministic
RUN mkdir -p /usr/src/elixir && tar -xzf /tmp/otp-src/elixir-1.20.4.tar.gz -C /usr/src/elixir --strip-components 1 --no-same-owner && \
    make -C /usr/src/elixir && make -C /usr/src/elixir install PREFIX=/opt/elixir && \
    rm -rf /usr/src/elixir /tmp/otp-src
ENV PATH=/opt/elixir/bin:${PATH}
# Fail here, not at boot, if the crypto NIF did not build, or did not link the distro's libcrypto.
RUN erl -noshell -eval 'ok = crypto:start(), io:format("OTP ~s ~p~n", [erlang:system_info(otp_release), crypto:info_lib()]), halt().' && \
    ldd /usr/local/lib/erlang/lib/crypto-*/priv/lib/crypto.so | grep -qE 'libcrypto\.so\.3 => /(usr/)?lib/x86_64-linux-gnu/' && \
    elixir --version
FROM otpbuild AS erlbuild
WORKDIR /src
COPY vendored/couchdb-src/ .
# `make package-generic-unix` re-runs erlang.mk's source-dist, which calls git (commit date +
# `git ls-files`). The vendor stage rm'd .git (a nested repo can't be committed into the kit tree).
# Re-create a THROWAWAY local git here so those calls succeed — git init/add/commit are pure-local,
# no network, so --network=none holds. Fixes the Error-123 `touch: invalid date format` from an empty git log.
ARG SOURCE_DATE_EPOCH=1797444068
RUN git config --global --add safe.directory '*' && git init -q && git add -A -f && \
    GIT_AUTHOR_DATE="@${SOURCE_DATE_EPOCH} +0000" GIT_COMMITTER_DATE="@${SOURCE_DATE_EPOCH} +0000" \
    git -c user.email=build@readystack.dev -c user.name=readystack commit -q -m dist
# erlang.mk zips escripts with `7z a`, which stamps each entry with its file's mtime (the compile time): run
# it through kitforge-7z, which first sets the archived files' mtime to SOURCE_DATE_EPOCH.
COPY kitforge-7z /usr/local/kitforge/bin/7z
RUN chmod 0755 /usr/local/kitforge/bin/7z
ENV PATH=/usr/local/kitforge/bin:${PATH}
RUN rm -rf .git && ./configure --spidermonkey-version 115 && make release && tar -C rel --sort=name --mtime="@${SOURCE_DATE_EPOCH}" --owner=0 --group=0 --numeric-owner -cf couchdb-release.tar couchdb
# rebar escriptize zips in memory with OTP's zip module, which stamps each entry with the build's clock time:
# kitforge-zip-sde sets every escript's and .ez's zip times to SOURCE_DATE_EPOCH once the release is in place.
COPY kitforge-zip-sde /usr/local/kitforge/kitforge-zip-sde
RUN mkdir -p /opt/couchdb && tar -xf couchdb-release.tar -C /opt/couchdb --strip-components 1 && \
    find /opt/couchdb -name '*.gz' -exec sh -c 'gzip -dc "$0" | gzip -n -9 > "$0.det" && mv "$0.det" "$0"' {} ';' && \
    python3 /usr/local/kitforge/kitforge-zip-sde /opt/couchdb
FROM ubuntu:24.04@sha256:71ce974fca8456629225ce15108a7d8907a5a24da3afc1d45936d043dbf0d8eb
ENV DEBIAN_FRONTEND=noninteractive PATH=/opt/couchdb/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
RUN --mount=type=bind,source=vendored/debs,target=/tmp/debs \
    set --; for f in /tmp/debs/*.deb; do [ -e "$f" ] && set -- "$@" "$f"; done; \
    for pass in 1 2 3 4 5; do [ $# -eq 0 ] || dpkg -i --skip-same-version "$@" >/dev/null 2>&1 && break; done; \
    dpkg --configure -a && bad= && for d in "$@"; do p=$(dpkg-deb -f "$d" Package) v=$(dpkg-deb -f "$d" Version); \
      case "$(dpkg-query -W -f='${Version} ${db:Status-Abbrev}' "$p" 2>/dev/null)" in "$v ii"*) ;; *) bad="$bad $p=$v" ;; esac; done && \
    { [ -z "$bad" ] || { echo "vendored debs not installed at their vendored version:$bad" >&2; false; }; } && \
    rm -rf /var/lib/apt/lists/* \
           /var/log/dpkg.log /var/log/alternatives.log /var/log/apt /var/cache/ldconfig/aux-cache /var/cache/fontconfig
ARG SOURCE_DATE_EPOCH=1797444068
RUN groupadd -r -g 5984 couchdb && useradd -r -u 5984 -g couchdb -d /opt/couchdb -m couchdb && \
    : "${SOURCE_DATE_EPOCH:?SOURCE_DATE_EPOCH must be set for a reproducible build}" && \
    sed -ri "s/^([^:]*:[^:]*):[0-9]*:/\1:$((SOURCE_DATE_EPOCH/86400)):/" /etc/shadow && \
    rm -f /etc/passwd- /etc/shadow- /etc/group- /etc/gshadow-
COPY --from=erlbuild /opt/couchdb /opt/couchdb
# the release's own ERTS and NIFs: every library they link must come from runtime_packages
RUN for f in /opt/couchdb/erts-*/bin/beam.smp $(find /opt/couchdb/lib -name '*.so'); do if ldd "$f" | grep -F 'not found'; then echo "unresolved library in $f"; exit 1; fi; done
COPY docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh
COPY 10-docker-default.ini /opt/couchdb/etc/default.d/10-docker-default.ini
COPY vm.args /opt/couchdb/etc/vm.args
RUN chmod 0755 /usr/local/bin/docker-entrypoint.sh
RUN ln -s usr/local/bin/docker-entrypoint.sh /docker-entrypoint.sh && mkdir -p /opt/couchdb/data /opt/couchdb/var/log /opt/couchdb/etc/local.d && chown couchdb:couchdb /opt/couchdb && chown -R couchdb:couchdb /opt/couchdb/etc /opt/couchdb/data /opt/couchdb/var && chmod 0755 /opt/couchdb/etc/local.d
LABEL org.opencontainers.image.licenses="Apache-2.0"
LABEL org.opencontainers.image.title="Apache CouchDB"
LABEL org.opencontainers.image.source="https://github.com/readystack-dev/couchdb"
LABEL org.opencontainers.image.description="Apache CouchDB is the open-source document database that syncs: JSON documents over HTTP, MapReduce views, Mango queries and multi-master replication. This image runs CouchDB 3.5 built from Apache's source release on Ubuntu 24.04, as a non-root user, with upstream's own Docker entrypoint and COUCHDB_USER / COUCHDB_PASSWORD setup."
LABEL org.opencontainers.image.version="3.5.3-CE-ubuntu24.04-r10"
LABEL org.opencontainers.image.revision="7a1f97558cea50d7e79604c3f0707d4adfad3708"
LABEL readystack.upstream.source="https://github.com/apache/couchdb"
LABEL org.opencontainers.image.url="https://readystack.dev/products/couchdb"
LABEL org.opencontainers.image.documentation="https://github.com/readystack-dev/couchdb#readme"
LABEL org.opencontainers.image.authors="ReadyStack <contact@readystack.dev>"
LABEL org.opencontainers.image.vendor="ReadyStack.dev"
HEALTHCHECK --interval=10s --timeout=10s --start-period=20s \
  CMD curl -fsS -o /dev/null http://127.0.0.1:5984/_up || exit 1
USER couchdb
EXPOSE 5984 4369 9100
ENTRYPOINT ["tini", "--", "/usr/local/bin/docker-entrypoint.sh"]
CMD ["/opt/couchdb/bin/couchdb"]
