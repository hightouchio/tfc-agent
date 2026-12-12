# https://docs.spacelift.io/integrations/docker#standard-runner-image
FROM public.ecr.aws/spacelift/runner-terraform:v2.5.0

# Spacelift runner image doesn't have sudo or su, so we need to switch users using Docker.
USER root

# Base dependencies
RUN set -ex && apk update \
  && apk add --no-cache \
    curl \
    gnupg \
    unzip

# Install buildah and related tooling for building container images.
RUN set -ex && apk update \
  && apk add --no-cache \
    buildah \
    crun \
    fuse-overlayfs \
    shadow-uidmap

# kubectl
ARG KUBECTL_VERSION="v1.33.12"
RUN set -ex \
  && curl -fsSL --compressed -o /tmp/kubectl "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl" \
  && chmod +x /tmp/kubectl \
  && mv /tmp/kubectl /usr/local/bin/kubectl
RUN kubectl version --client

ARG TARGETOS
ARG TARGETARCH

# kubelogin, for Entra ID tokens to AKS clusters
# Checksums are pinned here rather than fetched from the same release they verify.
ARG KUBELOGIN_VERSION="v0.2.22"
ARG KUBELOGIN_SHA256_AMD64="716cbcb1880bca8f0e976b8917d06fcfe04de2c1e737eaaabbb26e2782330119"
ARG KUBELOGIN_SHA256_ARM64="306a31d80af443d06fb71e04d2feaf65a6c9cf2e7e806e87b895b77fe2093ea6"
RUN if [ "$TARGETARCH" = "arm64" ]; then SHA256="$KUBELOGIN_SHA256_ARM64"; else SHA256="$KUBELOGIN_SHA256_AMD64"; fi \
      && set -ex \
      && curl -fsSL -o /tmp/kubelogin.zip "https://github.com/Azure/kubelogin/releases/download/${KUBELOGIN_VERSION}/kubelogin-${TARGETOS}-${TARGETARCH}.zip" \
      && echo "${SHA256}  /tmp/kubelogin.zip" | sha256sum -c - \
      && unzip -q /tmp/kubelogin.zip -d /tmp/kubelogin \
      && install -m 0755 "/tmp/kubelogin/bin/${TARGETOS}_${TARGETARCH}/kubelogin" /usr/local/bin/kubelogin \
      && rm -rf /tmp/kubelogin.zip /tmp/kubelogin
RUN kubelogin --version

# AWS CLI
RUN --mount=type=bind,source=./assets/aws-cli.pub,target=/tmp/aws-cli.pub \
    gpg --import /tmp/aws-cli.pub

RUN if [ "$TARGETARCH" = "amd64" ]; then ARCH="x86_64"; else ARCH="aarch64"; fi \
      && set -ex \
      && echo "awscli-exe-${TARGETOS}-${ARCH}.zip.sig" \
      && curl -fsSL --compressed -o /tmp/awscliv2.zip.sig "https://awscli.amazonaws.com/awscli-exe-${TARGETOS}-${ARCH}.zip.sig" \
      && curl -fsSL --compressed -o /tmp/awscliv2.zip "https://awscli.amazonaws.com/awscli-exe-${TARGETOS}-${ARCH}.zip" \
      && gpg --verify /tmp/awscliv2.zip.sig /tmp/awscliv2.zip \
      && unzip -q /tmp/awscliv2.zip -d /tmp \
      && /tmp/aws/install --update \
      && rm -rf /tmp/awscliv2.zip /tmp/aws \
      && aws --version

# gcloud CLI
COPY --from=gcr.io/google.com/cloudsdktool/google-cloud-cli:572.0.0-alpine /google-cloud-sdk /google-cloud-sdk
ENV PATH=/google-cloud-sdk/bin:$PATH
# gcloud auth plugin
RUN gcloud components install gke-gcloud-auth-plugin
RUN gcloud --version && gke-gcloud-auth-plugin --version

# Switch back to the regular user.
USER spacelift