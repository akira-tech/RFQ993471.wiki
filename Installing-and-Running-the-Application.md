#### As a github clone
  This approach requires meteor installed on your system. You can do it by running

    ```sh
    curl https://install.meteor.com | /bin/sh
    ```

  After installing meteor please run
  
  ```sh
  git clone https://github.com/akira-tech/RFQ993471.git

  cd RFQ993471
  
  meteor --production run --port 5000
  ```

##### As an iOS app
  This only works on a mac and requires the repository to be cloned as described above:
  
  ```sh
  meteor install-sdk ios
  
  meteor add-platform ios
  
  meteor run ios
  
  This will run the application in the emulator. If you wnat to run it on a physical device please run
  
  ```sh
  meteor run ios-device
  ```
  
  and deploy the app from XCode

##### As an Android App
  This requires the repository to be cloned as described above
  Run the following commands:
  
  ```sh
  meteor install-sdk android
  
  meteor add-platform android
  
  meteor run android
  ```
  
  This will run the application in the emulator. If you wnat to run it on a physical device please run
  
  ```sh
  meteor run android-device
  ```

#### As a docker container
  You need to first follow the [Docker installation instructions](https://docs.docker.com/installation/). Then you can run the following command:

  ```sh
  docker run -d -p 5000:3000 akiratech/rfq993471
  ```

  In 2-3 minutes the application will become available at http://localhost:5000

  You can also get shell access to the container as

  ```sh
  sudo docker exec -i -t CONTAINER_ID bash
  ```

  (using docker attach is not too helpful here)
