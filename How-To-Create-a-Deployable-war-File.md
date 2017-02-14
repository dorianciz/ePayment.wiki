#### 1) Switch from Developer Mode to Production Mode
- In */travelsafe/pom.xml* include commented dependency 'spring-boot-starter-tomcat'

#### 2) Run script that creates .war file 
- In */travelsafe* double click build-war.bat file - That's it, war file will be in */travelsafe/target*.


     - Note 1
     
     'build-war.bat' does following:

            1.install node modules

            2.install bower conponents

            3.run gulp task that create new version of 'webapp' folder

            4.run mvn task for building war file (spring boot task)
            
     - Note 2
     
     When running created war, you will need to import your own data into database (Risks, TypeOfRisk, Price, Regions)
