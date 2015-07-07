## The following describe the steps needed to install and run the application and unit tests in various environments. *(Where a specific sequence of steps is required, there is an explicit note about this. For example, the GitHub clone is needed for some environments.)*

# Installing/running the application as a GitHub clone
This approach requires meteor installed on your system:
```sh
curl https://install.meteor.com | /bin/sh
```
After installing meteor execute the following commands:
```sh
git clone https://github.com/akira-tech/RFQ993471.git
cd RFQ993471
meteor --production run --port 5000
```

# Installing/running the application as an iOS app
This only works on a Mac and requires the repository to be cloned as described above under *"Installing/running the application as a GitHub clone"*.
After cloning the repo run the following commands:
```sh
meteor install-sdk ios
meteor add-platform ios
meteor run ios
```
The steps above will run the application in the emulator. If you want to run the application on a physical device execute the following commands in shell:
```sh
meteor run ios-device
```  
and deploy the app from XCode

# Installing/running the application as an Android App
This requires the repository to be cloned as described above under *"Installing/running the application as a GitHub clone"*.
Execute the following commands:
```sh
meteor install-sdk android
meteor add-platform android
meteor run android
```
The steps above will run the application in the emulator. If you want to run the application on a physical device execute the following commands in shell:  
```sh
meteor run android-device
```

# Installing/running the application as a docker container
First follow the [Docker installation instructions](https://docs.docker.com/installation/). Then you can run the application with the following command:
```sh
docker run -d -p 5000:3000 akiratech/rfq993471
```
In approximately 2-3 minutes, the application will become available at the URL: http://localhost:5000
You can also get shell access to the container with
```sh
sudo docker exec -i -t CONTAINER_ID bash
```
*(Note that using docker attach is not very helpful here.)*

# Unit tests
To run unit tests on the application, first follow the instructions above under *"Installing/running the application as a GitHub clone"*, before executing the steps below.
We used Jasmine for unit testing. [Npm, node.js](https://nodejs.org/download/), underscore and fs are required to execute the tests:
```sh
npm install -g underscore fs
cd tests
jasmine
```