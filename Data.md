## Program Files
For docker image info
> https://github.com/leejoneshane/ZeroJudge

不要客製化的話, 兩行搞定

`docker run --name mysql -e MYSQL_ROOT_PASSWORD=206207209 -d mysql:5.7`

`docker run --name zero -e DB_HOST=172.17.0.2 -e DB_PASSWORD=206207209 -p 80:80 -d johnny12150/zerojudge`

查mysql ip

`docker inspect mysql`

see the web with `http://localhost/`

手動連結zerojudge的console

`http://localhost/ZeroJudge_Server/`

### JudgeServer_CONSOLE
`/`

### ROOT(webapps)
Main folder to update the website
- v3.0: `/usr/local/tomcat/webapps/ROOT`
- v3.3: `/var/lib/tomcat8/webapps/ROOT`

### ZeroJudge_CONSOLE
`/`

### ZeroJudge_Server
`/usr/local/tomcat/webapps/ZeroJudge_Server`