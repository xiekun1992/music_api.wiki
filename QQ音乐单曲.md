
# 单曲(JSONP)
**method**: `GET`  

**url**: `http(s)://c.y.qq.com/v8/fcg-bin/fcg_play_single_song.fcg`  

**query**: 
```
songmid:000uDUTX3Rr87n // 歌曲mid
tpl:yqq_song_detail
format:jsonp
callback:getOneSongInfoCallback
g_tk:5381
jsonpCallback:getOneSongInfoCallback
loginUin:0
hostUin:0
format:jsonp
inCharset:utf8
outCharset:utf-8
notice:0
platform:yqq
needNewCode:0
```
  
**request header**: 
```
accept:*/*
accept-encoding:gzip, deflate, br
accept-language:zh-CN,zh;q=0.9,en;q=0.8
cache-control:no-cache
cookie:pgv_pvid=8443260808; yq_index=0; pgv_pvi=6927650816; ts_uid=384477192; yqq_stat=0; pgv_si=s7497887744; pgv_info=ssid=s6713884910; qqmusic_fromtag=66; yq_playschange=0; yq_playdata=; player_exist=1; yplayer_open=1; ts_last=y.qq.com/portal/player.html
dnt:1
pragma:no-cache
referer:https://y.qq.com/n/yqq/song/000uDUTX3Rr87n.html
user-agent:Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/64.0.3282.186 Safari/537.36
```
  
**response header**: 
```
area:sz
content-encoding:gzip
content-length:815
content-security-policy:script-src https: *.qq.com *.gtimg.cn *.url.cn *.tenpay.com *.qpic.cn *.qpimg.cn *.idqqimg.com *.gtimg.com *.soso.com 'unsafe-inline' 'unsafe-eval'; report-uri http://qm.music.qq.com/report_csp
content-security-policy:script-src https: *.qq.com *.sinajs.cn *.gtimg.cn *.url.cn *.tenpay.com *.qpic.cn *.qpimg.cn *.idqqimg.com *.gtimg.com *.soso.com *.jd.com 'unsafe-inline' 'unsafe-eval'; report-uri https://stat.y.qq.com/monitor/report_csp
content-type:application/json; charset=utf-8
date:Sun, 22 Apr 2018 07:28:07 GMT
server:nginx
status:200
uuid:2963043428
```
  
**response payload**: 
```
getOneSongInfoCallback({"code":0,"data":[{"action":{"alert":11,"icons":4680,"msgdown":0,"msgfav":0,"msgid":0,"msgpay":0,"msgshare":0,"switch":603923},"album":{"id":3768943,"mid":"001a46gn1j8WML","name":"可不可以勇敢","subtitle":"","time_public":"2017-12-14","title":"可不可以勇敢"},"bpm":0,"data_type":0,"file":{"hires_bitdepth":0,"hires_sample":0,"media_mid":"000uDUTX3Rr87n","size_128mp3":3541566,"size_192aac":5364604,"size_192ogg":5243989,"size_24aac":686866,"size_320mp3":8853618,"size_48aac":1349263,"size_96aac":2699883,"size_ape":25979885,"size_dts":0,"size_flac":26077917,"size_hires":0,"size_try":0,"try_begin":0,"try_end":0,"url":""},"fnote":0,"genre":1,"id":212594073,"index_album":3,"index_cd":0,"interval":221,"isonly":0,"ksong":{"id":3158333,"mid":"001d4B4q3rgRBs"},"label":"0","language":0,"mid":"000uDUTX3Rr87n","modify_stamp":0,"mv":{"id":0,"name":"","title":"","vid":""},"name":"半壶纱","pay":{"pay_down":0,"pay_month":0,"pay_play":0,"pay_status":0,"price_album":0,"price_track":0,"time_free":0},"singer":[{"id":2079865,"mid":"001TIyq72MIuZX","name":"张笑晨","title":"张笑晨","type":1,"uin":0}],"status":31,"subtitle":"","time_public":"2017-12-14","title":"半壶纱","trace":"","type":0,"url":"http://stream3.qqmusic.qq.com/224594073.wma","version":0,"volume":{"gain":-7.2970,"lra":8.598000000000001,"peak":0.9780}}],"url":{"212594073":"ws.stream.qqmusic.qq.com/C100000uDUTX3Rr87n.m4a?fromtag=38"},"url1":{},"extra_data":[],"joox":0,"joox_login":0,"msgid":0})
```
  
**Payload format**:
```
{
    "code": 0,
    "data": [
      {
        "action": {
          "alert": 11,
          "icons": 4680,
          "msgdown": 0,
          "msgfav": 0,
          "msgid": 0,
          "msgpay": 0,
          "msgshare": 0,
          "switch": 603923
        },
        "album": {
          "id": 3768943,
          "mid": "001a46gn1j8WML", // 专辑mid
          "name": "可不可以勇敢",
          "subtitle": "",
          "time_public": "2017-12-14",
          "title": "可不可以勇敢"
        },
        "bpm": 0,
        "data_type": 0,
        "file": {
          "hires_bitdepth": 0,
          "hires_sample": 0,
          "media_mid": "000uDUTX3Rr87n",
          "size_128mp3": 3541566,
          "size_192aac": 5364604,
          "size_192ogg": 5243989,
          "size_24aac": 686866,
          "size_320mp3": 8853618,
          "size_48aac": 1349263,
          "size_96aac": 2699883,
          "size_ape": 25979885,
          "size_dts": 0,
          "size_flac": 26077917,
          "size_hires": 0,
          "size_try": 0,
          "try_begin": 0,
          "try_end": 0,
          "url": ""
        },
        "fnote": 0,
        "genre": 1,
        "id": 212594073, // 歌曲id
        "index_album": 3,
        "index_cd": 0,
        "interval": 221,
        "isonly": 0,
        "ksong": {
          "id": 3158333,
          "mid": "001d4B4q3rgRBs"
        },
        "label": "0",
        "language": 0,
        "mid": "000uDUTX3Rr87n", // 歌曲mid
        "modify_stamp": 0,
        "mv": {
          "id": 0,
          "name": "",
          "title": "",
          "vid": ""
        },
        "name": "半壶纱",
        "pay": {
          "pay_down": 0,
          "pay_month": 0,
          "pay_play": 0,
          "pay_status": 0,
          "price_album": 0,
          "price_track": 0,
          "time_free": 0
        },
        "singer": [
          {
            "id": 2079865,
            "mid": "001TIyq72MIuZX",
            "name": "张笑晨",
            "title": "张笑晨",
            "type": 1,
            "uin": 0
          }
        ],
        "status": 31,
        "subtitle": "",
        "time_public": "2017-12-14",
        "title": "半壶纱",
        "trace": "",
        "type": 0,
        "url": "http://stream3.qqmusic.qq.com/224594073.wma",
        "version": 0,
        "volume": {
          "gain": -7.297,
          "lra": 8.598,
          "peak": 0.978
        }
      }
    ],
    "url": {
      "212594073": "ws.stream.qqmusic.qq.com/C100000uDUTX3Rr87n.m4a?fromtag=38"
    },
    "url1": {},
    "extra_data": [],
    "joox": 0,
    "joox_login": 0,
    "msgid": 0
}
```