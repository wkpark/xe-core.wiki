## nginx 리버스 캐시 프록시 설정하기

~~~
proxy_cache_path /var/lib/nginx/proxy levels=1:2 keys_zone=myzone:8m max_size=500m inactive=60m;
# /var/lib/nginx/proxy 아래에 캐싱된 컨텐츠가 저장됨. 캐시 키의 zone이름을 myzone으로
proxy_temp_path /var/cache/temp;
proxy_cache_key "$scheme$request_method$host$request_uri";
# 캐시를 위한 키값.
...

server {
        listen 80;
        server_name localhost;

        location / {
                proxy_pass http://127.0.0.1:8000;
                # 8000포트는 아파치 서버로 세팅.
                include proxy_params;
                proxy_cache myzone;
                # 위쪽의 myzone 캐시와 일치되어야 함
                proxy_no_cache $cookie_nocache $arg_nocache$arg_comment;
                # 쿠키가 붙는 경우에는 캐싱을 하지 않는다.
                proxy_cache_valid 200 3s;
                # 3초간 캐싱. 이 값이 너무 크면 컨텐츠가 제때 갱신이 안되게 되니 주의
                add_header X-Proxy-Cache $upstream_cache_status;
                # 캐싱된 상태를 헤더에 추가해서 보여준다.
        }
}

~~~

