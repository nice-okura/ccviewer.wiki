# 設計メモ

## 名前
__Cisco Configuration Viewer__

## 使用言語
+ HTML5
+ CSS3
+ JavaScript

## 対応IOS
+ 15.0以上を目指している

## 機能
### Ciscoコンフィグ読み取り
#### interfaceコマンド
+ インタフェース名
+ 注釈
+ ポート種別
 + トランクポート
 + アクセスポート
 + ルーテッドポート
 + SVI
 + サブインタフェース
+ IPアドレス
+ VLAN-ID
+ ポートチャネル
+ STP
+ HSRP

#### ip routeコマンド
+ スタティックルート(マウスオーバーで表示)

#### ip route コマンド
+ BGP/OSPF/EIGRP
```
router bgp 100
 no synchronization
 bgp log-neighbor-changes
 network 1.1.1.0 mask 255.255.255.0
 neighbor 192.168.1.2 remote-as 200
 no auto-summary
```
#### access-list コマンド
+ ACL
```
access-list 101 permit ip 192.168.1.0 0.0.0.255 192.168.2.0 0.0.0.255
```

### ネットワーク図表示
+ fabric.js使う
+ オブジェクト動かすことできる

### 情報ON/OFF機能
情報を全て表示させると見づらすぎるので、チェックボックスで諸々の情報をON/OFF
+  

## 課題
+ コンフィグから装置が隣接しているのかどう判断するか