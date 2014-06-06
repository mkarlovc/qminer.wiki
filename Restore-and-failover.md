Example of failover using a journal of new items and automatic hourly backup.

### Infinite loop which stops on successful exit.

In case of return code 100, backup process is initiated and QMiner is restarted. In any other case, the restore process is initiated and after success QMiner is restarted.

```bash
export QMINER_HOME=~/Projects/code/QMiner/build/
export PATH=~/Projects/code/QMiner/build/:$PATH

# we iterate until we have a clean exit
RETURN=100

while [ $RETURN -ne 0 ]
do
  # start QMiner
  qm start
  
  # read and check return code
  RETURN=$?
  if [ $RETURN -eq 0 ]; then
    # Clean exit, we'll stop
    echo "Exit"
  elif [ $RETURN -eq 100 ]; then
    # Exit to perform backup and then start back
    echo "Backup started"
    # remove old backup
    rm -f ./restore/db/*
    # copy over latest database
    cp ./db/* ./restore/db/
    # time-stamp and archive existing database
    tar cvf ./restore/archive/$(date "+%Y%m%d_%H%M%s")_db.tar ./db/*
    # time-stamp and archive existing journals
    tar cvf ./restore/archive/$(date "+%Y%m%d_%H%M%s")_journal.tar ./sandbox/app/journal/*
    # remove old journals
    rm -f ./sandbox/app/journal/*
    # success
    echo "Backup completed"
  else
    # We had a crash, initiate restore procedure
    echo "Failover started"
    # copy over restore database
    rm -f ./db/*
    cp ./restore/db/* ./db/
    # remove lock
    rm ./lock
    # load failover journals
    qm start -restore -noserver
    # success
    echo "Failover completed"
  fi
done
```

### Backup trigger

The following bash script regularly (each hour) tells QMiner to stop with return code 100, which in the above infinite loop initiates backup procedure:

```bash
# in development, point to development build of qminer
export QMINER_HOME=~/Projects/code/QMiner/build/
export PATH=~/Projects/code/QMiner/build/:$PATH

while :
do
    echo Initiating backup process at $(date)

    # stop QMiner with code 100
    qm stop -return=100

    echo Sleeping for 60 minutes
    sleep 60m
done
```

### Stoping the QMiner instance

The following bash script tells QMiner to stop with return code 0, which stops the above loop:

```bash
export QMINER_HOME=~/Projects/code/QMiner/build/
export PATH=~/Projects/code/QMiner/build/:$PATH

qm stop
```

### Restore JavaScript code

QMiner keeps a journal of all additions since the last successful backup:

```JavaScript
var journal = function(name) {
	// this is where we log stuff
	var fout = fs.openAppend("./sandbox/app/journal/" + name + ".log");

	var _obj = {};
	_obj.log = function (obj) {
		fout.writeLine(JSON.stringify(obj));
	}
	return _obj;
}
```

In case of crash, the journal the following function executes given callback on each object in the log:

``` JavaScript
// restore from the journal, given callback to restore
var restore = function(name, callback) {
	var fnm = "./sandbox/app/journal/" + name + ".log";
	if (fs.exists(fnm)) {
		var fin = fs.openRead(fnm);
		while (!fin.eof) {
			var line = fin.getNextLn();
			try {
				var obj = JSON.parse(line);
				callback(obj);
			} catch (err) {
				console.say("Error restoring line '" + line + "'");
				console.say("  " + err);
			}
		}
	}
}
```

In case of restore, QMiner is started with `-restore` command-line argument. This is check and acted upon in the following code, which calls function `addArticle` for each object from the journal:
```JavaScript
if (process.isArg("-restore")) {
	// restore from journal
	restore("article", addArticle);
}
```
