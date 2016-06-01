```
[program:celeryd]
command=celery worker -A tasks -l info

stdout_logfile=/var/log/celery/worker.log
stderr_logfile=/var/log/celery/worker_err.log

autostart=true
autorestart=true
startsecs=10
stopwaitsecs=600

```

```
[program:redisd]
command=redis-server

stdout_logfile=/var/log/redis/redis.log
stderr_logfile=/var/log/redis/redis_err.log

autostart=true
autorestart=true
startsecs=10
stopwaitsecs=600
```