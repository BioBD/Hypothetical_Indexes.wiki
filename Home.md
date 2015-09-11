### Hypothetical Indexes in PostgreSQL
Hypothetical indexes are simulated index structures created solely in the database catalog. This type of index has no physical extension and, therefore, cannot be used to answer queries. The main benefit is to provide a means for simulating how query execution plans would change if the hypothetical indexes were actually created in the database. Thus this feature is useful for database tuners and DBAs.
Index selection tools, such as Microsoft’s SQL Server Index Tuning Wizard, make use of hypothetical indexes in the database server to evaluate candidate index configurations.
We have made some server extensions to PostgreSQL 9.3.6 to include the notion of hypothetical indexes in the system. We have introduced three new commands:

create hypothetical index <br />
drop hypothetical index <br />
explain hypothetical <br />

### Installing our solution
Our implementation of hypothetical indexes in PostgreSQL is intrusive. The installation of this version does not lead to additional steps. So you can follow the set of steps reported in the INSTALL file from the root folder of the PostgreSQL source code.

./configure <br />
gmake <br />
su <br />
gmake install <br />
adduser postgres <br />
mkdir /usr/local/pgsql/data <br />
chown postgres /usr/local/pgsql/data <br />
su - postgres <br />
/usr/local/pgsql/bin/initdb -D /usr/local/pgsql/data <br />
/usr/local/pgsql/bin/postgres -D /usr/local/pgsql/data >logfile 2>&1 & <br />
/usr/local/pgsql/bin/createdb test <br />
/usr/local/pgsql/bin/psql test <br />

### How to use
Our implementation of hypothetical indexes extend the commands create index, drop index and explain, so that we get new commands create hypothetical index, drop hypothetical index and explain hypothetical.
In general these commands specified were as follows:

CREATE HYPOTHETICAL index_name ON table_name (<cols>) <br />
DROP HYPOTHETICAL index_name <br />
EXPLAIN HYPOTHETICAL query_to_explain <br />

Below we propose an example of using the above commands.

### Example

With the help of the contrib pgbench of PostgreSQL we generated 1000000 tuples in pgbench_accounts table with the next command:<br />

./pgbench -d -h localhost -p 5432 -U postgres -i -s 10 --foreign-keys
 
Then we begin create a hypothetical index using the syntax proposed (CREATE HYPOTHETICAL INDEX hi_name ON table (<cols>)). The figure 1 show the SQL query related with create hypothetical index and its results, it bring to us the idea that the creation of this type of index goes well.

[Figure 1: Create hypothetical query example](https://drive.google.com/file/d/0B6vZTWLtidHWWDFOX01sWFNqRm8/view?usp=sharing)

With this query executed, the DBA could create a new index entry in the pg_class, pg_attributes and pg_index catalog tables with information about the hypothetical index, without a physical structure. This will help him to test if the creation of one index brings to DBMS some improvements to decide and create the real index.	
After the hypothetical index has been created, we tested the explain statement to check if the hypothetical index were well-functioning. To do this, we take the query SELECT aid, bid, abalance, filler FROM pgbench_accounts WHERE bid=23 and test two queries, the first using the EXPLAIN HYPOTHETICAL <query> statement and the second with EXPLAIN <query> statement. The figure 2 shows the query plan resulted in the first test, having an index scan in table pgbench_accounts, because the query selectivity causes index scan is less expensive that a full scan on the heap structure of the table, and the second test in figure 3 shows that if we don’t use the HYPOTHETICAL keyword in the explain statement Postgresql’ optimizer ignore the hypothetical index in the query plan. 

[Figure 2: Explain hypothetical example](https://drive.google.com/file/d/0B6vZTWLtidHWZEdMV3JIZm5SZ0k/view?usp=sharing)

[Figure 3: Explain example](https://drive.google.com/file/d/0B6vZTWLtidHWMVFRY3Y3anBwSEE/view?usp=sharing)

The query SELECT aid, bid, abalance, filler FROM pgbench_accounts is more general that the last one, taking in accounts the query selectivity. In that case, the result of apply the Explain statement with hypothetical and without it, see figure 4 and 5, give us a query plan using a sequence scan on table pgbench_accounts.

[Figure 4: Explain hypothetical example](https://drive.google.com/file/d/0B6vZTWLtidHWN1pPMnNqQzRXczg/view?usp=sharing)

[Figure 5: Explain example](https://drive.google.com/file/d/0B6vZTWLtidHWRkpqekdXM09SSzA/view?usp=sharing)

The figure 6 shows the result of apply EXPLAIN HYPOTHETICAL using a more complex query. Here, we can see how the optimizer use and index scan on table pgbench_accounts using the hypothetical index hi_pgbench_accounts_bid and a sequence scan on table pgbench_branches.

[Figure 6: Example with sub-query](https://drive.google.com/file/d/0B6vZTWLtidHWVjdPMng4UGt0OUE/view?usp=sharing)

Finally could drop the hypothetical index (DROP HYPOTHETICAL INDEX hi_name) as in figure 7.

[Figure 7: Drop a hypothetical index](https://drive.google.com/file/d/0B6vZTWLtidHWUFdWRVlwdGFtVjA/view?usp=sharing)

The mechanisms presented above must help the DBAs to answer questions such as; the creation of an index can benefit the performance of a query; in an easy way without create that index. 