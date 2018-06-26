Our project is composed of two parts: React client and Java server. To run our code locally, you will need to add 2 packages to the Java project: [okhttp-3.10.0](https://mvnrepository.com/artifact/com.squareup.okhttp3/okhttp/3.10.0), [json-20180130](https://mvnrepository.com/artifact/org.json/json/20180130) to the project. You can download the packages by clicking the link above. You also have to add the following dependencies to pom.xml file.



    <dependency>
        <groupId>com.squareup.okhttp3</groupId>
        <artifactId>okhttp</artifactId>
        <version>3.10.0</version>
    </dependency>
    
    <dependency>
        <groupId>org.json</groupId>
        <artifactId>json</artifactId>
        <version>20180130</version>
    </dependency>
    
    <dependency>
        <groupId>com.fasterxml.jackson.core</groupId>
        <artifactId>jackson-databind</artifactId>
        <version>2.9.5</version>
    </dependency>



If running the server locally, you will have to change const SERVER from heroku client url to localhost:8080 in "src/constants/index.js" file. On the other hand, if running client side locally, you will have to change @CrossOrigin annotation from heroku server url to localhost:3000 in every "XXXService.java" file under directory "src/main/java/server/services".

To register as a restaurateur, you will have to claim a restaurant by phone number in the following format: 16175239026 first. Otherwise, the register button is disabled.