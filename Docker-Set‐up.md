# Preamble

## Objective

Install and initialize Docker and the course image.

## Duration
**Estimate:** 0.5 h; **Actual:** 1.5 h; **Date Start:** 2026-01-08; **Date End:** 2026-01-08

# Procedure

This section details the exact procedures used to download, set-up, and test the Docker Desktop application and the BCB420 course image. The section is presented in the form of instructions intended for a new user to do the same.

## 1. Initial Docker Setup

### 1.1 Install Docker Desktop App

Prior to installation, quit any tools that might call the Docker application in the background. This includes applications such as Visual Studio Code, terminals, or agent apps.

To install the Docker Desktop application, navigate to [Docker Docs](https://docs.docker.com/desktop/setup/install/mac-install/) which provides both instruction manuals and links for installation. 

<img width="570" height="348" alt="Screenshot 2026-01-08 at 4 30 11 PM" src="https://github.com/user-attachments/assets/ef43e16a-693c-428a-ae8c-8a5028a60ae2" />

The installer for `Mac with Apple silicon` was downloaded per the following system details:

```
MacBook Pro: Apple M1 Pro Chip, Sequoia 15.7.2 macOS
```

Installation included downloading `Docker.dmg` and drag-and-dropping the Docker application into the Applications folder. Application size was approximately 2.23 GB and took 30 seconds to install once placed in the Applications folder.

### 1.2 Initialize Docker

To continue set-up, navigate to the Applications folder and run the newly installed Docker Desktop application. If prompted to verify intention to open an application downloaded from the Internet, enter `Open`.

Upon opening, the application will prompt the user to agree to the `Docker Subscription Service Agreement`. Enter `Accept` to continue with initialization. The next page will prompt the user to complete installation by selecting to use either the recommended or advanced settings. Select `Use recommended settings (requires password)` and enter `Finish`. If prompted by `osascript` to grant privilege to the Docker application to apply configurations, enter your system password and enter `OK`.

Upon finalization, the system will prompt the user to allow the Docker application to find devices on local networks. Enter `Allow`.

### 1.3 Create a Docker Account

After initialization of the Docker application has concluded, the user will be greeted with a welcome page and prompted to create either a Work or Personal account. Create a work account using the GitHub option by clicking the GitHub icon. This will automatically open and navigate to your system's default web-browser. If you are already logged into your GitHub account, your credentials will automatically be entered and you may safely navigate back to the Desktop application. If you are not logged in, follow the GitHub login page instructions to enter your username, password, and two-factor authentication as prompted.

Once an account has been created, the application will automatically display the Docker Desktop homepage as depicted below:

<img width="570" height="404" alt="Screenshot 2026-01-08 at 4 29 24 PM" src="https://github.com/user-attachments/assets/d99e00af-4ff1-4cdc-85bc-b9f5e34bbee0" />

### 1.4 Verify Docker Installation using Terminal

To verify the Docker Desktop application has been successfully installed, open a new instance of Terminal. Run the following prompt:

```
docker version
```

If the application was installed correctly, the system will output the Docker version information:

<img width="429" height="395" alt="Screenshot 2026-01-08 at 4 35 38 PM" src="https://github.com/user-attachments/assets/163bdffc-5a55-4cc3-99ce-cd4c463fa7d0" />

Next, run the following prompt to further verify installation by running the `hello-world` example image provided by the Docker application:

```
docker run hello-world
```

If successful, Terminal will output the following:

<img width="565" height="315" alt="Screenshot 2026-01-08 at 4 39 02 PM" src="https://github.com/user-attachments/assets/0328d354-d1d2-4da2-8dae-395d732ac46b" />

Navigate to the Docker desktop application. The homepage will now display the `hello-world` image:

<img width="833" height="102" alt="Screenshot 2026-01-08 at 4 40 03 PM" src="https://github.com/user-attachments/assets/a624c532-05aa-4f40-943c-41434b726b2f" />

To terminate the image session, click the `Delete container` icon and enter `Delete forever` when prompted for confirmation. The Docker application homepage will now return to its original state.

## 2. Course Image Initialization 

### 2.1 Pull Course Image

To pull the course image, open a Terminal instance and run the following prompt to download the appropriate build for the system details provided above:

```
docker pull risserlin/bcb420-base-image:winter2026-arm64
```

Once prompted, the Terminal instance will output downloading progress until installation completes. If successful, the Terminal will output the following:

<img width="706" height="462" alt="Screenshot 2026-01-08 at 4 53 52 PM" src="https://github.com/user-attachments/assets/24d5ca02-f77a-485b-8e97-13675d1b5b3c" />

### 2.2 Create a Container using the Course Image

To launch a container using the course image, open a terminal instance and run the following prompt. Observe that that the last line specifies the image, the `-e` parameter specifies an environment variable, the `-v` parameter specifies the volumes to map the container to, and the `-p` parameter specifies the host to map the container port to. Note that one must change `changeit` in the following prompt to their desired password.

```
docker run -e PASSWORD=changeit \
       -v "$(pwd)":/home/rstudio/projects \
       -p 8787:8787 \ 
       risserlin/bcb420-base-image:winter2026-arm64
```
Upon running the prompt, the system will prompt the user to both share their home directory with a container and allow the Docker application to access data from other appls. Select `OK` and `Allow` respectively.

Once the container is successfully created and launched, the Docker Desktop application homepage will display the follow:

<img width="846" height="91" alt="Screenshot 2026-01-08 at 5 09 48 PM" src="https://github.com/user-attachments/assets/404f5baa-f7b2-436f-ad7e-1d0eb2cd3dd1" />

### 2.3 Access the Container

As a host was specified for port forwarding, the container can be accessed locally using a web-browser. To access the RStudio server, open a web-browser and navigate to `http://localhost:8787/`. The locally-hosted page will prompt the user to sign in to RStudio. Sign in with the username `rstudio` and the password used in the prompt which created and ran the container above. Users may optionally opt to stay signed in when the browser closes by selecting the option.

Upon successfully signing into the RStudio server, the user now has access to an instance of RStudio from which the work in.

<img width="1138" height="695" alt="Screenshot 2026-01-08 at 5 18 59 PM" src="https://github.com/user-attachments/assets/3a05ce48-37c1-40b7-ba49-da3292a63390" />

# Results

- Docker Desktop application is successfully installed and set-up
- BCB420 course image is successfully installed and set-up
- Used command-line prompts and the application window to interact with the Docker application
- Created and ran a container using the course image with volumes mapping and port forwarding
- Hosted an instance of RStudio locally using the container and accessed via web-browser

# Conclusions & Outlook

- I don't like Docker it seems complicated but I must so I will do so
- Process seems more convoluted than using virtual environments in Python
- I will use the Docker application for all development in this course

# Cross References
- https://docs.docker.com/desktop/setup/install/mac-install/