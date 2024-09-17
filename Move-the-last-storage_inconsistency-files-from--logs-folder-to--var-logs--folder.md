You will need to move the last storage_inconsistency files from /logs folder to /var/logs/ folder.

```
cd codabench
cp -r logs/* var/logs
```
More information [here](https://github.com/codalab/codabench/pull/1575)