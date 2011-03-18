
# Usage of guppy monitor


## Using guppy monitor
Any page with GET parameter mem_on

`http://example.com/example.html?mem_on=1`


will start separate thread for memory profiling. So you can easily access this thread with:

`python -c "from guppy import hpy;hpy().monitor()"`

and then you can use interactive console with `int` command


##Example
Start monitor

`kpi@kpivirt:~$ python -c "from guppy import hpy;hpy().monitor()"`

Show available connections

    <Monitor> lc
    CID PID ARGV

open in you browser page: http://192.168.11.2:8000/?mem_on=1 (you really should know what page you should open =)

    <Monitor>
    *** Connection 1 opened ***

List and connect to opened connection

    <Monitor> lc
    CID PID   ARGV
      1 10875 ['manage.py', 'runserver', '0.0.0.0:8000']
    <Monitor> sc 1
    Remote connection 1. To return to Monitor, type <Ctrl-C> or .<RETURN>

view stat and memory heap
```
<Annex> stat
Target overview
------------------------------------
target.sys.executable   = /home/kpi/Devel/env/wargaming/bin/python
target.sys.argv         = ['manage.py', 'runserver', '0.0.0.0:8000']
target.wd               = /home/kpi/Devel/web/community/trunk
target.pid              = 10875
------------------------------------
<Annex> int
Remote interactive console. To return to Annex, type '-'.
>>> hp.heap()
Partition of a set of 150578 objects. Total size = 12129152 bytes.
 Index  Count   %     Size   % Cumulative  % Kind (class / dict of class)
     0  65063  43  4859500  40   4859500  40 str
     1  35197  23  1361724  11   6221224  51 tuple
     2   1529   1   733832   6   6955056  57 dict (no owner)
     3    564   0   667296   6   7622352  63 dict of module
     4   8813   6   599284   5   8221636  68 types.CodeType
     5   9945   7   556920   5   8778556  72 function
     6   1057   1   472992   4   9251548  76 type
     7   3827   3   436152   4   9687700  80 unicode
     8   1057   1   413320   3  10101020  83 dict of type
     9    389   0   191144   2  10292164  85 dict of class
<488 more rows. Type e.g. '_.more' to view.>
```