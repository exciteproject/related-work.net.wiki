# Goals

* [A] Update the related-work.net database with arXiv data from 2016.

* [B] Automate the backend processing pipeline so that:
     - new datasets can be integrated easilty
     - new extraction/matching algorithms can be integrated/tested
     - alternative UIs/databases can be added easily (e.g. quality control UI)

## TODOs 2016-12-05

0. Get access to excite-compute / checkout the this repo

1. Startup the reference extraction Celery pipeline:

```
cd ~/related-work.net/DataImport 
export PYTHONPATH=./tools

# worker
celery -A capp worker --concurrency=4

# flower UI
flower -A capp

# schedule tasks
python capp.py
```

2. Debug all issues that you run into ;)
   - We use python3 (now). Some porting might still be necessary.
   - I recommend using a python virtualenv. 
   - Install requirements.txt
   - Aftwer a while some workers crashed the last time I tried this.

3. Get yourself familiar with Celery. Understand what's going on in `capp.py`.

4. Complete the import of the Reference dataset to Postgres

5. Get the citation matching step runnning. This is not ported to Celery/Postgres/python3 yet.

6. Get the creation of the Neo4J database going.