In order to make the access log of *seahub* visible through `docker logs` add the following line to the `gunicorn.conf.py`:
```
accesslog = '/proc/1/fd/1'
```