## This intervention is needed when upgrading from a version equal or lower than [v1.11.0](https://github.com/codalab/codabench/releases/tag/v1.11.0)

You will need to move the last storage_inconsistency files from /logs folder to /var/logs/ folder.

```
cd codabench
cp -r logs/* var/logs
```
More information [here](https://github.com/codalab/codabench/pull/1575)