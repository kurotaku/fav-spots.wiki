
### Lets encrypt
[Let's Encrypt で Nginx にSSLを設定する - Qiita](https://qiita.com/HeRo/items/f9eb8d8a08d4d5b63ee9)


### Unicorn をインストール
`/home/rails/fav-spots/Gemfile`
```
gem 'unicorn'
```

```shell
bundle install
```


### Unicornの設定
`/home/rails/fav-spots/config/unicorn.rb`

```ruby
worker_processes Integer(ENV["WEB_CONCURRENCY"] || 3)
timeout 15
preload_app true

listen '/home/rails/fav-spots/tmp/sockets/unicorn.sock'
pid    '/home/rails/fav-spots/tmp/pids/unicorn.pid'

before_fork do |server, worker|
  Signal.trap 'TERM' do
    puts 'Unicorn master intercepting TERM and sending myself QUIT instead'
    Process.kill 'QUIT', Process.pid
  end

  defined?(ActiveRecord::Base) and
    ActiveRecord::Base.connection.disconnect!
end

after_fork do |server, worker|
  Signal.trap 'TERM' do
    puts 'Unicorn worker intercepting TERM and doing nothing. Wait for master to send QUIT'
  end

  defined?(ActiveRecord::Base) and
    ActiveRecord::Base.establish_connection
end

stderr_path File.expand_path('log/unicorn_error.log', ENV['RAILS_ROOT'])
stdout_path File.expand_path('log/unicorn.log', ENV['RAILS_ROOT'])
```


### Unicornを起動
起動
```shell
bundle exec unicorn_rails -c /home/rails/fav-spots/config/unicorn.rb -E production -D
```

確認
```shell
ps aux | grep unicorn
```

停止
```shell
kill -9 $(pgrep -f unicorn)
```

nginxを再起動
```shell
systemctl restart nginx
```


### Firewallの設定を変更
```
# 許可されている通信を確認
firewall-cmd --list-all | grep services

# https通信を有効にする
firewall-cmd --permanent --add-service=https --zone=public

# 再起動
firewall-cmd --reload
```


### nginxの設定変更
```nginx
upstream unicorn {
    server unix:/home/rails/fav-spots/tmp/sockets/unicorn.sock;
}

server {
    listen 80;
    server_name fav-spots.work;
    rewrite ^(.*) https://fav-spots.work$1 permanent;
}

server {
    listen 443 ssl;
    server_name fav-spots.work;
    root /home/rails/fav-spots/public;

    ssl_certificate /etc/letsencrypt/live/fav-spots.work/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/fav-spots.work/privkey.pem;

    location / {
        try_files $uri/index.html $uri @unicorn;
    }

    error_page 404 /404.html;
    error_page 500 502 503 504 /500.html;

    location @unicorn {
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Host $http_host;
        proxy_redirect off;
        proxy_pass http://unicorn;
    }
}
```
