# 🚀 **DevOps Project: Deploying frontend in one Docker Container and Backend in one Docker container, Databse in another server**

## **Fontend is in React and Backend in PHP-Laravel**

In this production-level DevOps project, developers push code that flows through an approval-driven promotion pipeline—from the initial testing branch, where the testing team reviews and authorizes the changes, to the pre-production (preprod) branch, pending the preprod team's sign-off, and finally into the main branch after main team approval. Once merged into main, Jenkins automatically builds the code, runs static code analysis via SonarQube, performs file-level vulnerability scanning with Trivy, builds a Docker image for frontend and backend that it again scans with Trivy, then pushes the secured image to Docker Hub.Build the docker Container for frontend and backend.


**Step 1: Launch EC2 (ubuntu 22.04)**

- Provision an EC2 instance on AWS with Ubuntu 22.04,volume 29gb,t3.medium. 
- Connect to the instance using SSH.
- Allow ports

  - CUSTOM TCP 5000
  - HTTP 80
  - HTTPS 443
  - SSH 22
  - CUSTOM TCP 6443
  - CUSTOM TCP 9000
  - CUSTOM TCP 8080


**Step 2: update the Package**


```bash
sudo apt-get update
```

**Step 3: clone the repository**

```bash
git clone https://github.com/didin2003/laravel-react.git
```

**Step 4: Go to frontend folder**

```bash
cd laravel-react
cd react-frontend
```

**Step 5: Install nodejs for frontend**

```bash
sudo apt update
sudo apt install -y nodejs npm
```

**Step 6: Install Dependencies for frontend**

```bash
npm install
```

**Step 7: Go to Backend Folder**

```bash
cd
cd laravel-backend
```

**Step 8: Install PHP and composer for backend**

```bash
sudo apt install composer

sudo apt install php8.2 php8.2-cli php8.2-fpm php8.2-curl php8.2-xml php8.2-mbstring

sudo update-alternatives --set php /usr/bin/php8.2
sudo update-alternatives --set phar /usr/bin/phar8.2
sudo update-alternatives --set phar.phar /usr/bin/phar.phar8.2
sudo update-alternatives --set phpize /usr/bin/phpize8.2
sudo update-alternatives --set php-config /usr/bin/php-config8.2

sudo apt install php8.2-intl

sudo systemctl restart php8.2-fpm 

sudo apt update
sudo apt install php8.2-mysql
```

**Step 9: Install Dependencies for backend**

```bash
composer install --no-interaction --optimize-autoloader
```

**Step 10: Go back to central folder and install jenkins**


```bash
cd
cd laravel-react
```

```bash
sudo apt update
sudo apt install fontconfig openjdk-21-jre
java -version

sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt update
sudo apt install jenkins

sudo systemctl enable jenkins

sudo systemctl start jenkins
```


**Step 11: Install Docker and Sonarqube**


```bash
# Add Docker's official GPG key:
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update

sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y

sudo usermod -aG docker $USER
newgrp docker
sudo chmod 666 /var/run/docker.sock
```

```bash
docker run -d --name sonar -p 9000:9000 sonarqube:latest
```

**Step 12:Create dockerfile for frontend and backend. Push to Github**

```bash
cd laravel-react
cd react-frontend
```

```bash
nano dockerfile
```

```bash
FROM node:20-alpine

WORKDIR /app

# Install bash (optional but helps)
RUN apk add --no-cache bash

COPY package.json package-lock.json ./

# Install dependencies
RUN npm install

COPY . .

# Fix Vite permission issue
RUN chmod -R 777 /app/node_modules/.bin

# Build Vite app (creates dist/)
RUN npm run build

EXPOSE 5000

# Serve build folder on port 5000
CMD ["npm", "run", "preview", "--", "--host", "--port", "5000"]
```

```bash
cd
cd laravel-backend
```

```bash
nano dockerfile
```


