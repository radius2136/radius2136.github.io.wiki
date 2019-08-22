yum install numactl libaio* -y
groupadd mysql
useradd -g mysql -s /sbin/nologin -d /data/mysql mysql

tar -xf mysql-5.7.20-linux-glibc2.12-x86_64.tar.gz -C /usr/local
cd /usr/local
ln -s  mysql-5.7.20-linux-glibc2.12-x86_64  mysql

mkdir -p /data/mysql/mysql3308/{data,logs,tmp,var}
chown -R mysql:mysql /data/mysql/mysql3308/

#初始化实例
cd /usr/local/mysql
./bin/mysqld --defaults-file=/etc/my.cnf --user=mysql --initialize-insecure    #root密码默认为空

cp /etc/my.cnf  /data/mysql/mysql3308/

#启动和关闭mysql实例：
echo PATH=$PATH:/usr/local/mysql/bin >>/etc/profile
source /etc/profile

mysqld --defaults-file=/data/mysql/mysql3308/my.cnf --user=mysql &
mysqladmin -S /data/mysql/mysql3308/var/mysql.sock shutdown

#root无密码登录
mysql -S /data/mysql/mysql3308/var/mysql.sock

配置实例模板：

cat /etc/my.cnf配置实例：
[client]
port            = 3306
socket          = /data/mysql/mysql3306/tmp/mysql.sock
default-character-set = utf8mb4

[mysql]
prompt="\\u@\\h [\\d]>" 
no-auto-rehash
default-character-set = utf8mb4

[mysqld_multi]
mysqld = /usr/local/mysql/bin/mysqld_safe
mysqladmin = /usr/local/mysql/bin/mysqladmin

[mysqld]
#misc
user = mysql
basedir = /usr/local/mysql
datadir = /data/mysql/mysql3306/data
port = 3306
socket = /data/mysql/mysql3306/var/mysql.sock
event_scheduler = 0
sql_mode = STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION

tmpdir = /data/mysql/mysql3306/tmp
#timeout
interactive_timeout = 300
wait_timeout = 300
max_allowed_packet = 128M

#character set
character-set-server = utf8mb4
collation-server=utf8mb4_unicode_ci
init_connect='SET NAMES utf8mb4'

character-set-client-handshake = FALSE

open_files_limit = 65535
max_connections = 500
max_connect_errors = 100000
#lower_case_table_names =1
#logs
log-output=file
slow_query_log = 1
slow_query_log_file = slow.log
log-error = error.log
log_warnings = 2
pid-file = mysql.pid
long_query_time = 1
#log-slow-admin-statements = 1
#log-queries-not-using-indexes = 1
log-slow-slave-statements = 1

#binlog
#binlog_format = STATEMENT
binlog_format = row
server-id = 23306
log-bin = /data/mysql/mysql3306/logs/mysql-bin
binlog_cache_size = 4M
max_binlog_size = 256M
max_binlog_cache_size = 1M
sync_binlog = 0
expire_logs_days = 10
#procedure 
log_bin_trust_function_creators=1

#
gtid_mode=ON
enforce-gtid-consistency
log-slave-updates=ON


#relay log
skip_slave_start = 1
max_relay_log_size = 128M
relay_log_purge = 1
relay_log_recovery = 1
relay-log=relay-bin
relay-log-index=relay-bin.index
log_slave_updates
#slave-skip-errors=1032,1053,1062
#skip-grant-tables

#buffers & cache
table_open_cache = 2048
table_definition_cache = 2048
table_open_cache = 2048
max_heap_table_size = 96M
sort_buffer_size = 128K
join_buffer_size = 128K
thread_cache_size = 200
query_cache_size = 0
query_cache_type = 0
query_cache_limit = 256K
query_cache_min_res_unit = 512
thread_stack = 192K
tmp_table_size = 96M
key_buffer_size = 8M
read_buffer_size = 2M
read_rnd_buffer_size = 16M
bulk_insert_buffer_size = 32M

#myisam
myisam_sort_buffer_size = 128M
myisam_max_sort_file_size = 10G
myisam_repair_threads = 1

#innodb
innodb_buffer_pool_size = 100M
innodb_buffer_pool_instances = 1
innodb_data_file_path = ibdata1:100M:autoextend
innodb_flush_log_at_trx_commit = 2
innodb_log_buffer_size = 8M
innodb_log_file_size = 100M
innodb_log_files_in_group = 3
innodb_max_dirty_pages_pct = 50
innodb_file_per_table = 1
innodb_rollback_on_timeout
innodb_status_file = 1
innodb_io_capacity = 2000
transaction_isolation = READ-COMMITTED
innodb_flush_method = O_DIRECT