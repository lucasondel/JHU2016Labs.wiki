# JHU summer school - laboratory 22/06/2016

## Instructions

* download the file https://raw.githubusercontent.com/iondel/JHU2016Labs/master/ws16.pem.txt and change its access policy
```
$ wget https://raw.githubusercontent.com/iondel/JHU2016Labs/master/ws16.pem.txt
$ chmod 600 ws16.pem.txt
```

* choose a machine in the following spreadsheet (choose the one that has empty entry in the column name and write your name/nick there to "take it over") https://goo.gl/0uA8gq and note its IP address

* with your laptop connect with SSH to the machine using this command. The port redirection (-L ...) is important: don't mess it up !
```
$ ssh -L 19999:localhost:19999 -i ws16.pem.txt ec2-user@<machine-ip>
```

* In the remote session download the laboratory files:  
```
ec2-user$ wget https://github.com/iondel/JHU2016Labs/archive/master.zip 
ec2-user$ unzip master.zip
ec2-user$ cd JHU2016Labs-master
```

* start the Jupyter notebook
```
ec2-user$ jupyter notebook --port=19999
```
* finally, open your browser and load the page: http://localhost:19999
* In the browser click on the file IntroductionToBayesianInference.ipynb. If you have any question please ask.