```bash
FROM php:8.2-fpm

WORKDIR /var/www

# Install PHP extensions
RUN apt-get update && apt-get install -y \
    git \
    curl \
    zip \
    unzip \
    libpng-dev \
    libjpeg-dev \
    libfreetype6-dev \
    libonig-dev \
    libxml2-dev \
    libzip-dev \
    libssl-dev \
 && docker-php-ext-configure gd --with-freetype --with-jpeg \
 && docker-php-ext-install pdo pdo_mysql mbstring exif pcntl bcmath gd zip \
 && docker-php-ext-install gd \
 && apt-get clean && rm -rf /var/lib/apt/lists/*

# Install Composer
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

# Copy Laravel code
COPY . .

# Install PHP dependencies
RUN composer install --no-interaction --prefer-dist --optimize-autoloader --no-dev

# Connect database
# RUN php artisan migrate:fresh --seed

# Laravel optimizations
RUN php artisan optimize:clear && php artisan config:clear && php artisan route:clear
RUN php artisan key:generate || true


# Permissions
RUN chown -R www-data:www-data /var/www/storage /var/www/bootstrap/cache


EXPOSE 9000

CMD ["php-fpm"]
```


**Step 12: Install nginx and configure**

```bash
sudo apt update
sudo apt install nginx -y
```

```bash
cd /etc/nginx/sites-available
sudo mv default default.org
```

```bash
sudo nano frontend.web
```

