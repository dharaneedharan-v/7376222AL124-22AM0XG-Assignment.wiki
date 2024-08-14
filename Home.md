# 7376222AL124-22AM0XG-Assignment Wiki

### Account Creation on GitHub, Docker, and LinkedIn

**For Windows:**
- Download Docker Desktop.
- Set the environment accordingly.
**For Linux:**
- Install Docker Engine by following these steps:
  1. **Update the package index:**
     ```bash
     sudo apt-get update
     ```
  2. **Install the required packages:**
     ```bash
     sudo apt-get install \
         ca-certificates \
         curl \
         gnupg \
         lsb-release
     ```
  3. **Add Docker’s official GPG key:**
     ```bash
     sudo mkdir -p /etc/apt/keyrings
     curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
     ```
  4. **Set up the Docker repository:**
     ```bash
     echo \
       "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
       $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
     ```
  5. **Install Docker Engine:**
     ```bash
     sudo apt-get update
     sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
     ```
  6. **Verify that Docker Engine is installed correctly by running the `hello-world` image:**
     ```bash
     sudo docker run hello-world

### Docker CLI Commands

1. **Check Docker Version:**
   - **Bash Command:** 
     ```bash
     docker version
     ```
   - **Description:** Displays the version information of both the Docker client and server.
   - **Screenshot:**
     ![Screenshot from 2024-08-13 09-10-44](https://github.com/user-attachments/assets/f5078782-823e-4a91-afdd-255caadb8efc)

2. **Check Docker Compose Version:**
   - **Bash Command:**
     ```bash
     docker-compose version
     ```
   - **Description:** Displays the version information of Docker Compose.
   - **Screenshot:**
     ![image](https://github.com/user-attachments/assets/742402d3-6de9-40e3-9565-ed5340a61b99)

3. **Get Docker Information:**
   - **Bash Command:**
     ```bash
     docker info
     ```
   - **Description:** Provides detailed information about the Docker installation, including containers, images, and plugins.
   - **Screenshot:**
     ![image](https://github.com/user-attachments/assets/c1aa5dd4-6fd9-4f6e-acf0-f8aa2285b556)

4. **Log in to Docker:**
   - **Bash Command:**
     ```bash
     docker login
     ```
   - **Description:** Logs you into your Docker account from the command line.
   - **Screenshot:**
     ![image](https://github.com/user-attachments/assets/89a41e70-3e19-464a-98ca-3851f7064da5)

5. **Verify Docker Login:**
   - **Bash Command:** 
     ```bash
     docker login
     ```
   - **Description:** Re-checks your login status in Docker.
   - **Screenshot:**
     ![Screenshot from 2024-08-13 09-34-29](https://github.com/user-attachments/assets/e607aaef-66c9-4a95-900c-1ff47e22bda1)

6. **Log out from Docker:**
   - **Bash Command:**
     ```bash
     docker logout
     ```
   - **Description:** Logs you out of your Docker account from the command line.
   - **Screenshot:**
     ![image](https://github.com/user-attachments/assets/4cd7b67a-17c9-4d14-83b9-923af2bf8e14)

7. **Pull Docker Images:**
   - **Bash Command:**
     ```bash
     docker pull <image_name>
     ```
   - **Description:** Downloads Docker images from Docker Hub to your local machine.
   - **Screenshot:**
     ![image](https://github.com/user-attachments/assets/7d6a8141-584f-42f1-89d0-0f9010ff59e5)

8. **List Docker Images:**
   - **Bash Command:**
     ```bash
     docker images
     ```
   - **Description:** Displays all Docker images that are available locally on your machine.
   - **Screenshot:**
     ![image](https://github.com/user-attachments/assets/666f744a-c9a2-4179-b168-c2db5207450d)


Check Docker Status
sudo systemctl status docker
![Screenshot from 2024-08-14 20-31-31](https://github.com/user-attachments/assets/a63478be-de44-45ef-bb23-924296bfbe92)

docker ps

![image](https://github.com/user-attachments/assets/8cc1238d-5ec5-44d1-99a8-13e44a64ba68)

docker ps -a

![image](https://github.com/user-attachments/assets/d914bee7-29e9-4a85-83a0-42c52b7320d8)
docker start

docker restart 


