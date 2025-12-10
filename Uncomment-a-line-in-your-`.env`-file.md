# The wiki has moved ! 
# This wiki is no longer maintained. Please go to the new link for an updated wiki : [https://docs.codabench.org](https://docs.codabench.org)


## This intervention is needed when upgrading from a version equal or lower than [v1.8.0](https://github.com/codalab/codabench/releases/tag/v1.8.0)


After the Caddy upgrade, you will need to uncomment a line in your `.env` file:
```
TLS_EMAIL = "your@email.com"
```
More information [here](https://github.com/codalab/codabench/pull/1424)