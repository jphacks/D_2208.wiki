## 概要

本ドキュメントではAPIスキーマを定義しています。

ただし設計段階のものなので、詳細は[Swagger UI](https://smartpointer.abelab.dev/swagger-ui/index.html)を参照してください。

## REST API

#### ヘルスチェックAPI

```
/api/health
GET
```

#### ルーム作成API

```
/api/rooms
POST
```

#### ルーム入室API

```
/api/rooms/{room_id}/join
POST
```

## STOMP（over WebSocket）

<details>
<summary>Publish</summary>

#### タイマー開始トピック

```
/app/rooms/{room_id}/timer/start
```

#### タイマー停止トピック

```
/app/rooms/{room_id}/timer/start
```

#### タイマーリセットトピック

```
/app/rooms/{room_id}/timer/reset
```

</details>

<details>
<summary>Subscribe</summary>

#### ユーザリスト配信トピック

```
/topic/rooms/{room_id}/users
```

</details>