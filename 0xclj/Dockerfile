FROM 0xbase

ENV JAVA_VERSION=25.0.5 \
	JAVA_HOME=/usr/local/jdk-${JAVA_VERSION} \
	NVM_VERSION=0.42.0 \
	NODE_VERSION=26.15.1 \
	LEIN_VERSION=2.13.1 \
	YARN_VERSION=1.22.22 \
	CLOJURE_VERSION=1.12.8.1686 \
	BB_VERSION=1.13.232 \
	NVM_DIR=/usr/local/nvm
ENV PATH="${JAVA_HOME}/bin:/usr/local/bin:${PATH}:${NVM_DIR}:${HOME}/bin"

# Install Java
RUN [[ $(uname -m) == "x86_64" ]] && ARCH="x64" || ARCH="aarch64" && \
	JAVA_MAJOR_VERSION=$(echo "${JAVA_VERSION}" | cut -d '.' -f 1) && \
	JAVA_BUILD=$(curl -s "https://api.github.com/repos/adoptium/temurin${JAVA_MAJOR_VERSION}-binaries/releases" | \
	jq "limit(1; .[] | select(.tag_name | startswith(\"jdk-${JAVA_VERSION}+\"))) | .tag_name | split(\"+\")[1]" | tr -d '"') && \
	URL="https://github.com/adoptium/temurin${JAVA_MAJOR_VERSION}-binaries/releases/download/jdk-${JAVA_VERSION}%2B${JAVA_BUILD%.*}/OpenJDK${JAVA_MAJOR_VERSION}U-jdk_${ARCH}_linux_hotspot_${JAVA_VERSION}_${JAVA_BUILD%.*}.tar.gz" && \
	curl -sSL -o java.tar.gz "${URL}" && \
	sudo mkdir -p ${JAVA_HOME} && \
	sudo tar -xzf java.tar.gz --strip-components=1 -C ${JAVA_HOME} && \
	rm java.tar.gz && \
	sudo ln -s ${JAVA_HOME}/bin/* /usr/bin/ && \
	java --version

# Install nvm
RUN mkdir -p ${NVM_DIR} && \
	curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v${NVM_VERSION}/install.sh | \
	PROFILE=/etc/bash.bashrc bash

# Install Clojure and Babashka
RUN curl -sSL https://github.com/clojure/brew-install/releases/download/${CLOJURE_VERSION}/linux-install.sh | sudo bash \
&& curl -sSL https://raw.githubusercontent.com/babashka/babashka/master/install | sudo bash -s

# Install lein
RUN mkdir -p $HOME/bin && \
	curl -sSL -o $HOME/bin/lein "https://raw.githubusercontent.com/technomancy/leiningen/${LEIN_VERSION}/bin/lein" && \
	chmod +x $HOME/bin/lein

# install node and yarn
RUN wget --no-verbose -O node.tar.gz "https://nodejs.org/dist/v${NODE_VERSION}/node-v${NODE_VERSION}-linux-x64.tar.gz" && \
  tar -xzf node.tar.gz -C /usr/local --strip-components=1 && \
	rm node.tar.gz && \
  ln -s /usr/local/bin/node /usr/local/bin/nodejs

RUN wget --no-verbose -O yarn.tar.gz "https://yarnpkg.com/downloads/${YARN_VERSION}/yarn-v${YARN_VERSION}.tar.gz" && \
	tar -xzf yarn.tar.gz -C /opt/ && \
	rm yarn.tar.gz && \
	ln -s /opt/yarn-v${YARN_VERSION}/bin/yarn /usr/local/bin/yarn && \
	ln -s /opt/yarn-v${YARN_VERSION}/bin/yarnpkg /usr/local/bin/yarnpkg

SHELL ["/bin/bash", "-l", "-c"]
# Verify installations
# RUN java --version && \
# 	clojure --version && \
# 	bb --version
# 	node --version
# # # Add NVM to PATH

# SHELL ["/bin/bash", "-l", "-c"]

# # Verify installations
# RUN java --version && \
# 	clj --version && \
# 	bb --version && \
# 	source ${NVM_DIR}/nvm.sh && nvm --version
