FROM ubuntu:24.04

ENV PATH="${PATH}:/root/.ghcup/bin:/root/.cabal/bin:/root/.ghc/bin" \
    BOOTSTRAP_HASKELL_NONINTERACTIVE=1

RUN apt update && apt upgrade -y

RUN apt install build-essential curl libffi-dev libffi8 libgmp-dev \
    libgmp10 libncurses-dev libncurses6 libtinfo6 pkg-config git -y

RUN curl --proto '=https' --tlsv1.2 -sSf https://get-ghcup.haskell.org | sh \
    && ghcup install ghc 9.6.7 \
    && ghcup install hls 2.10.0.0 \
    && ghcup set ghc 9.6.7 \
    && ghcup set hls 2.10.0.0

RUN cabal update \
    && cabal install cabal-gild