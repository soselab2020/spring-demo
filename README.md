# Spring Boot CI/CD to Render

對應 Spring Boot CI/CD HTML 教材。需要 JDK 17 與 Maven 3.6.3 以上（建議 3.9）。本專案未附 Maven Wrapper。

## 本機執行

```sh
mvn -B clean verify
mvn spring-boot:run
```

瀏覽 http://localhost:8080/api/hello ，預期 `{"message":"Hello Render!"}`。
健康檢查：http://localhost:8080/actuator/health 。
也可執行 `java -jar target/demo-0.0.1-SNAPSHOT.jar`。

## Docker（選用）

```sh
docker build -t spring-render-demo .
docker run --rm -p 8080:8080 -e PORT=8080 spring-render-demo
```

## GitHub 與 Render

1. 建立空的 GitHub repository。為配合教材，首次上傳可先將 `.github/workflows/deploy.yml` 暫移到專案外，設定好 Secret 後再移回。
2. 在專案根目錄執行 `git init`、`git branch -M main`、`git add .`、`git commit -m "Initial project"`、`git remote add origin https://github.com/YOUR_USERNAME/spring-render-demo.git`、`git push -u origin main`。
3. Render Dashboard 建立 Web Service，連結 repository，選 main、Docker、Dockerfile `./Dockerfile`、Health Check `/actuator/health`、Auto-Deploy Off。首次部署可能直接開始。
4. Render Settings 複製 Deploy Hook。GitHub Settings → Secrets and variables → Actions 新增 `RENDER_DEPLOY_HOOK_URL`。不要公開 Hook。
5. 移回 workflow，commit 並 push。Actions 執行 Maven verify，成功後才觸發部署。若首次上傳已包含 workflow，設定 Secret 後重新執行失敗的 workflow 即可。
6. Render 顯示 Live 後，檢查線上 `/api/hello` 和 `/actuator/health`。

## 課堂實驗

- 將 Controller 與測試中的 `Hello Render!` 同時改為 `Hello Render v2!`，測試成功後 push。
- 故意將測試期望值改為 `WRONG`，push 後確認 deploy job skipped；再修復。

注意：Hook 成功只表示部署請求被接受。Render 會重新建置分支上的程式碼，並非部署 CI 產出的 JAR；快速連續 push 時不保證部署的是同一個已測試 commit。正式環境應採用固定 commit 或不可變映像部署。

參考：https://render.com/docs/deploy-hooks 、https://render.com/docs/docker
