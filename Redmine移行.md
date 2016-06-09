#   Redmine2.6～3.2.2移行

##  イメージ作成作業
1.  ベースイメージ取得

        docker pull redmine:3.2.2-passenger
    
    サービス定義

        - hostname: db
          memory: 4g
          image: mariadb
          exec_command: ' '
          exec_uid: 0
          env:
            - MYSQL_ROOT_PASSWORD=password
          exec_dir: /
          sharedir: /APL/share
          priv_mapdirs:
            - /var/lib/mysql(755)

        - hostname: redmine
          memory: 4g
          image: redmine:3.2.2-passenger
          exec_command: '/usr/local/bin/ruby /usr/local/bundle/bin/passenger start'
          exec_uid: 0
          env:
            - HOME=/root
            - 'HTTP_PROXY=http://uid:pwd@172.19.246.129:88/'
            - 'HTTPS_PROXY=http://uid:pwd@172.19.246.129:88/'
            - 'http_proxy=http://uid:pwd@172.19.246.129:88/'
            - 'https_proxy=http://uid:pwd@172.19.246.129:88/'
            - CURL_CA_BUNDLE=/etc/rootca.crt
          mapping_ports:
            - { from: 3000, to: 3000 }
          exec_dir: /usr/src/redmine
          sharedir: /APL/share
          priv_mapdirs:
            - /usr/src/redmine/files(755)
          run_opts: -v /etc/rootca.crt:/etc/rootca.crt --link db
    
2.  Docker内操作
    1.  必要ツールのインストール。
            
            apt-get install aptitude
            aptitude install mariadb-client
            aptitude install vim
            aptitude install subversion
            aptitude install netstat-nat
            aptitude install net-tools
            aptitude install zip unzip
            aptitude install cron
            aptitude install rsyslog
            
    2.  `/usr/src/redmine/config/configuration.yml`の更新。
    
            # Outgoing emails configuration (see examples above)
            email_delivery:
              delivery_method: :smtp
              smtp_settings:
                address: 172.21.0.17
                port: 25
    
    3.  `/usr/src/redmine/config/database.yml`の更新。
    
            production:
              adapter: mysql2
              database: redminedb
              host: db
              username: red
              password: mine
              encoding: utf8
    
    4.  `already_read`プラグイン更新。
            
            cd /usr/src/redmine/plugins
            git clone https://github.com/ameya86/redmine_already_read.git
        
3.  イメージ保存
    
        docker commit redmine img-redmine:3.2.2
        docker save img-redmine:3.2.2 | gzip > img-redmine_3.2.2.gz
        
##  本番に転送してからの作業

1.  イメージロード
    
        gzip -d < img-redmine_3.2.2.gz | docker load
2.  サービスファイル定義

        - hostname: redmine
          memory: 4g
          image: img-redmine:3.2.2
          exec_command: 'bash -l'
          exec_uid: 0
          env:
            - HOME=/root
          mapping_ports:
            - { from: 8090, to: 3000 }
          exec_dir: /usr/src/redmine
          sharedir: /APL/share
          priv_mapdirs:
            - /usr/src/redmine/files(755)

3.  サービス起動

        docker kill redmine && docker rm redmine
        /root/workspace/docker-tools/refresh-containers.py
        
4.  DBマイグレーション実施
        
        docker exec -it redmine bash -l
        cd /usr/src/redmine/
        rake db:migrate RAILS_ENV=production
        rake redmine:plugins:migrate RAILS_ENV=production
        
5.  ファイル移行
        
        cd /APL/docker/redmine/usr/src/redmine/files
        mv /APL/docker/redmine/var/www/redmine/files/* .
        
6.  サービス起動
    1.  サービスファイル定義修正

            - hostname: redmine
              memory: 4g
              image: img-redmine:3.2.2
              exec_command: 'sleep 5 && service rsyslog start && service crond start && /usr/local/bin/ruby /usr/local/bundle/bin/passenger start'
              exec_uid: 0
              env:
                - HOME=/root
              mapping_ports:
                - { from: 8090, to: 3000 }
              exec_dir: /usr/src/redmine
              sharedir: /APL/share
              priv_mapdirs:
                - /usr/src/redmine/files(755)

    2.  サービス再起動
    
            docker kill redmine && docker rm redmine
            /root/workspace/docker-tools/refresh-containers.py
            