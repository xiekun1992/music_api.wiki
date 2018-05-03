
# 播放地址-获取拼装播放地址所需的参数信息(JSONP)
**method**: `GET`  

**url**: `http(s)://c.y.qq.com/base/fcgi-bin/fcg_music_express_mobile3.fcg`  

**query**: 
```
g_tk:5381 // 固定值
jsonpCallback:MusicJsonCallback8709216340374997
loginUin:0
hostUin:0
format:json
inCharset:utf8
outCharset:utf-8
notice:0
platform:yqq
needNewCode:0
cid:205361747 // 固定值
callback:MusicJsonCallback8709216340374997
uin:0
songmid:000uDUTX3Rr87n 
filename:C400000uDUTX3Rr87n.m4a
guid:8443260808 // 服务器通过cookie设置pgv_pvid，可变
```
  
**request header**: 
```
accept:*/*
accept-encoding:gzip, deflate, br
accept-language:zh-CN,zh;q=0.9,en;q=0.8
cache-control:no-cache
cookie:pgv_pvid=8443260808; yq_index=0; pgv_pvi=6927650816; ts_uid=384477192; yqq_stat=0; pgv_si=s7497887744; pgv_info=ssid=s6713884910; qqmusic_fromtag=66; yq_playschange=0; yq_playdata=; player_exist=1; tvfe_boss_uuid=67be5e8a4ab75153; ts_last=y.qq.com/portal/player.html; yplayer_open=1
dnt:1
pragma:no-cache
referer:https://y.qq.com/portal/player.html
user-agent:Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/64.0.3282.186 Safari/537.36
```
  
**response header**: 
```
area:sz
content-length:322
content-type:application/octet-stream
date:Sun, 22 Apr 2018 10:24:33 GMT
pragma:no-cache
server:nginx
status:200
uuid:1972257124
```
  
**response payload**: 
```
MusicJsonCallback8709216340374997({"code":0,"cid":205361747,"userip":"36.36.88.185","data":{"expiration":80400,"items":[{"subcode":0,"songmid":"000uDUTX3Rr87n","filename":"C400000uDUTX3Rr87n.m4a","vkey":"48743C451A52E19D201BF6D3D3BFE2B862C759EAD8BA6F26B3A18372059285559911827356C9ADBE8D6090277251A103F1AEE79591029932"}]}})
```
  
**Payload format**:
```
{
    "code": 0,
    "cid": 205361747,
    "userip": "36.36.88.185",
    "data": {
      "expiration": 80400,
      "items": [
        {
          "subcode": 0,
          "songmid": "000uDUTX3Rr87n",
          "filename": "C400000uDUTX3Rr87n.m4a",
          "vkey": "48743C451A52E19D201BF6D3D3BFE2B862C759EAD8BA6F26B3A18372059285559911827356C9ADBE8D6090277251A103F1AEE79591029932"
        }
      ]
    }
}
```