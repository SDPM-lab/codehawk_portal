# CodeHawk Portal 開發專案

CodeHawk Portal 的原始程式碼（以原本的 CodeHawk portal 專案初始化而來），包含 CodeIgniter 4 後端、Vue 3 前端與 Keycloak 相關設定。

> **專案狀態**：版本庫只有一次提交（2023-06-30，以原始 CodeHawk portal 初始化專案），之後沒有再更新，目前不再維護。

## 專案組成

| 目錄 | 內容 |
| --- | --- |
| `backend/` | CodeIgniter 4 後端（PHP `^7.3 \|\| ^8.0`），使用 `stevenmaguire/oauth2-keycloak` 與 `sdpmlab/anser-action`；使用者相關 API 位於 `backend/UserModule/` |
| `frontend/` | Vue 3 + TypeScript 前端（Vue CLI 4.5、Vue Router、Vuex / Pinia） |
| `keycloak/` | Keycloak 的獨立 `docker-compose.yml`、自訂登入 / 註冊頁面樣板（`custom/`），以及一個 Chrome 擴充功能範本（`keycloak-extension/`） |
| `docker-compose.yml` | 後端與開發用資料庫 |
| `vetur.config.js` | VS Code Vetur 的 monorepo 設定（指向 `./frontend`） |

## 建構開發環境

1. 前往專案根目錄執行 `docker-compose up` 啟動開發伺服器。
2. 前往專案根目錄執行 `docker-compose down` 關閉開發伺服器。

根目錄的 `docker-compose.yml` 會啟動兩個容器：

* `backend`：以 `backend/Dockerfile` 建置（Apache + PHP 7.4），主機埠 `8080` 對應容器埠 `80`
* `devDB`：MariaDB，主機埠 `8306` 對應容器埠 `3306`，資料存放於 `./db/dev`

前端與 Keycloak 不在根目錄的 `docker-compose.yml` 中，需另外啟動（見下文）。

## 後端與資料庫

### 資料庫設定
1. 開發伺服器預設資料庫連線資訊如下：
    * host : `localhost`
    * port : `8306`
    * username : `root`
    * password：見 `docker-compose.yml` 中的 `MYSQL_ROOT_PASSWORD`
    * database : `codehawk`
2. 初始化開發用資料庫：
    * 於 docker 伺服器建構完成後，在專案根目錄下執行 `docker-compose exec backend php spark migrate -all`

### 後端
1. 後端伺服器連線資訊如下：
    * host: `localhost`
    * port: `8080`
2. 請將 `backend/env` 複製一份為 `backend/.env`，不用修改 database 連線資訊；Keycloak（OpenID）、JWT 與前端網址（`FRONTEND_URL`）等設定也在這個檔案中。
3. 修改 PHP 程式碼後不須重開 docker（`backend/` 掛載到容器的 `/var/www/html`）
4. 若是須於容器執行 spark 指令，至專案根目錄下執行 `docker-compose exec backend php spark [你的指令]` 即可
5. 執行單元測試 `docker-compose exec backend vendor/bin/phpunit`
6. 每次 `docker-compose up` 時，容器的啟動腳本 `backend/docker/run.sh` 會自動執行 `composer install`
7. 安裝套件時執行 `docker-compose exec backend composer require`

### 後端 API

使用者相關路由定義於 `backend/UserModule/App/Config/Routes.php`（由 `backend/app/Config/Routes.php` 載入），皆位於 `api/v1` 之下：

| 方法 | 路徑 |
| --- | --- |
| POST | `/api/v1/user/service/login` |
| POST | `/api/v1/user/service` |
| PUT | `/api/v1/user/refresh` |
| GET | `/api/v1/user/login` |
| POST | `/api/v1/user/login` |
| DELETE | `/api/v1/user` |
| GET | `/api/v1/user/{id}`（經過 `privateResourceAuth` 過濾器） |

## 前端

在 `frontend/` 目錄下執行：

```bash
npm install        # 安裝依賴
npm run serve      # 開發伺服器（vue.config.js 設定的埠號為 9000）
npm run build      # 打包
npm run test:unit  # 單元測試
npm run lint       # 程式碼檢查
```

## Keycloak

在 `keycloak/` 目錄下執行 `docker-compose up` 可啟動 Keycloak 與其 PostgreSQL 資料庫，Keycloak 對外埠號為 `5080`。`keycloak/custom/` 中的 `login.ftl` 與 `register.ftl` 會在 docker compose 階段覆蓋原有的樣板，以最小化專案侵入性。管理員帳號密碼設定於 `keycloak/docker-compose.yml`。

## 授權

`backend/LICENSE` 為 CodeIgniter 4 app starter 附帶的 MIT License。
