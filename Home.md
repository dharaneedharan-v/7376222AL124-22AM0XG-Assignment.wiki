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
     ```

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

9. **Check Docker Status:**
   - **Bash Command:**
     ```bash
     sudo systemctl status docker
     ```
   - **Screenshot:**
     ![Screenshot from 2024-08-14 20-31-31](https://github.com/user-attachments/assets/a63478be-de44-45ef-bb23-924296bfbe92)

10. **List Running Containers:**
    - **Bash Command:**
      ```bash
      docker ps
      ```
    - **Screenshot:**
      ![image](https://github.com/user-attachments/assets/8cc1238d-5ec5-44d1-99a8-13e44a64ba68)

11. **List All Containers:**
    - **Bash Command:**
      ```bash
      docker ps -a
      ```
    - **Screenshot:**
      ![image](https://github.com/user-attachments/assets/d914bee7-29e9-4a85-83a0-42c52b7320d8)

12. **Start a Container:**
    - **Bash Command:**
      ```bash
      docker start <container_id>
      ```
    - **Screenshot:**
      ![image](https://github.com/user-attachments/assets/fb19c2f7-ee47-4ba0-b097-c1a543ba6083)

13. **Restart a Container:**
    - **Bash Command:**
      ```bash
      docker restart <container_id>
      ```
    - **Screenshot:**
      ![image](https://github.com/user-attachments/assets/b7ebd13e-a6fe-450a-b31c-e1e27b4feb7b)

14. **Stop a Container:**
    - **Bash Command:**
      ```bash
      docker stop <container_id>
      ```
    - **Screenshot:**
      ![image](https://github.com/user-attachments/assets/55278102-6214-45b2-93de-7ab9adb68c05)

15. **Run a Container in Detached Mode:**
    - **Bash Command:**
      ```bash
      docker run -itd nginx
      ```
    - **Screenshot:**
      ![image](https://github.com/user-attachments/assets/dc8a14d2-16ed-4654-b65d-669646c0ed1a)

16. **Run a Container with Port Mapping:**
    - **Bash Command:**
      ```bash
      docker run -itd -p 7777:80 nginx
      ```
    - **Screenshot:**
      ![image](https://github.com/user-attachments/assets/2fcb0c11-8d35-4c1c-a0ef-7f24d645d452)

17. **Remove a Container:**
    - **Bash Command:**
      ```bash
      docker rm <container_id>
      ```
    - **Screenshot:**
      ![image](https://github.com/user-attachments/assets/e8f6b978-0b86-43da-a990-2b86ed3288d6)

18. **Search for Docker Images:**
    - **Bash Command:**
      ```bash
      docker search <image_name>
      ```
    - **Screenshot:**
      ![image](https://github.com/user-attachments/assets/1b744dbc-6fd6-445f-abde-cf733784bbca)

19. **View Nginx Server on Local Browser:**
    - **Screenshot:**
      ![nginx server on local browser](https://github.com/user-attachments/assets/875b765e-df8f-45d7-8579-92497e619a00)

20. **View Flask App on Browser:**
    - **Screenshot:**
      ![Flask App on Browser](https://github.com/user-attachments/assets/1641541e-b56a-4b4a-ad76-dc2ea7df56e8)

21. **Inspect a Container:**
    - **Bash Command:**
      ```bash
      docker inspect <container_id>
      ```
    - **Screenshot:**
      ![image](https://github.com/user-attachments/assets/51a37794-1819-4c08-a142-47eda5a2255b)

22. **Execute a Command in a Running Container:**
    - **Bash Command:**
      ```bash
      docker exec -it <container_id> /bin/bash
      ```
    - **Screenshot:**
      ![image](https://github.com/user-attachments/assets/aeab4cf2-7656-4060-99a1-8677d1332463)

23. **Load Docker Images:**
    - **Bash Command:**
      ```bash
      docker load
      ```
    - **Screenshot:**
      ![image](https://github.com/user-attachments/assets/5bbb5fc4-4b01-4d2d-b11e-706b28db64c4)

24. **Save Docker Images:**
    - **Bash Command:**
      ```bash
      docker save
      ```
    - **Screenshot:**
      ![image](https://github.com/user-attachments/assets/5bbb5fc4-4b01-4d2d-b11e-706b28db64c4)

25. **View Docker Image History:**
    - **Bash Command:**
      ```bash
      docker history <image_name>
      ```
    - **Screenshot:**
      ![image](https://github.com/user-attachments/assets/b044197e-85d0-49b0-9636-cd707612703f)

26. **Prune Docker System:**
    - **Bash Command:**
      ```bash
      docker system prune
      ```
    - **Screenshot:**
      ![image](https://github.com/user-attachments/assets/228c954f-916a-4123-a079-1efd11916ea1)

27. **Kill a Container:**
    - **Bash Command:**
      ```bash
      docker kill <container_id>
      ```
    - **Screenshot:**
      ![image](https://github.com/user-attachments/assets/5d87eb51-db63-4fd5-9832-f687fb1c38e1)

28. **Check Docker Compose Version:**
    - **Bash Command:**
      ```bash
      docker-compose version
      ```
    - **Screenshot:**
      ![image](https://github.com/user-attachments/assets/fe1e4158-617b-4301-93e8-881e5305eef3)

29. **Start Docker Compose Services:**
    - **Bash Command:**
      ```bash
      docker-compose up -d
      ```
    - **Screenshot:**
      ![image](https://github.com/user-attachments/assets/5403e8af-b413-4573-b48b-5993a1bc1f83)

30. **Stop Docker Compose Services:**
    - **Bash Command:**
      ```bash
      docker-compose down
      ```
    - **Screenshot:**
      ![image](https://github.com/user-attachments/assets/f8436777-0e34-4a49-abe4-16cb9daaf7c0)

31. **Restart Docker Compose Services:**
    - **Bash Command:**
      ```bash
      docker-compose restart
      ```
    - **Screenshot:**
      ![image](https://github.com/user-attachments/assets/cdc0bf96-d7b2-4fe2-ac61-f0454fcb6c93)

32. **List Docker Compose Services:**
    - **Bash Command:**
      ```bash
      docker-compose ps
      ```
    - **Screenshot:**
      ![image](https://github.com/user-attachments/assets/e56b8b57-2632-4e44-81b5-799ca8fbff05)

33. **View Docker Compose Logs:**
    - **Bash Command:**
      ```bash
      docker-compose logs
      ```
    - **Screenshot:**
      ![image](https://github.com/user-attachments/assets/10e0d14b-d8a6-4d39-a3e7-f4ae5518f742)
