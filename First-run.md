Environment requirements
========================

  * Ubuntu 14.04
  * `memcached` 1.4.14-0ubuntu9
  * `python` 2.7.6+
  * `mariadb-server` 10.0.19+maria-1~trusty
  * latest `pip` via `wget https://bootstrap.pypa.io/get-pip.py && python get-pip.py`
  * latest `nginx`

Install Pytt requirements
==========================
`pip install -r requirements.txt`

To install mysql connector you may need to execute `pip install --allow-external mysql-connector-python mysql-connector-python`

Configure DB
============
* Set `binlog_format = MIXED` in `/etc/mysql/my.cnf`
* restart `mysqld`
* `mysql -u root -pROOT_PASS < conf/db_adjustments/create_tt_database_and_user.sql`

Configure app
=============
Set your config properties in current directory in `config.properties` contents
  *  `[SSU]` section:
      * `ssu_user`
      * `ssu_password`
      * `ssu_url`
  * `[DB]` section:
     * `user`
     * `password`
     * `host`
	  * `port`

Migrate DB
==========
`python manage.py migrate`

Configure tables
=================
`mysql -u YOUR_PYTT_USER -pYOUR_PYTT_PASS pytt < conf/db_adjustments/mariadb_adjustments.sql`

Making Django server available for everyone
=======================
In your `pytt/settings.py`:
  * Set `DEBUG` to False
  * Set `Allowed hosts` to a tuple (or list) of your IP and hostname like `(1.2.3.4, api.ssutt.org)`

Run gunicorn
============
Choose count of workers depending on available RAM. In average, you need about 150 - 200 MB per worker and some memory for overhead. 4-5 workers is ideal for 1 GB instance.

`gunicorn -w 5 --bind 0.0.0.0:8000 --error-logfile guni.log pytt.wsgi:application`

Configure nginx
=================
* Copy `nginx.conf` from `conf` directory to `/etc/nginx`
* Restart nginx


You are good to go