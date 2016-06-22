# JHU summer school - laboratory 22/06/2016

## Instructions

* clone the current repository into your working space  
```
$ git clone https://github.com/iondel/JHU2016Labs.git
$ cd JHu2016Labs
```

* choose a machine in the following spreadsheet (choose the one that has empty entry in the column name and write your name/nick there to "take it over") https://goo.gl/0uA8gq and note its IP address

* with your laptop connect with SSH to the machine using this command. The port redirection (-L ...) is important: don't mess it up !
```
$ ssh -L 19999:localhost:19999 -i ws16.pem.txt ec2-user@<machine-ip>
```

* start the Jupyter notebook
```
$ jupyter --port=19999
```

* finally, open your browser and load the given URL
```
http://localhost:19999
```
* you can now start the lab. If you have any question please ask
