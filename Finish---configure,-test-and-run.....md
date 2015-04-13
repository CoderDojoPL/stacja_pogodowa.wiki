For the last we need to make some little changes.

* copy files (over scp) to system to /opt directory to work with our hardware:
    `root@coderdojo-galileo:/opt# ls -l`

    `razem 164`

    -rwxrwxr-x 1 root root   5059 kwi  7 20:46 01_create_rrd.sh

    -rw-r--r-- 1 root root   1856 kwi 12 18:53 all_test.py

    -rw-rw-r-- 1 root root   5023 kwi 12 18:53 coderdojo_library.py

    -rw-rw-r-- 1 root root   1226 kwi  9 19:45 rrd_update.py

    -rw-r--r-- 1 root root 129888 kwi 13 17:20 weather_station.rrd

`
* run 01_create_rrd.sh to make weather_station.rrd file - database
* run python all_test.py to test if everything works:
`root@coderdojo-galileo:/opt# python all_test.py 
index: 1
Temperature : 23.24 *C (Celcius degrees)
UVIndex : 82.51 mW/m2
Humidity: 33.6 %
Pressure : 150.0 hPa
Rain intensity: -0.39 %
----------------------------------------------------
index: 2
Temperature : 23.24 *C (Celcius degrees)
UVIndex : 82.51 mW/m2
Humidity: 33.4 %
Pressure : 150.0 hPa
Rain intensity: -0.19 %
----------------------------------------------------
`
* edit /etc/crontab file to make rrd_update process working on every 5 minutes
`*/5 * * * * root    python /opt/rrd_update.py >/dev/null 2>/dev/null`

* edit rrd_update.py and change POST data to authorize to OpenWeather.org

* reboot system and then check if datas are stored into database
