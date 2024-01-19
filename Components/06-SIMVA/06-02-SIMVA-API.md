## 06.02. SIMVA API 

The SIMVA API is a REST API in OpenAPI format that can be found documented at https://github.com/e-ucm/simva/blob/master/api.yaml.

SIMVA API is accessible to comunicate at https://simva-api.external.test/ using RestFox or Postman.

Those API call are for admin and default login : 
![Screenshot](img/06-SIMVA-API-admin-login.png?raw=true "SIMVA API Admin/Login")

Those API call are for student access: 
![Screenshot](img/06-SIMVA-API-student.png?raw=true "SIMVA API Student")

Those API call are for teacher access: 
![Screenshot](img/06-SIMVA-API-teacher.png?raw=true "SIMVA API Teacher")

A validation of input parameters with express-body-schema from the schemas from api.yaml is used via a script accessible at https://github.com/e-ucm/simva/blob/master/src/lib/utils/validator.js

The mongoose model is excluded via :
```
x-swagger-mongoose:
    exclude-schema: true
```