## Introduction

The CORE makes use of Laravel's Queuing system. To make sure the jobs that get dispatched throughout the application you need to make sure workers are running for the following queues:

- default
- emails

## Local development

It's recommended to run the queue workers manually during development so you can see what's going on under the hood while testing your application. You can do that by running the following commands (in your vagrant vm):

```php artisan queue:work --tries=3```
and
```php artisan queue:work --queue=emails --tries=3```

## Production environment

You want to install *Supervisor* on your production environment. The [Laravel Documentation](https://laravel.com/docs/5.8/queues#supervisor-configuration) contains instructions but here is the TLDR version:

1. ```sudo apt-get install supervisor```
2. ```cd /etc/supervisor/conf.d```
3. ```sudo nano core-worker.conf```
4. 
```
[program:core-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /path/to/app.com/artisan queue:work --tries=3
autostart=true
autorestart=true
user=forge
numprocs=8
redirect_stderr=true
stdout_logfile=/path/to/app.com/worker.log
```
5. ```sudo nano core-email-worker.conf```
6. 
```
[program:core-email-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /path/to/app.com/artisan queue:work --queue=emails --tries=3
autostart=true
autorestart=true
user=forge
numprocs=8
redirect_stderr=true
stdout_logfile=/path/to/app.com/email-worker.log
```
7. ```sudo supervisorctl reread```
8. ```sudo supervisorctl update```
9. ```sudo supervisorctl start core-worker:*```
10. ```sudo supervisorctl start core-email-worker:*```

Now your queue workers will run indefinitely in the background.