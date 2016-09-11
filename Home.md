**warming_up_1** includes several web-related tasks for warming up.

## Task List

### **Server-side (Basic)**
Using Java8 + play framework (latest)
- [ ] **Task 1**: Create a RESTful API
* Register / search / edit / delete goods
- [ ] **Task 2**: Create login / logout function using OAuth
* Screen creation
* OAuth is facebook / twitter / Github
- [ ] **Task 3**: Add token authentication function to the API of **Task 1**
* Use the token obtained by OAuth in **Task 2**
- [ ] **Task 4**: Regular job execution
* Get data (daily) from external API (facebook / twitter / Github) and save to DB
* Display the aggregate result in a management screen

### **Front-end**
For people who have finished the **Task 1 (Basic)**
- [ ] **Task 1**: Create a touchable screen using the API of **Task 1 (Basic)**
* Node.js(npm) / ES2015 / Babel / (webpack | browserify) / React
* package.json, webpack.config.babel.js are prepared

### **Infrastructure**
For people who have finished both **Server-side** and **Front-end** tasks
- [ ] **Task 1**: Deploy the server-side / front-end apps on AWS
* With only one EC2
- [ ] **Task 2**: Divide the server for each role on the AWS + Build a redundant configuration
* EC2 / RDS / S3 / CloudFront
- [ ] **Task 3**: Auto-deploy from the CI server
* Jenkins or CircleCI / Capistrano or Fabric
- [ ] **Task 4**: Set up your own domain and SSL certificate
* Route53 / ACM / CloudFront / ELB
