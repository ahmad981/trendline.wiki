# Trendline
                   
**Trendline Setup:**

Install  followings:     
1. Node
1. Mysql
     


2. install dependencies from packages using the following commands
`npm install`
3. Create database in mysql trendline
4. Create database trend_test for testing purpose
5. Install nodemon globally by npm using following commands:
    `npm install -g nodemon`
6. Coding Style:
    1. airbnb
    a. > tslint configuration file is included in project (.tslintrc & .prettierrc).
7. Logging:
    `Devlogger is used`
8. Validation
    `Joi is used`
9. Apis endpoints:
    `Postman collection is attached`.


Status codes used:
1. 200: successful (POST/PUT/DELETE/GET)
2. 404 endpoint does not exist
3. 400 bad request (e.g trying to delete with wrong id or content with thtat id does not exist)
4. 422 validation Error
5. 401 Unautohorized (not loged in)
6. 403 forbidden (loged in but not has right permission or invlaid user role)
7. 500 some thing went wrong. (internal server error)

# Response Structure:
**Successful:**
Successful Response body has status code of 200 and contain following structure:
`{`
    `message: string`
    `data: any`
`}`

**Failed:**
Failed Request response has different status codes on different scenarios and body contain message only.

**Super Admin Credentials**
> Super admin is seeded automatically with the following credentials

Super Admin Credentials:

`Email: shahkhalidsuperadmin@gmail.com`
`Password:  123456`


**Postman collection**: 
https://www.getpostman.com/collections/f8dbbde9eb5a0a55d523 
