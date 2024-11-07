# 目次
1. [これは何？](https://github.com/tochiman/ticketing-system/wiki#1-%E3%81%93%E3%82%8C%E3%81%AF%E4%BD%95)
2. [どうやって使うの？](https://github.com/tochiman/ticketing-system/wiki#2-%E3%81%A9%E3%81%86%E3%82%84%E3%81%A3%E3%81%A6%E4%BD%BF%E3%81%86%E3%81%AE)
3. [機能一覧](https://github.com/tochiman/ticketing-system/wiki#3-%E6%A9%9F%E8%83%BD%E4%B8%80%E8%A6%A7)
4. [開発について](https://github.com/tochiman/ticketing-system/wiki#4-%E9%96%8B%E7%99%BA%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)


# 1. これは何？
- 商品をオンライン経由で決済し、購入した商品をQRコードで実店舗にて受け取るような一覧の流れを行えるソリューションを提供します。
- このシステムを活用することで発券による混雑を緩和して、商品ごとの購入に関する統計をデジタルデータとして確認しやすくなります。
- 統計機能により商品ごとの購入数などの分析ができます。

> [!TIP]
> ここで言う、店舗側は「本システムを利用してサービスを提供する側」、利用者側は「サービスを利用して購入等行為を行う側」という意味です。

# 2. どうやって使うの？
## 店舗側
1. 組織の作成
2. 組織内に店舗を登録(複数可能)
3. 店舗ごとにそれぞれ商品を登録(商品名、値段、概要、写真、アレルギー、サイズ(S,M,L)、カテゴリ、在庫数)
4. もし、購入されたら通知される。
5. 受け取りに来た客が提示するQRコードを専用のページから読み取る。

## 利用者側
1. アカウント新規作成orログインする
2. メインメニューにはマップから店舗のピンが立っており、任意の店舗を選択
3. 店舗ごとのメニューから任意の商品をカートに追加
4. オンラインにて決済
5. 受け取り用のQRコードが表示される
6. 実店舗に移動し、受け取る際にQRコードを提示
7. メールで受け取り済みであることを通知、履歴を変更

## 構築方法
構築方法については[こちら](https://github.com/tochiman/ticketing-system/wiki/%E6%A7%8B%E7%AF%89%E6%96%B9%E6%B3%95%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)をご参照ください。

# 3. 機能一覧
## 店舗側機能
## 利用者側機能
- オンライン決済機能(代理店未定)
- 組織機能により、複数店舗に対応
- テンプレート機能(複数店舗を経営しているお店などで同じ商品を登録しやすくする)
- 統計機能
  - 商品ごとの購入数のグラフ化など
- 受取する際にQRコードを活用
- 専用のQRコードリーダー
  - QRコードを不正に読み取ることによる防止
- アカウント機能
  - 決済、購入履歴などを客側が確認可能
  - 店舗側と利用者側それぞれのアカウント作成が必要
  - 特に店舗側はロール(権限)機能も追加する
- 割引について
  - クーポンや時間別割引などにも対応
- 購入されたら通知する機能(店側に端末を常設するイメージで店側の端末に通知)

# 4. 開発について
## 使用技術
|kind|lang|version|remark|
|---|---|---|---|
|frontend|Svelte|TBD||
|QRCode|svelte-qrcode|TBD|[reference](https://github.com/kofkuiper/svelte-scan-qrcode?tab=readme-ov-file)|
|backend|python(FastAPI)|TBD||
|DB|MariaDB|TBD||
|environment|docker|TBD|Using devcontainer|
## 担当者と役割
### リーダー
| 担当者 | 役割 |
| --- | --- |
| @tochiman | Githubのセッティング、タスク管理、　タスク補助|

### 店側機能チーム
| 担当者 | 役割 |
| --- | --- |
| @ghm20020  | `frontend` |
| @JunFujik  | `frontend` |
| @kknmt | `backend` |
| @k175jp |  `backend` |

## 利用者側機能開発チーム
| 担当者 | 役割 |
| --- | --- |
| @R4iw3r103  | `frontend` |
| @Cartilage100  | `frontend` |
| @toui  | `backend`|
| @TKosei |  `backend`|

## 開発規則
開発に関する決まり事について記載しています。**collaboratorの方々は必ずご確認ください。**

[開発について](https://github.com/tochiman/ticketing-system/wiki/%E9%96%8B%E7%99%BA%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)

