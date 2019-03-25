Less invasive version of connection pooler proposed by Dimitri Fontaine:

> The main idea I want to pursue is the following:
>
>   - only solve the “idle connection” problem, nothing else, making idle connection basically free
>   - implement a layer in between a connection and a session, managing a “client backend” pool
>   - use the ability to give a socket to another process, as you did, so that the pool is not a proxy
>   - allow re-using of a backend for a new session only when it is safe to do so
>


Unfortunately, we have not found a way to support SSL connections with socket redirection.
So I have implemented solution with traditional proxy approach. 
If client changes session context (creates temporary tables, set GUC values, prepare statements,...) then its backend becomes "tainted"
and is not more participate in pooling. It is now dedicated to this backend. But it still receives data through proxy.
Once this client is disconnected, tainted backend is terminated.

Built-in proxy accepts connection on special port (by default 6543).
If you connect to standard port, then normal Postgres backends will be launched and there is no difference with vanilla Postgres .
And if you connect to proxy port, then connection is redirected to one of proxy workers which then perform scheduling of all sessions, assigned to it.
There is currently on migration of sessions between proxies. There are three policies of assigning session to proxy:
random, round-robin and load-balancing.


The main differences with pgbouncer&K are that:
1. It is embedded and requires no extra steps for installation and configurations.
2. It is not single threaded (no bottleneck)
3. It supports all clients (if client needs session semantic, then it will be implicitly given dedicated backend)


Some performance results (pgbench -S -n):

Proxy configuration is the following:
    <table
      border="1">
      <tbody>
        <tr>
          <td valign="top">Connections<br>
          </td>
          <td valign="top">Proxy<br>
          </td>
          <td valign="top">Proxy/SSL<br>
          </td>
          <td valign="top">Direct<br>
          </td>
          <td valign="top">Direct/SSL<br>
          </td>
        </tr>
        <tr>
          <td valign="top">1<br>
          </td>
          <td valign="top" align="right">13752<br>
          </td>
          <td valign="top" align="right">12396<br>
          </td>
          <td valign="top" align="right">17443<br>
          </td>
          <td valign="top" align="right">15762<br>
          </td>
        </tr>
        <tr>
          <td valign="top">10<br>
          </td>
          <td valign="top" align="right">53415<br>
          </td>
          <td valign="top" align="right">59615<br>
          </td>
          <td valign="top" align="right">68334<br>
          </td>
          <td valign="top" align="right">85885<br>
          </td>
        </tr>
        <tr>
          <td valign="top">1000<br>
          </td>
          <td valign="top" align="right">60152<br>
          </td>
          <td valign="top" align="right">20445<br>
          </td>
          <td valign="top" align="right">60003<br>
          </td>
          <td valign="top" align="right">24047<br>
          </td>
        </tr>
      </tbody>
    </table>

<pre>
session_pool_size = 4
connection_proxies = 2

postgres=# select * from pg_pooler_state();
 pid  | n_clients | n_ssl_clients | n_pools | n_backends | n_dedicated_backends | tx_bytes | rx_bytes | n_transactions
------+-----------+---------------+---------+------------+----------------------+----------+----------+----------------
 1310 |         1 |             0 |       1 |          4 |                    0 | 10324739 |  9834981 |         156388
 1311 |         0 |             0 |       1 |          4 |                    0 | 10430566 |  9936634 |         158007
(2 rows)

This implementation contains much less changes to Postgres core (it is more like invoking pgbouncer as Postgres worker).
The main things I have added are:
1. Mechanism for sending socket to a process (needed to redirect connection to proxy)
2. Support of edge pooling mode for epoll (needed to multiplex reads and writes)
3. Library libpqconn for establishing libpq connection from core
</pre>

Proxy version of built-in connection pool is in [conn_proxy](https://github.com/postgrespro/postgresql.builtin_pool/tree/conn_proxy)conn_proxy branch in the following GIT repository:
    https://github.com/postgrespro/postgresql.builtin_pool.git


