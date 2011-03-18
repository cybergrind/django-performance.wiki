#Using KCachegrind for visualisation of hotspot

## Requirement

[[http://kcachegrind.sourceforge.net/html/Home.html KCachegrind]]

Script for convertation: hotshot2calltree
Python profiler package (if you using linux)


## Details
KCachegrind helps visualize data from hotshot profiler, you can easily find time-consumers that you maybe want to optimise or cache =) Great tool if you don't know what do with hotshot raw-output

Go to page that you want to profile with "prof" and "out" parameters

`http://example.com/example.html?prof=1&out=my_profile`

than you can convert to cachegrind format

`kpi@kpivirt:~$ hotshot2calltree /tmp/my_profile > ~/my_profile.calltree`

than view data that you get

`kpi@kpivirt:~$  KCachegrind ~/my_profile.calltree`