FROM node:22

# 拷贝启动脚本和配置
WORKDIR /root/
COPY . .
RUN sed -i 's/\r$//' /root/entrypoint.sh
RUN mkdir -p /root/.hydro && cp /root/judge.yaml /root/.hydro/judge.yaml
RUN chmod +x ./entrypoint.sh

RUN apt-get -qq update && \
    apt-get install -y \
    gcc g++ \
    python3 \
    pypy3 \
    fpc fp-compiler \
    openjdk-17-jdk-headless \
    rustc \
    ghc cabal-install \
    libjavascriptcoregtk-4.0-bin \
    golang \
    ruby \
    mono-runtime mono-mcs \
    kotlin \
    php php-cli \
    bash \
    wget

# 安装 Python 2.7 手动编译
RUN wget https://www.python.org/ftp/python/2.7.18/Python-2.7.18.tgz && \
    tar -xf Python-2.7.18.tgz && \
    cd Python-2.7.18 && \
    ./configure --with-pydebug && \
    make -s -j$(nproc) && \
    ln -s $(pwd)/python /usr/bin/python && \
    ln -s $(pwd)/python /usr/bin/python2


# 安装 hydrojudge 和沙箱
RUN yarn global add pm2 @hydrooj/hydrojudge && \
    wget https://github.com/criyle/go-judge/releases/download/v1.8.0/go-judge_1.8.0_linux_amd64 -O /usr/bin/sandbox && \
    chmod +x /usr/bin/sandbox

ENTRYPOINT ["/root/entrypoint.sh"]


