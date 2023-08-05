Welcome to the Nodebackend wiki!
npm init

npm install express mongoose cors body-parser jsonwebtoken bcrypt dotenv nodemon --save--dev
dotnev,cookie-parser

nodemon run app.js <br/> nodemon run index.js

mongod

TaskList project

http://localhost:4300/Tasks  -- GetAll <br/>
http://localhost:4300/Tasks  -- post  -- model -- TaskType TaskDescription <br/>
http://localhost:4300/Tasks/id  -- Get <br/>
http://localhost:4300/Tasks/id  -- Put <br/>

/encrypt password
      const salt = await bcrypt.genSalt(10); <br/><br/>
http://localhost:4300/user/login <br/>
{
    "email" : "test4@test.com",
    "password" : "Test4"
}
<br/>
http://localhost:4300/user/register <br/>
{
    "userName" : "Test4",
    "email" : "test4@test.com",
    "password" : "Test4",
    "isActive" : true
}
//uploads

