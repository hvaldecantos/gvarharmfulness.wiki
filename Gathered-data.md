## Script execution 2016-01-27

The script `data_collector.rb` was executed on 2016-01-27 with the following configuration files:

config/projects_to_analyze.config

    cpio src
    dia app
    gedit gedit
    grep src
    gtk+ gtk
    gzip .
    make .
    screen src
    sed sed
    wget src

config/env.yml 

    database:
      PREFIX_DB_NAME: z
    results:
      GVAR_NUMBER_SELECTED: 400

The total time consumed for all projects was 00 04:25:55 (Days hh:mm:ss). We collected 1365 global variables were 565 of them were related to one or more bug-fixes.

       project branch   dir  age commits  bfs gvars bfs_rel_gvar gvars_rel_bf   gvars_bf_count gvars_removed
    1     cpio master   src 4215     150   52   105           15           22               26             0
    2      dia master   app 6916    1532 1238    63           43           21               58             0
    3    gedit master gedit 6482    3160 1095   159          150           92              423             1
    4     grep master   src 6274     843  244    58           40           28               98             0
    5     gtk+ master   gtk 6616   23530 7770   236           93          131              264             2
    6     gzip master     . 8346     141   28   150           20           62              115             0
    7     make master     . 9677    1469  342   126          111           80              290             0
    8   screen master   src 3670     757  197   333           71           67              169             0
    9      sed master   sed 4091     126   51    20           10           14               23             0
    10    wget master   src 5863    2018  496   115           97           48              163             0

### Headers description

* **project:** project name, it is the name of the directory where the project is cloned.
* **branch:** the branch name analysed.
* **dir:** the name of the directory within the project directory that we take into consideration.
* **age:** the age of the project in days, this is from the first to the last commit considered.
* **commits:** the amount of commits. The whole project may have more commits, we are taken into consideration a branch, a directory (sometime is the root directory of the project), and only files ending in `*.h` or `*.c`
* **bfs:** the amount of bug-fixes found in the commit history of the project.
* **gvars:** the amount of global variables found in the commit history of the project.
* **bfs_rel_gvar:** the amount of bug-fixes related to global variables, this is the number of commits where the word fix|issue|bug|bugfix was found in the commit message and in the commit patch was at least one global variable.
* **gvars_rel_bf:** the amount of global variables related to bug-fixes. From the detected global variables, this number represent how many of them were involved in one or more bug-fix.
* **gvars_bf_count:** the amount of bug-fixes commit where at least one global variable was found in the patch commit.
* **gvars_removed:** global variables that were removed (or renamed) from the project in a bug-fix commit.

### Result files

These are to result files:

|File name|Description|
|--- |--- |
| prefix_data_gvar.csv | This file contains the general results for all projects as shown above in the table|
| prefix_projectname_gvar_def.csv | This file contains all the global variables definitions, i.e. the global variable name, file name, line number, SHA1, and bugcount|
| prefix_projectname_gvar_bugs.txt | This file contains all the commit messages and commit patches for each global variable that were syntactically involved in a bugfix commit. Patches might be repeated because two global variables might be involved in a same bugfix commit|
| prefix_projectname_gvar_selected.csv | This file contains the global variable name, file name, line number, commit SHA1, and amount of bugfixes the variable was involved|

[Download result files 20160127](https://www.dropbox.com/s/jnthdhpohb2ey1a/gvar-results.20160127.tar.gz?dl=0).
***
[Download result files 20160207](https://www.dropbox.com/s/x69z1owht6jmq8y/gvar-results.20160207.tar.gz?dl=0).
***
[Download result files 20160212](https://www.dropbox.com/s/7h8tcqapm6zzevn/gvar-results.20160212.tar.gz?dl=0).
***
[Download result files 20160216](https://www.dropbox.com/s/bmo673thtmsuq6q/gvar-results.20160216.tar.gz?dl=0).
***
[Download result files 20160228](https://www.dropbox.com/s/cqraqmy9h88ao98/gvar-results.20160228.tar.gz?dl=0).

       project branch   dir  age commits  bfs gvars bfs_rel_gvar gvars_rel_bf   gvars_bf_count gvars_removed
    1     cpio master   src 4215     146   48   104           14           23               26             4
    2      dia master   app 6916    1373  495    63           46           24               63             5
    3    gedit master gedit 6482    2084  537   173           63           77              225            24
    4     grep master   src 6274     710  204    61           46           31              107             7
    5     gtk+ master   gtk 6616   20224 4851   377          802          123              987            26
    6     gzip master     . 8323     119   28   147           18           38               84             2
    7     make master     . 9677    1386  335   185          158          123              522            11
    8   screen master   src 3670     729  194   340           73           70              171             2
    9      sed master   sed 4091     126   42    20           10           14               23             0
    10    wget master   src 5863    1900  476    82           98           33              142            10

***
[Download result files 20160305](https://www.dropbox.com/s/ui0dmy0kad5hk58/gvar-results.20160305.tar.gz?dl=0).

             project branch   dir  age commits bfs gvars bfs_rel_gvar gvars_rel_bf gvars_bf_count gvars_removed
    1           cpio master   src 4215     146  48   104           14           23             26             4
    2            dia master   app 6916    1373 495    63           46           24             63             5
    3          gedit master gedit 6482    2084 537   173           63           77            225            24
    4 gnome-calendar master   src 1407    1152 281     7            1            1              1             1
    5           grep master   src 6274     710 204    61           46           31            107             7
    6           gzip master     . 8323     119  28   147           18           38             84             2
    7           make master     . 9677    1386 335   185          158          123            522            11
    8         screen master   src 3670     729 194   340           73           70            171             2
    9            sed master   sed 4091     126  42    20           10           14             23             0
    10          wget master   src 5863    1900 476    82           98           33            142            10

Note: gtk+ project has been removed and gnome-calendar has been added.