```bash
server {
    listen 80;
    server_name -------;

    location / {
        proxy_pass http://127.0.0.1:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

```bash
sudo nano backend.web
```

```bash
server {
    listen 80;
    server_name --------;

    root /var/www/public;

    index index.php;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass 127.0.0.1:9001;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }
}
```


```bash
sudo ln -s /etc/nginx/sites-available/frontend.conf /etc/nginx/sites-enabled/
sudo ln -s /etc/nginx/sites-available/backend.conf /etc/nginx/sites-enabled/
cd ..
cd sites-enabled
sudo rm -rf default
```

```bash
sudo nginx -t
sudo systemctl restart nginx
```

**Step 13: Install necessary plugins on Jenkins**

- Eclipse Temurin installer
- Pipeline: Stage View 
- SonarQube Scanner
- Docker 
- Docker Commons 
- Docker Pipeline Version 
- Docker API
- docker-build-step
- SSh agent
- Git Pipeline for Blue Ocean
- P4
- Gitea
- Git Push 
- Poll SCM 
- SCM Sync Configuration 
- Gradle Repo
- SCM Skip
- SCM to job
- SCM-Manager Version 
- Pipeline SCM API for Blue Ocean Version 
- prometheus metrics

From `Git Pipeline for Blue Ocean` to  `Pipeline SCM API for Blue Ocean Version` are used to automate the pipeline .If developer push the code the jenkins pipeline automatically runs.

Add webhook on github.

**Step 14: Tools configuration in jenkins**

Goto Jenkins dashboard--> Manage Jenkins --> tools 
- add jdk,give name as jdk17 ,install automatically ,add installer, install from adoptium.net, select jdk-17.0.8.1+1 
- add sonarqube scanner--> name= sonar-scaner,insall automatically,
- add docker --> name=docker,install automatically,add installer ,download from docker.com
- apply and save

**Step 15: Create token on Docker**

Goto dockerhub --> goto profile --> Account settings --> Personal access token --> Generate new token --> give any name --> Access permission = read and write.


**Step 16: ADD Credentials on Jenkins**

- On sonarqube -> admininstration-->security--> user--> rightside 3dots--> give any name --> generate token

- On jenkins --> manage jenkins-->credentials-->global--> add credentials--> kind=secret text --> on secret paste the sonarqube token and give any name and description-->give sonar-token and description-->create

- On jenkins --> manage jenkins-->credentials-->global--> add credentials--> kind=secret text --> on secret paste the docker token and give any name and description-->give name as docker and description-->create

- On jenkins --> manage jenkins-->credentials-->global--> add credentials--> kind=username with password--> username= provide your mail id -->password= the APP PASSWORD that you created --> id smtp.

**Step 17: System Configuration in Jenkins**

On jenkins--> manage jenkins--> system

- add sonarqube server -->give name as sonar-server--> on server url= paste the url of sonarqube -->select the authentication --> apply and save .

- Extended email notification --> On SMTP server= smtp.gmail.com --> SMTP port = 465 -->advanced --> enale use SSL --> on credentails = add credentials that we added for gmail

- E-mail Notification --> On SMTP server = smtp.gmail.com --> advanced --> enable use ssl --> smtp port 465--> enable use SMTP authentication --> username= your-email-id --> on password = app password `eg:(drsn anne afrd pcfx)`--> enable test configuration by sending email --> enter our email--> test configuration --> Goto your email you will get an test email from jenkins --> apply and save

**Step 18: Create webhook in sonarqube**

- on jenkins--> manage jenkins--> system--> add sonarqube server -->give name as sonar-server--> on server url= paste the url of sonarqube with sonarqube-webhook eg:**(192.168.20.173:8080/sonarqube-webhook)** -->select the authentication --> apply and save .

**Step 19: Create a docker repository and make it public**

Goto docker repository --> Create repository -->give any repository name --> On visibility make it private --> if you cant make it private means any other repository will be private so make that repository public and make new one private.


**Step 20: create .env file in server for frontend and backend**


```bash
cd /var/www
sudo nano .env.production
```

Add the credentials of frontend

```bash
cd /var/www
sudo nano .env
```

Add the credentias of backend like database name , url, password. etc etc


**Step 28: Configure CI/CD pipeline in jenkins**

Before pasting the pipeline script, do the following changes in the script
1. In the stage 'Tag and Push to DockerHub', give your docker-hub username.
2. In post actions stage in pipeline, make sure to give the email id you have configured in jenkins.
3. Replace the checkout repo and generate the link using Pipeline Syntax
4. while generating the github link will be in private.To get the link add credentials on the link 
5. REplace the ip of docker instance on docker stage and docker image replace the entire think.

```groovy
pipeline {
    agent any
    tools {
        jdk 'jdk17'
        nodejs 'node25'
    }
    environment{
        SCANNER_HOME = tool 'sonar-scanner'
        DOCKER_REGISTRY = 'didin8080'
        IMAGE_FRONT_NAME = "frontend"
        IMAGE_FULL_FRONT_NAME = "didin8080/frontend"
        IMAGE_BACK_NAME = "backend"
        IMAGE_FULL_BACK_NAME = "didin8080/backend"
    }
    stages {
        stage('Clean Workspace') {
            steps {
                cleanWs()
            }
        }
        stage('Checkout from GitHub') {
            steps {
                git branch: 'main', url: 'https://github.com/didin2003/laravel-react.git'
                script {
                    def hash = sh(script: "git rev-parse --short HEAD", returnStdout: true).trim()
                    def timestamp = new Date().format('yyyyMMddHHmmss')
                    env.COMMIT_HASH = hash
                    env.IMAGE_VERSION = "${hash}-${timestamp}"
                    env.ZIP_NAME = sh(script: "date +%F", returnStdout: true).trim()
                    env.ZIP_TIME = sh(script: "TZ=Asia/Kolkata date +%F-%H%M%S", returnStdout: true).trim()
                }
            }
       }
        stage('Sonarqube Analysis') {
            steps {
               withSonarQubeEnv('sonar-server') {
                   sh """
                        $SCANNER_HOME/bin/sonar-scanner \
                        -Dsonar.projectKey=laravel-react \
                        -Dsonar.sources=. \
                        -Dsonar.host.url=http://50.19.128.109:9000 \
                       """
                }
            }
        }
        stage('Code Quality gate') {
            steps {
                waitForQualityGate abortPipeline: false, credentialsId: 'sonar-token' 
            }
        }
        stage('Install Dependencies for frontend ') {
            steps {
                sh """
                    cd react-frontend
                    npm install
                   """
            }
        }
        stage('Trivy Filesystem Scan for frontend') {
            steps {
                script {
                    catchError(buildResult: 'SUCCESS', stageResult: 'UNSTABLE') {
                        def template = fileExists('html.tpl') ? '@html.tpl' : 'table'
                        sh """
                            mkdir -p ${TRIVY_CACHE_DIR}
                            trivy fs --scanners vuln,misconfig --cache-dir ${TRIVY_CACHE_DIR} \
                                --format template --template ${template} -o trivy-fs-report.html . || echo "Trivy FS scan completed with findings"
                        """
                        archiveArtifacts artifacts: 'trivy-fs-report.html'
                        def fsReport = readFile('trivy-fs-report.html')
                        env.FS_SCAN_CRITICAL = fsReport.contains('CRITICAL') ? 'Yes' : 'No'
                        if (env.FS_SCAN_CRITICAL == 'Yes') {
                            error("Critical vulnerabilities found in filesystem scan")
                        }
                    }
                }
            }
        }
        stage('Build docker image for frontend') {
            steps {
                sh """
                    cd react-frontend
                    git pull origin main
                    docker system prune -a -f
                    docker build -t ${IMAGE_FULL_FRONT_NAME}:${IMAGE_VERSION} .
                    docker tag ${IMAGE_FULL_FRONT_NAME}:${IMAGE_VERSION} ${IMAGE_FULL_FRONT_NAME}:latest
                    """
            }
        }
        stage('Push to dockerhub for frontend') {
            steps {
                withDockerRegistry([credentialsId: 'docker', url: 'https://index.docker.io/v1/']) {
                    sh """
                        docker push ${IMAGE_FULL_FRONT_NAME}:${IMAGE_VERSION} || true
                        docker push ${IMAGE_FULL_FRONT_NAME}:latest
                      """
                }
            }
        }
        stage('Install Dependencies for backend') {
            steps {
                sh """
                     cd laravel-backend
                     composer dump-autoload
                     php artisan config:clear
                     php artisan route:clear
                     composer install --no-interaction --optimize-autoloader
                     php artisan package:discover --ansi
                   """
            }
        }
        stage('Trivy Filesystem Scan for backend') {
            steps {
                script {
                    catchError(buildResult: 'SUCCESS', stageResult: 'UNSTABLE') {
                        def template = fileExists('html.tpl') ? '@html.tpl' : 'table'
                        sh """
                            mkdir -p ${TRIVY_CACHE_DIR}
                            trivy fs --scanners vuln,misconfig --cache-dir ${TRIVY_CACHE_DIR} \
                                --format template --template ${template} -o trivy-fs-report.html . || echo "Trivy FS scan completed with findings"
                        """
                        archiveArtifacts artifacts: 'trivy-fs-report.html'
                        def fsReport = readFile('trivy-fs-report.html')
                        env.FS_SCAN_CRITICAL = fsReport.contains('CRITICAL') ? 'Yes' : 'No'
                        if (env.FS_SCAN_CRITICAL == 'Yes') {
                            error("Critical vulnerabilities found in filesystem scan")
                        }
                    }
                }
            }
        }
        stage('Build docker image for backend') {
            steps {
                sh """
                    cd laravel-backend
                    git pull origin main
                    docker system prune -a -f
                    docker build -t ${IMAGE_FULL_BACK_NAME}:${IMAGE_VERSION} .
                    docker tag ${IMAGE_FULL_BACK_NAME}:${IMAGE_VERSION} ${IMAGE_FULL_BACK_NAME}:latest
                    """
            }
        }
        stage('Push to dockerhub for backend') {
            steps {
                withDockerRegistry([credentialsId: 'docker', url: 'https://index.docker.io/v1/']) {
                    sh """
                         docker push ${IMAGE_FULL_BACK_NAME}:${IMAGE_VERSION} || true
                         docker push ${IMAGE_FULL_BACK_NAME}:latest
                       """
                }
            }
        }
        stage('Deploy to docker container') {
            steps {
                sh """
                    docker pull ${IMAGE_FULL_FRONT_NAME}:latest
                    docker stop react-frontend || true
                    docker rm react-frontend || true
                    docker run -d --name react-frontend -v /var/www/.env.production:/var/www/.env.production -p 5000:5000 --restart unless-stopped ${IMAGE_FULL_FRONT_NAME}:latest
                    docker pull ${IMAGE_FULL_BACK_NAME}:latest
                    docker stop laravel-backend || true
                    docker rm laravel-backend || true
                    docker run -d --name laravel-backend  -v /var/www/.env:/var/www/.env -p 9001:9000 --restart unless-stopped ${IMAGE_FULL_BACK_NAME}:latest
                  """
            }
        }
    }
    post {
    always {
        emailext attachLog: true,
            subject: "'${currentBuild.result}'",
            body: """
                <html>
                <body>
                    <div style="background-color: #FFA07A; padding: 10px; margin-bottom: 10px;">
                        <p style="color: white; font-weight: bold;">Project: ${env.JOB_NAME}</p>
                    </div>
                    <div style="background-color: #90EE90; padding: 10px; margin-bottom: 10px;">
                        <p style="color: white; font-weight: bold;">Build Number: ${env.BUILD_NUMBER}</p>
                    </div>
                    <div style="background-color: #87CEEB; padding: 10px; margin-bottom: 10px;">
                        <p style="color: white; font-weight: bold;">URL: ${env.BUILD_URL}</p>
                    </div>
                </body>
                </html>
            """,
            to: 'didinpg8080@gmail.com',
            mimeType: 'text/html',
            attachmentsPattern: 'trivy.txt'
        }
    }
}
```

### Build it

If it get success


Your application is deployed in docker to access it. 

<div align="center">
<img src="img/default-vpc.png" alt="Logo" height="500%" width="100%">
<p align="center"> Home Page </p>
</div>