
# 专辑(JSONP)
**method**: `GET`  

**url**: `http(s)://shc.y.qq.com/v8/fcg-bin/fcg_v8_album_info_cp.fcg`  

**query**: 
```
albummid:001a46gn1j8WML //专辑mid
g_tk:5381
jsonpCallback:getAlbumInfoCallback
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
cookie:pgv_pvid=8443260808; yq_index=0; pgv_pvi=6927650816; ts_uid=384477192; yqq_stat=0; pgv_si=s7497887744; pgv_info=ssid=s6713884910; qqmusic_fromtag=66; yq_playschange=0; yq_playdata=; player_exist=1; yplayer_open=1; ts_last=y.qq.com/n/yqq/song/000uDUTX3Rr87n.html
dnt:1
pragma:no-cache
referer:https://y.qq.com/n/yqq/song/000uDUTX3Rr87n.html
user-agent:Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/64.0.3282.186 Safari/537.36
```
  
**response header**: 
```
area:sh
content-encoding:gzip
content-length:966
content-security-policy:script-src https: *.qq.com *.sinajs.cn *.gtimg.cn *.url.cn *.tenpay.com *.qpic.cn *.qpimg.cn *.idqqimg.com *.gtimg.com *.soso.com *.jd.com 'unsafe-inline' 'unsafe-eval'; report-uri https://stat.y.qq.com/monitor/report_csp
content-type:text/html; charset=utf-8
date:Sun, 22 Apr 2018 07:28:18 GMT
server:nginx
status:200
uuid:4138742538
```
  
**response payload**: 
```
getAlbumInfoCallback({"code":0,"data":{"aDate":"2017-12-14","albumTips":"","color":11573895,"company":"维音唱片","company_new":{"brief":"","headPic":"","id":13311,"is_show":1,"name":"维音唱片"},"cur_song_num":3,"desc":"歌手张笑晨 2017年原创单曲《可不可以勇敢》首发！请记得我，从你的全世界路过…","genre":"Pop 流行","id":3768943,"lan":"国语","list":[{"albumdesc":"","albumid":3768943,"albummid":"001a46gn1j8WML","albumname":"可不可以勇敢","alertid":11,"belongCD":1,"cdIdx":0,"interval":300,"isonly":0,"label":"0","msgid":0,"pay":{"payalbum":0,"payalbumprice":0,"paydownload":0,"payinfo":0,"payplay":0,"paytrackmouth":0,"paytrackprice":0,"timefree":0},"preview":{"trybegin":0,"tryend":0,"trysize":0},"rate":31,"singer":[{"id":2079865,"mid":"001TIyq72MIuZX","name":"张笑晨"}],"size128":4817183,"size320":12042653,"size5_1":0,"sizeape":29475714,"sizeflac":29529874,"sizeogg":6773643,"songid":212445001,"songmid":"000vroiH4JLZAd","songname":"可不可以勇敢","songorig":"可不可以勇敢","songtype":0,"strMediaMid":"000vroiH4JLZAd","stream":13,"switch":603923,"type":0,"vid":""},{"albumdesc":"","albumid":3768943,"albummid":"001a46gn1j8WML","albumname":"可不可以勇敢","alertid":11,"belongCD":2,"cdIdx":0,"interval":300,"isonly":0,"label":"0","msgid":0,"pay":{"payalbum":0,"payalbumprice":0,"paydownload":0,"payinfo":0,"payplay":0,"paytrackmouth":0,"paytrackprice":0,"timefree":0},"preview":{"trybegin":0,"tryend":0,"trysize":0},"rate":31,"singer":[{"id":2079865,"mid":"001TIyq72MIuZX","name":"张笑晨"}],"size128":4817191,"size320":12042661,"size5_1":0,"sizeape":26221142,"sizeflac":26235584,"sizeogg":7095925,"songid":212445002,"songmid":"000rhxXj1sagKA","songname":"可不可以勇敢 (伴奏)","songorig":"可不可以勇敢","songtype":0,"strMediaMid":"000rhxXj1sagKA","stream":13,"switch":599827,"type":0,"vid":""},{"albumdesc":"","albumid":3768943,"albummid":"001a46gn1j8WML","albumname":"可不可以勇敢","alertid":11,"belongCD":3,"cdIdx":0,"interval":221,"isonly":0,"label":"0","msgid":0,"pay":{"payalbum":0,"payalbumprice":0,"paydownload":0,"payinfo":0,"payplay":0,"paytrackmouth":0,"paytrackprice":0,"timefree":0},"preview":{"trybegin":0,"tryend":0,"trysize":0},"rate":31,"singer":[{"id":2079865,"mid":"001TIyq72MIuZX","name":"张笑晨"}],"size128":3541566,"size320":8853618,"size5_1":0,"sizeape":25979885,"sizeflac":26077917,"sizeogg":5243989,"songid":212594073,"songmid":"000uDUTX3Rr87n","songname":"半壶纱","songorig":"半壶纱","songtype":0,"strMediaMid":"000uDUTX3Rr87n","stream":13,"switch":603923,"type":0,"vid":""}],"mid":"001a46gn1j8WML","name":"可不可以勇敢","radio_anchor":0,"singerid":2079865,"singermblog":null,"singermid":"001TIyq72MIuZX","singername":"张笑晨","song_begin":0,"total":3,"total_song_num":3},"message":"succ","subcode":0})
```
  
