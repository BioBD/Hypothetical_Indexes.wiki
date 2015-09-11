### Hypothetical Indexes in PostgreSQL
Hypothetical indexes are simulated index structures created solely in the database catalog. This type of index has no physical extension and, therefore, cannot be used to answer queries. The main benefit is to provide a means for simulating how query execution plans would change if the hypothetical indexes were actually created in the database. Thus this feature is useful for database tuners and DBAs.
Index selection tools, such as Microsoft’s SQL Server Index Tuning Wizard, make use of hypothetical indexes in the database server to evaluate candidate index configurations.
We have made some server extensions to PostgreSQL 9.3.6 to include the notion of hypothetical indexes in the system. We have introduced three new commands:
create hypothetical index 
drop hypothetical index 
explain hypothetical.

### Installing our solution
Our implementation of hypothetical indexes in PostgreSQL is intrusive. The installation of this version does not lead to additional steps. So you can follow the set of steps reported in the INSTALL file from the root folder of the PostgreSQL source code.

./configure
gmake
su
gmake install
adduser postgres
mkdir /usr/local/pgsql/data
chown postgres /usr/local/pgsql/data
su - postgres
/usr/local/pgsql/bin/initdb -D /usr/local/pgsql/data
/usr/local/pgsql/bin/postgres -D /usr/local/pgsql/data >logfile 2>&1 &
/usr/local/pgsql/bin/createdb test
/usr/local/pgsql/bin/psql test

### How to use
Our implementation of hypothetical indexes extend the commands create index, drop index and explain, so that we get new commands create hypothetical index, drop hypothetical index and explain hypothetical.
In general these commands specified were as follows:

CREATE HYPOTHETICAL index_name ON table_name (<cols>)
DROP HYPOTHETICAL index_name
EXPLAIN HYPOTHETICAL query_to_explain
Below we propose an example of using the above commands.

