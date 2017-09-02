## DockerHub Image (Easiest)

1. At the terminal (on a system with docker installed) 

  ```docker pull serpicoproject/serpico```

2. Run the first time setup script:

  ```
  docker run -it serpicoproject/serpico /bin/bash -l
  ruby scripts/first_time.rb
  ```
3. Start Serpico
  
  ```
  ruby serpico.rb
  ```

## Roll your own Docker Image
Skip to the bottom for easy cut and paste. 

1. Install Docker
   
  On Ubuntu
  
  ``` apt-get install -y docker.io ```

2. Create the Serpico Docker Image Directory
  
  ``` 
  mkdir SerpicoDockerImage
  cd SerpicoDockerImage
  ```

3. Download the Dockerfile from Gist

  ```
  curl -o Dockerfile https://gist.githubusercontent.com/BuffaloWill/c475a823c81b869a45848358c62e5624/raw/2373348c427f7f77e86cd2b1c644083a7fbc6d7d/gistfile1.txt
  ```

4. Build the Image

  ```
  docker build -t serpico_local .
  ```

5. Run
 
  ```
  docker run -it serpico_local /bin/bash -l
  ```

6. Start Serpico

  If you didn't note the administrator password during the build you will want to change the admin pass first:

  ``` ruby scripts/manager_users.rb -u administrator -p MYPASSWORD ```

  Start Serpico

  ```
  ruby serpico.rb
  ```

### TLDR: Copy+Paste Build Your Own 
```
apt-get install -y docker.io
mkdir SerpicoDockerImage
cd SerpicoDockerImage
curl -o Dockerfile https://gist.githubusercontent.com/BuffaloWill/c475a823c81b869a45848358c62e5624/raw/2373348c427f7f77e86cd2b1c644083a7fbc6d7d/gistfile1.txt
docker build -t serpico_local .
docker run -it serpico_local /bin/bash -l
ruby serpico.rb
```