FROM ubuntu:24.04

ARG DEBIAN_FRONTEND=noninteractive
ARG ARM_TOOLCHAIN_URL="https://developer.arm.com/-/media/Files/downloads/gnu/14.2.rel1/binrel/arm-gnu-toolchain-14.2.rel1-x86_64-arm-none-eabi.tar.xz"
ARG ARM_TOOLCHAIN_SHA256="62a63b981fe391a9cbad7ef51b17e49aeaa3e7b0d029b36ca1e9c3b2a9b78823"
ARG HC32_SDK_VERSION="V1.0.13"
ARG HC32_SDK_URL="https://www.holychip.cn/Uploads/Temp/uploads2/20261221/Peripherals_Lib_V1.0.13.zip"
ARG HC32_SDK_SHA256="023200c02a4f6719afbb06de4470ac695cfc7c842e6e9b697011eca230a12705"

LABEL maintainer="2592509183@qq.com" \
      description="Docker Image for XRobot Holychip HC32F401 builds with the GNU Arm arm-none-eabi toolchain and the Holychip Peripherals_Lib SDK."

RUN apt-get update && \
    apt-get upgrade -y --no-install-recommends && \
    apt-get install -y --no-install-recommends \
      ca-certificates \
      openssl \
      xz-utils \
      git \
      curl \
      sudo \
      wget \
      zip \
      unzip \
      make \
      net-tools \
      usbutils \
      nano \
      gdb \
      cmake \
      ninja-build \
      file \
      clang-18 \
      clangd \
      clang-tidy \
      gcc \
      g++ \
      python3 \
      python3-tk \
      python3-venv \
      libgpiod-dev && \
    rm -rf /var/lib/apt/lists/*

RUN update-alternatives --install /usr/bin/clang clang /usr/bin/clang-18 100 && \
    update-alternatives --install /usr/bin/clang++ clang++ /usr/bin/clang++-18 100

RUN mv /usr/lib/python3.12/EXTERNALLY-MANAGED /usr/lib/python3.12/EXTERNALLY-MANAGED.bk || true && \
    ln -sf /usr/bin/python3 /usr/bin/python && \
    curl -sS https://bootstrap.pypa.io/get-pip.py | python3

# GNU Arm toolchain, the same one the stm32 image uses.
RUN set -eux; \
    archive="/tmp/arm-gnu-toolchain-14.2.rel1-x86_64-arm-none-eabi.tar.xz"; \
    curl -L --fail --retry 3 -o "${archive}" "${ARM_TOOLCHAIN_URL}"; \
    echo "${ARM_TOOLCHAIN_SHA256}  ${archive}" | sha256sum -c -; \
    tar -xf "${archive}" -C /opt; \
    rm -f "${archive}"; \
    toolchain="/opt/arm-gnu-toolchain-14.2.rel1-x86_64-arm-none-eabi"; \
    test -x "${toolchain}/bin/arm-none-eabi-gcc"; \
    test -x "${toolchain}/bin/arm-none-eabi-g++"; \
    for exe in "${toolchain}"/bin/*; do \
      ln -sf "$exe" "/usr/bin/$(basename "$exe")"; \
    done; \
    arm-none-eabi-gcc --version | head -n 1; \
    arm-none-eabi-g++ --version | head -n 1

# Holychip Peripherals_Lib: the BSPs point HC32_SDK_BASE at the Libraries directory.
ENV HC32_SDK_BASE=/opt/holychip/Peripherals_Lib_${HC32_SDK_VERSION}/Libraries

# holychip.cn sends the leaf certificate without the DigiCert intermediate, so
# plain curl/openssl reject it with "unable to get local issuer certificate".
# Fetch that intermediate over HTTPS from DigiCert, verify it against the system
# roots, and use a temporary bundle for this download only.
RUN set -eux; \
    ee_cert="/tmp/encryption-everywhere-dv-tls-ca-g2.crt"; \
    ee_pem="/tmp/encryption-everywhere-dv-tls-ca-g2.pem"; \
    bundle="/tmp/holychip-ca.pem"; \
    curl -fsSL --retry 3 -o "${ee_cert}" https://cacerts.digicert.com/EncryptionEverywhereDVTLSCA-G2.crt; \
    openssl x509 -inform DER -in "${ee_cert}" -out "${ee_pem}"; \
    openssl verify -CAfile /etc/ssl/certs/ca-certificates.crt "${ee_pem}"; \
    cat /etc/ssl/certs/ca-certificates.crt "${ee_pem}" > "${bundle}"; \
    zip="/tmp/Peripherals_Lib.zip"; \
    curl -fsSL --fail --retry 3 --cacert "${bundle}" -o "${zip}" "${HC32_SDK_URL}"; \
    echo "${HC32_SDK_SHA256}  ${zip}" | sha256sum -c -; \
    mkdir -p /tmp/hc32_sdk; \
    unzip -q "${zip}" "Libraries/*" -d /tmp/hc32_sdk; \
    mkdir -p "$(dirname "${HC32_SDK_BASE}")"; \
    mv /tmp/hc32_sdk/Libraries "${HC32_SDK_BASE}"; \
    rm -rf /tmp/hc32_sdk "${zip}" "${ee_cert}" "${ee_pem}" "${bundle}"; \
    test -f "${HC32_SDK_BASE}/CMSIS/Device/Holychip/HC32F401/Include/hc32f4xx.h"; \
    test -f "${HC32_SDK_BASE}/HC32F4xx_Peripherals_Driver/inc/hc32f4xx_canfd.h"; \
    test -f "${HC32_SDK_BASE}/HC32F4xx_Peripherals_Driver/src/hc32f4xx_usart.c"
