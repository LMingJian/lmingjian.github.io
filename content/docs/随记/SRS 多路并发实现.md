---
title: SRS 多路并发实现
date: 2026-12-15T15:34:19+08:00
author: LiangMingJian
---

# docker-compose.yml

```
version: '3.1'
services:
  srs_origin1:
    image: registry.cn-hangzhou.aliyuncs.com/ossrs/srs:5
    container_name: srs_origin1
    cpuset: "0"
    restart: always
    networks:
      srs-network:
        ipv4_address: 172.29.0.10
    privileged: true
    ulimits:
      nproc: 65535
      nofile:
        soft: 65535
        hard: 65535
    volumes:
      - ./srs_origin.conf:/usr/local/srs/conf/docker.conf
      - ./video:/usr/local/srs/objs/nginx/html
  srs_push1:
    image: registry.cn-hangzhou.aliyuncs.com/ossrs/srs:5
    container_name: srs_push1
    cpuset: "1"
    restart: always
    ports:
      - "1935:1935"
    networks:
      srs-network:
        ipv4_address: 172.29.0.11
    privileged: true
    ulimits:
      nproc: 65535
      nofile:
        soft: 65535
        hard: 65535
    volumes:
      - ./srs_push.conf:/usr/local/srs/conf/docker.conf
      - ./video:/usr/local/srs/objs/nginx/html
  srs_play1:
    image: registry.cn-hangzhou.aliyuncs.com/ossrs/srs:5
    container_name: srs_play1
    cpuset: "2"
    restart: always
    ports:
      - "8080:8080"
    networks:
      srs-network:
        ipv4_address: 172.29.0.15
    privileged: true
    ulimits:
      nproc: 65535
      nofile:
        soft: 65535
        hard: 65535
    volumes:
      - ./srs_play.conf:/usr/local/srs/conf/docker.conf
      - ./video:/usr/local/srs/objs/nginx/html
  srs_play2:
    image: registry.cn-hangzhou.aliyuncs.com/ossrs/srs:5
    container_name: srs_play2
    cpuset: "3"
    restart: always
    ports:
      - "8081:8080"
    networks:
      srs-network:
        ipv4_address: 172.29.0.16
    privileged: true
    ulimits:
      nproc: 65535
      nofile:
        soft: 65535
        hard: 65535
    volumes:
      - ./srs_play.conf:/usr/local/srs/conf/docker.conf
      - ./video:/usr/local/srs/objs/nginx/html

networks:
  srs-network:
    ipam:
      config:
        - subnet: "172.29.0.0/24"
```

# srs_origin.conf

```
listen              1935;
max_connections     1000;
pid                 ./objs/origin.pid;
daemon              off;
srs_log_tank        console;

vhost __defaultVhost__ {

    cluster {
        mode            local;
        origin          on;
    }

}
```

# srs_push.conf

```
listen              1935;
max_connections     1000;
pid                 objs/edge.pid;
daemon              off;
srs_log_tank        console;

http_server {
    enabled         on;
    listen          8080;
    dir             ./objs/nginx/html;
}

vhost __defaultVhost__ {

    cluster {
        mode           remote;
        origin           172.29.0.10:1935;
    }

    http_remux {
        enabled     on;
        mount       [vhost]/[app]/[stream].flv;
    }

    hls {
        enabled         on;
        hls_path        ./objs/nginx/html;
    }

    transcode live {
        enabled     on;
        ffmpeg      /usr/bin/ffmpeg;
        engine low {
            enabled         on;
            vfilter {
            }
            vcodec          libx264;
            vbitrate        500;
            vfps            25;
            vwidth          768;
            vheight         320;
            vthreads        12;
            vprofile        main;
            vpreset         medium;
            vparams {
            }
            acodec          libfdk_aac;
            abitrate        70;
            asample_rate    44100;
            achannels       2;
            aparams {
            }
            output          rtmp://127.0.0.1:[port]/[app]?vhost=[vhost]/[stream]_[engine];
        }
    }

    dvr {
        enabled         on;
        dvr_apply       all manual;
        dvr_plan        session;
        dvr_path        ./objs/nginx/html/[2006][01]/[stream].[timestamp].mp4;

        dvr_wait_keyframe       on;
        time_jitter             full;
    }


}
```

# srs_play.conf

```
listen              1935;
max_connections     1000;
pid                 objs/edge.pid;
daemon              off;
srs_log_tank        console;

http_server {
    enabled         on;
    listen          8080;
    dir             ./objs/nginx/html;
}

vhost __defaultVhost__ {

    cluster {
        mode            remote;
        origin          172.29.0.10:1935;
    }

    http_remux {
        enabled     on;
        mount       [vhost]/[app]/[stream].flv;
    }

}
```