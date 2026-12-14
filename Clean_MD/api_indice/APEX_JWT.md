# APEX_JWT — subprogramas (APEX 24.2)
Fonte: https://docs.oracle.com/en/database/oracle/apex/24.2/aeapi/APEX_JWT.html

## APEX_JWT
This package provides APIs to work with JSON Web Tokens (JWT). JWTs can be used to pass a number of signed claims between client and server. Token values are URL-safe strings that consist of 3 parts, separated by '.'. The header part identifies the algorithm used for the signature part. The payload part contains the claims to make.

- t_token Record
- ENCODE Function
- DECODE Function
- VALIDATE Procedure
