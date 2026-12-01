---
title: "Harbor Trivy 弱點掃描功能"
date: 2026-11-16T09:37:58+08:00
draft: false
description: ""
tags: [docker]
---

## 前言 🔖

近年來，資訊安全事件頻傳，容器映像檔的安全性也逐漸受到重視。

過去在部署容器時，我們通常會針對 Image 的執行權限進行限制，以降低潛在的安全風險。然而，除了執行環境的權限控管之外，映像檔本身也可能存在安全漏洞。例如，應用程式所使用的第三方套件，或是基礎映像檔中的系統套件，都可能因為版本過舊而包含已知的安全漏洞。

因此，除了做好容器的權限管理之外，導入弱點掃描機制也是不可或缺的一環。

這次要介紹的是 Trivy，一套開源且免費的弱點掃描工具，可以用來檢查容器映像檔、作業系統套件及應用程式相依套件中是否存在已知的安全漏洞。

而我們使用的容器映像檔管理平台 Harbor，也已經整合了 Trivy。只要透過安裝參數啟用相關功能，就能讓 Harbor 在映像檔推送後自動執行弱點掃描，進一步提升容器映像檔的安全性。

## Harbor 中啟用 Trivy 弱點掃描 🛡️

首先，登入 Harbor 所部署的 VM，找到當初安裝 Harbor 時使用的設定檔目錄。

進入目錄後，可以透過 ls 指令查看目前的檔案結構，通常會看到類似下圖的目錄配置：

![Harbor 目錄結構示意圖](/img/posts/docker/harbor-trivy/harbor-directory-structure.png "Harbor 目錄結構示意圖")

由於這裡已經完成 Harbor 的安裝與部署，因此不需要重新進行完整的安裝流程。我們可以先檢查 harbor.yml.tmpl 設定檔，確認 trivy 區塊中的相關設定是否正確。

設定內容可以參考下圖：

![Harbor trivy 配置示意圖](/img/posts/docker/harbor-trivy/harbor-trivy-config.png "Harbor trivy 配置示意圖")

確認設定沒有問題後，先停止目前運行中的 Harbor 服務：

```bash
docker-compose down
```

接著，重新執行 Harbor 安裝指令，並透過 --with-trivy 參數啟用 Trivy 弱點掃描功能：

```bash
./install.sh --with-trivy
```

等待安裝程序執行完成，Harbor 服務重新啟動後，就可以回到 Harbor 的 Web UI 確認功能是否正常啟用。

找到想要管理的映像檔專案，進入相關的配置管理頁面，可以看到原本尚未啟用 Trivy 時，弱點掃描功能是無法使用的狀態；完成上述設定後，該功能就會變成可用狀態。

接著，只要依照需求設定對應的掃描策略，就能讓 Harbor 自動執行映像檔弱點掃描。

![Harbor 漏洞掃描啟用示意圖](/img/posts/docker/harbor-trivy/harbor-trivy-enabled.png "Harbor 漏洞掃描啟用示意圖")

啟用後，後續推送到 Harbor 的新映像檔，就能依照設定的掃描策略自動進行弱點掃描。

至於在啟用 Trivy 之前就已經存在於 Harbor 中的映像檔，則需要手動觸發掃描，才能取得對應的弱點掃描結果。

操作方式如下圖：

![Harbor 手動觸發掃描示意圖](/img/posts/docker/harbor-trivy/harbor-trivy-manual-scan.png "Harbor 手動觸發掃描示意圖")

透過以上設定，就能將 Trivy 整合到 Harbor 的映像檔管理流程中，讓映像檔在推送後自動接受安全檢查，減少人工檢查的成本，也能更早發現映像檔中潛在的安全漏洞。