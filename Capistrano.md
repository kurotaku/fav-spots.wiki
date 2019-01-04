# Capistrano
下記はリポジトリにcapistranoのgemや設定が追加されていない前提の作業。
https://github.com/kurotaku/fav-spots　にはすでにリポジトリに設定が追加されているので、手元で

1. `git pull`等でリポジトリを手元にコピー
2. `bundle install` 
3. `config/deploy/production.rb`  の設定追加

だけで、 capistranoのデプロイができるようになるはず。


## Capistrano をインストール
Gemfileを編集
```ruby
group :development do
	...
  gem 'capistrano'
  gem 'capistrano-bundler'
  gem 'capistrano-rails'
  gem 'capistrano-rbenv'
  gem 'capistrano3-unicorn'
end
```

```shell
bundle install
```

## Capistranoを設定
Capfile
```ruby
# Load DSL and set up stages
require "capistrano/setup"

# Include default deployment tasks
require "capistrano/deploy"

# Load the SCM plugin appropriate to your project:
#
# require "capistrano/scm/hg"
# install_plugin Capistrano::SCM::Hg
# or
# require "capistrano/scm/svn"
# install_plugin Capistrano::SCM::Svn
# or
require "capistrano/scm/git"
install_plugin Capistrano::SCM::Git

# Include tasks from other gems included in your Gemfile
#
# For documentation on these, see for example:
#
#   https://github.com/capistrano/rvm
#   https://github.com/capistrano/rbenv
#   https://github.com/capistrano/chruby
#   https://github.com/capistrano/bundler
#   https://github.com/capistrano/rails
#   https://github.com/capistrano/passenger
#
# require "capistrano/rvm"
require "capistrano/rbenv"
# require "capistrano/chruby"
require "capistrano/bundler"
require "capistrano/rails/assets"
require "capistrano/rails/migrations"
require "capistrano3/unicorn"

# Load custom tasks from `lib/capistrano/tasks` if you have any defined
Dir.glob("lib/capistrano/tasks/*.rake").each { |r| import r }

```

config/deploy.rb
```ruby
# config valid for current version and patch releases of Capistrano
lock '~> 3.11.0'

set :application, 'fav-spots'
set :repo_url, 'https://github.com/kurotaku/fav-spots.git'

# Default branch is :master
# ask :branch, `git rev-parse --abbrev-ref HEAD`.chomp

# Default deploy_to directory is /var/www/my_app_name
set :deploy_to, '/home/rails/fav-spots'

# Default value for :format is :airbrussh.
# set :format, :airbrussh

# You can configure the Airbrussh format using :format_options.
# These are the defaults.
# set :format_options, command_output: true, log_file: "log/capistrano.log", color: :auto, truncate: :auto

# Default value for :pty is false
# set :pty, true

# Default value for :linked_files is []
append :linked_files, '.env'

# Default value for linked_dirs is []
append :linked_dirs, 'log', 'tmp/pids', 'tmp/cache', 'tmp/sockets'

# Default value for default_env is {}
# set :default_env, { path: "/opt/ruby/bin:$PATH" }

# Default value for local_user is ENV['USER']
# set :local_user, -> { `git config user.name`.chomp }

# Default value for keep_releases is 5
# set :keep_releases, 5

# Uncomment the following to require manually verifying the host key before first deploy.
# set :ssh_options, verify_host_key: :secure

set :unicorn_config_path, 'config/unicorn.rb'

after 'deploy:publishing', 'deploy:restart'
namespace :deploy do
  task :restart do
    invoke 'unicorn:restart'
  end
end

```

config/deploy/production.rb
※接続情報が含まれているので、このファイルはgitで管理せず、手動でローカルに追加する
```ruby
server '118.27.33.30', user: 'root', roles: %w{app db web}

set :rbenv_path, '/usr/local/src/rbenv'
set :rbenv_ruby, '2.5.1'

set :ssh_options, {
  port: 5963,
  forward_agent: false,
  auth_methods: %w(password),
  password: 'rMeZFA5R68V6!'
}

```

```.gitignore
/config/deploy/*
```

## unicornの設定を修正
config/unicorn.rb　（前回のファイルからパスのみ変更）
```ruby
worker_processes Integer(ENV["WEB_CONCURRENCY"] || 3)
timeout 15
preload_app true

listen File.expand_path('../../tmp/sockets/unicorn.sock', __FILE__)
pid    File.expand_path('../../tmp/pids/unicorn.pid', __FILE__)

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

stderr_path File.expand_path('../../log/unicorn_error.log', __FILE__)
stdout_path File.expand_path('../../log/unicorn.log', __FILE__)

```

## サーバ側の準備
nginxを止める
```shell
systemctl stop nginx
```

railsを止める
```shell
kill -9 $(pgrep -f unicorn)
```

既存のファイルを移動
```shell
cd /home/rails
mv fav-spots _fav-spots
```

.env をコピー
```shell
mkdir -p fav-spots/shared
cp _fav-spots/.env fav-spots/shared
```

Nginxの設定変更 (前回のファイルからパスを変更しただけ)
```nginx
upstream unicorn {
    server unix:/home/rails/fav-spots/current/tmp/sockets/unicorn.sock;
}

server {
    listen 80;
    server_name fav-spots.work;
    rewrite ^(.*) https://fav-spots.work$1 permanent;
}

server {
    listen 443 ssl;
    server_name fav-spots.work;
    root /home/rails/fav-spots/current/public;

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


## デプロイ
上記の準備を行うと、手元からデプロイができるようになる。
下記コマンドでデプロイを実行

デプロイ
```shell
bundle exec cap production deploy
```

一つ前のバージョンに戻す
```shell
bundle exec cap production deploy:rollback
```

手元からunicorn(railsサーバ)の操作も可能
```shell
# 起動
bundle exec cap production unicorn:start

# 停止
bundle exec cap production unicorn:stop
```


## nginxの再起動
デプロイが完了したらnginxを再起動しておく（初回のみ）
```shell
systemctl start nginx
```
