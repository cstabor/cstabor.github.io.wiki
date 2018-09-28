# 可能原因

1. php-cgi 进程数不够
2. php 执行时间太长
3. php-cgi 进程死掉

# nginx

nginx.conf

	fastcgi_read_timeout 300;

eg

	location ~ \.php$ {
		include /etc/nginx/fastcgi_params;
                fastcgi_pass  unix:/var/run/php5-fpm.sock;
		fastcgi_read_timeout 300;
	}

也可设置为所有站点生效

	http {
		...
		fastcgi_read_timeout 300;
		...
	}

增加缓冲区大小

	client head buffer
	fastcgi buffer size

# php-fpm

www.conf

	request_terminate_timeout = 300

# php

php.ini

	max_execution_time = 300