# Introduction

Vert.x SQL Client can connect to the database server using a connection URL string or a data object, there is dedicated connection URL parser for each implemenation of the SQL Client.

There're some limits currently
* it would not be good to expose the connection string in the SPI factory but with different implemenation formats internally
* we have to maintain the parser individually while the code structure is mostly the same. 
* user can connect with connection URL string but still has to to specify a `PoolOptions` data object if he wants to tune the pool options
* many network options(timeout, retry, security) in Vert.x core are not supported


Current status:

## Postgres

It uses the **libpq** format `postgresql://[user[:password]@][netloc][:port][,...][/dbname][?param1=value1&...]` in the [official site](https://www.postgresql.org/docs/11/libpq-connect.html#LIBPQ-CONNSTRING)

Parameters supported:
* port
* host
* hostaddr
* user
* password
* dbname
* sslmode
* application_name
* fallback_application_name
* search_path

## MySQL

It uses the format `[scheme://][user[:[password]]@]host[:port][/schema][?attribute1=value1&attribute2=value2...` in the [official site](https://dev.mysql.com/doc/refman/8.0/en/connecting-using-uri-or-key-value-pairs.html#connecting-using-uri)

the connection URL is defined in the server part therefore it is not related to any specific client, note the MySQL format is also a bit different from the Postgres format, and that's why we don't share a common parser.

Parameters supported:
* port
* host
* socket
* user
* password
* schema
* useaffectedrows

## DB2

It uses the **JDBC** format in the [official site](https://www.ibm.com/support/knowledgecenter/SSEPGG_9.7.0/com.ibm.db2.luw.apdv.java.doc/src/tpc/imjcc_r0052342.html) but makes some modifications in the scheme designator.

an example URL is like this `db2://user:secret@localhost/dbname?param1=foo&param2=bar`

Parameters supported:
* user
* password
* host
* port
* socket
* database

## SQL Server

The SQL Server does not provide a connection URL format, but there is one in the [JDBC implementation](https://docs.microsoft.com/en-us/sql/connect/jdbc/building-the-connection-url?view=sql-server-ver15).

The connection URL string is not supported yet but there is ongoing effort in https://github.com/eclipse-vertx/vertx-sql-client/pull/859 and it tries to use a custom format.

# Goals

* standarize the parameters in the URL
* include pool options in the connection URL parameters?
* Provide a unified connection URL format?

# Non Goals