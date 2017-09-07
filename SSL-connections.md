Using SSL connections can be achieved by writing each DB engine's specific SSL parameters in the JDBC URL string.

### connections.properties example for PostgreSQL: ###
Check https://www.postgresql.org/docs/current/static/libpq-ssl.html for more information.

`postgresql.jdbc=jdbc:postgresql://<POSTGRESQL SERVER>:<PORT>/<DATABASE>?ssl=true&sslmode=verify-ca&sslrootcert=<LOCAL PATH TO CERTIFICATE>%2Fcertificate.pem`  
* __sslrootcert__ can be omitted if certificate can be found in `~/.postgresql/root.crt` or if the certificate is trusted by the Java keystore (either by being already present or by importing it - check https://jdbc.postgresql.org/documentation/93/ssl-client.html).  
* use `select * from  pg_stat_ssl` to verify if connections are using SSL.