Welcome to the obniz-rust wiki!


使用するものを一通り

## obniz websocket 基本

https://docs.obniz.io/ja/guides/cloud/hardware-api/websocket-api/

## 接続手順

エンドポイント wss://obniz.io/obniz/{obniz_id}/ws/1

1. 上記エンドポイントへの接続
1. redirect指示があった場合、接続先エンドポイントを切り替える
1. readyによりデバイス制御が可能な状態となる。

## 設計

[設計書](https://hackmd.io/@MrBearing/rJ1QXmJp_)







