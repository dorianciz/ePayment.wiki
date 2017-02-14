To start developing, you need to have installed [npm](https://www.npmjs.com/) and [bower](https://bower.io/).

#### 1) Install node modules
Navigate to path */travelsafe* and run:
```
npm install
```

#### 2) Install bower components
Navigate to path */travelsafe/src/main/webapp* and run:
```
bower install
```

#### 3) Set your database and email params
-Navigate to path */travelsafe/src/main/resources/application.properties* and set your database and email params
-Run MySql and create 'your_schema_name' schema

#### 4) Start developing
-Run TravelsaveApplication.java and app will be available at: https://localhost:8090/
