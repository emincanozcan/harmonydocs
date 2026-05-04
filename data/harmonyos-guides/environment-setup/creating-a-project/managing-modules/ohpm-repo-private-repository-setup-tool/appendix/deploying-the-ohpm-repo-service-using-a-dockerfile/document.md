# Deploying the ohpm-repo Service Using a Dockerfile

A Dockerfile, a text file used to build a Docker image, contains commands and instructions that enable the following operations:

-   Specifying a base image
-   Creating a project directory
-   Modifying the **config.yaml** file
-   Setting environment variables
-   Creating a user and setting file permissions
-   Running the **install** command to update environment variables
-   Running the **start** command to launch the private repository service

This topic describes how to use Docker commands to set up the ohpm-repo service on a Linux system.

**Environment Setup**

1.  Download the [Docker image](https://www.docker.com/) and set up the environment.
2.  Download the ohpm-repo tool package and rename the downloaded package to **ohpm-repo.zip**. ([Click here to obtain the package](https://developer.huawei.com/consumer/en/download/ohpm-repo).)
3.  Place the Dockerfile and **ohpm-repo.zip** in the same directory.
    
    The Dockerfile template is as follows:
    
    _\# Use the official Node.js 18 image._
    FROM node:18
    COPY ./ohpm-repo.zip /tmp/ohpm-repo.zip
    RUN mkdir -p /opt/ohpm-repo && \\
        unzip /tmp/ohpm-repo.zip -d /opt/ohpm-repo && \\
        rm -f /tmp/ohpm-repo.zip
    _\# Modify the listen configuration in conf/config.yaml. Do not use localhost or 127.0.0.1; instead, use 0.0.0.0._
    RUN if \[ -f /opt/ohpm-repo/conf/config.yaml \]; then \\
          sed -i 's/listen: \[^ \]\*/listen: 0.0.0.0:8088/g' /opt/ohpm-repo/conf/config.yaml; \\
        fi
    ENV OHPM\_REPO\_BIN\_DIR="/opt/ohpm-repo/bin"
    ENV PATH="${OHPM\_REPO\_BIN\_DIR}:${PATH}"
    _\# Create a user. Do not run the ohpm-repo install and ohpm-repo start commands as the root user._
    RUN useradd -m myuser && \\
        chown -R myuser:myuser /opt/ohpm-repo && \\ 
        chmod -R 755 /opt/ohpm-repo
    USER myuser
    RUN ohpm-repo install
    ENV OHPM\_REPO\_DEPLOY\_ROOT="/home/myuser/ohpm-repo"
    CMD \["ohpm-repo", "start"\]
    

**ohpm-repo Service Deployment**

1.  Build an image in the directory containing the Dockerfile.
    
    docker build -t ohpm-repo .
    
2.  Start the service. You can run it in the foreground or the background.
    
    _#_ Command to run in the foreground
    docker run -it -p 8088:8088 ohpm-repo
    _#_ Command to run in the background
    docker run -d --restart=unless-stopped --name ohpm-repo -p 8088:8088 ohpm-repo
    
3.  Access the ohpm-repo service by visiting the IP address **8088** in a browser.