**Payload format**:
```
{
    "code": 0,
    "data": {
      "aDate": "2017-12-14", // 发行时间
      "albumTips": "",
      "color": 11573895,
      "company": "维音唱片",
      "company_new": {
        "brief": "",
        "headPic": "",
        "id": 13311,
        "is_show": 1,
        "name": "维音唱片" // 发行公司
      },
      "cur_song_num": 3,
      "desc": "歌手张笑晨 2017年原创单曲《可不可以勇敢》首发！请记得我，从你的全世界路过…",
      "genre": "Pop 流行", // 流派
      "id": 3768943,
      "lan": "国语", // 语种
      "list": [
        {
          "albumdesc": "",
          "albumid": 3768943,
          "albummid": "001a46gn1j8WML",
          "albumname": "可不可以勇敢",
          "alertid": 11,
          "belongCD": 1,
          "cdIdx": 0,
          "interval": 300,
          "isonly": 0,
          "label": "0",
          "msgid": 0,
          "pay": {
            "payalbum": 0,
            "payalbumprice": 0,
            "paydownload": 0,
            "payinfo": 0,
            "payplay": 0,
            "paytrackmouth": 0,
            "paytrackprice": 0,
            "timefree": 0
          },
          "preview": {
            "trybegin": 0,
            "tryend": 0,
            "trysize": 0
          },
          "rate": 31,
          "singer": [
            {
              "id": 2079865,
              "mid": "001TIyq72MIuZX",
              "name": "张笑晨"
            }
          ],
          "size128": 4817183,
          "size320": 12042653,
          "size5_1": 0,
          "sizeape": 29475714,
          "sizeflac": 29529874,
          "sizeogg": 6773643,
          "songid": 212445001,
          "songmid": "000vroiH4JLZAd",
          "songname": "可不可以勇敢",
          "songorig": "可不可以勇敢",
          "songtype": 0,
          "strMediaMid": "000vroiH4JLZAd",
          "stream": 13,
          "switch": 603923,
          "type": 0,
          "vid": ""
        },
        {
          "albumdesc": "",
          "albumid": 3768943,
          "albummid": "001a46gn1j8WML",
          "albumname": "可不可以勇敢",
          "alertid": 11,
          "belongCD": 2,
          "cdIdx": 0,
          "interval": 300,
          "isonly": 0,
          "label": "0",
          "msgid": 0,
          "pay": {
            "payalbum": 0,
            "payalbumprice": 0,
            "paydownload": 0,
            "payinfo": 0,
            "payplay": 0,
            "paytrackmouth": 0,
            "paytrackprice": 0,
            "timefree": 0
          },
          "preview": {
            "trybegin": 0,
            "tryend": 0,
            "trysize": 0
          },
          "rate": 31,
          "singer": [
            {
              "id": 2079865,
              "mid": "001TIyq72MIuZX",
              "name": "张笑晨"
            }
          ],
          "size128": 4817191,
          "size320": 12042661,
          "size5_1": 0,
          "sizeape": 26221142,
          "sizeflac": 26235584,
          "sizeogg": 7095925,
          "songid": 212445002,
          "songmid": "000rhxXj1sagKA",
          "songname": "可不可以勇敢 (伴奏)",
          "songorig": "可不可以勇敢",
          "songtype": 0,
          "strMediaMid": "000rhxXj1sagKA",
          "stream": 13,
          "switch": 599827,
          "type": 0,
          "vid": ""
        },
        {
          "albumdesc": "",
          "albumid": 3768943,
          "albummid": "001a46gn1j8WML",
          "albumname": "可不可以勇敢",
          "alertid": 11,
          "belongCD": 3,
          "cdIdx": 0,
          "interval": 221,
          "isonly": 0,
          "label": "0",
          "msgid": 0,
          "pay": {
            "payalbum": 0,
            "payalbumprice": 0,
            "paydownload": 0,
            "payinfo": 0,
            "payplay": 0,
            "paytrackmouth": 0,
            "paytrackprice": 0,
            "timefree": 0
          },
          "preview": {
            "trybegin": 0,
            "tryend": 0,
            "trysize": 0
          },
          "rate": 31,
          "singer": [
            {
              "id": 2079865,
              "mid": "001TIyq72MIuZX",
              "name": "张笑晨"
            }
          ],
          "size128": 3541566,
          "size320": 8853618,
          "size5_1": 0,
          "sizeape": 25979885,
          "sizeflac": 26077917,
          "sizeogg": 5243989,
          "songid": 212594073,
          "songmid": "000uDUTX3Rr87n",
          "songname": "半壶纱",
          "songorig": "半壶纱",
          "songtype": 0,
          "strMediaMid": "000uDUTX3Rr87n",
          "stream": 13,
          "switch": 603923,
          "type": 0,
          "vid": ""
        } // 专辑中的歌曲
      ],
      "mid": "001a46gn1j8WML", // 专辑mid
      "name": "可不可以勇敢", // 专辑名称
      "radio_anchor": 0,
      "singerid": 2079865,
      "singermblog": null,
      "singermid": "001TIyq72MIuZX",
      "singername": "张笑晨",
      "song_begin": 0,
      "total": 3,
      "total_song_num": 3
    },
    "message": "succ",
    "subcode": 0
}
```