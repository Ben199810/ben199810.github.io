---
title: "使用 Elastic Data Streams 自動化管理 Index 生命週期"
date: 2026-01-21T11:45:37+08:00
draft: false
tags: ["elastic"]
description: "透過 Elastic Data Streams 與 ILM 策略，自動化滾動與清理日誌資料，解決磁碟空間不足的問題。"
---

## 前言 🔖

Elasticsearch 是一套強大的搜尋與分析引擎，廣泛應用於日誌管理與資料分析等場景。然而，隨著系統運行時間拉長，我們經常會遇到 VM 磁碟空間不足的問題，因此必須妥善規劃日誌的保留週期與清理機制。

常見的做法有兩種：一是在 VM 上設定排程任務（Cron Job），定期手動刪除過期的 Index；二是直接利用 Elasticsearch 內建的 Data Streams 功能，自動化管理資料的生命週期。本篇文章將介紹如何透過後者來優雅地管理日誌資料。

## Data Streams 簡介 📃

Data Streams 是 Elasticsearch 中專為「只能附加（Append-only）」的時間序列資料（如日誌、事件、指標）所設計的功能。它能將持續寫入的資料自動切分到多個底層 Index（Backing Indices）中，並對外提供單一的資源名稱供讀寫使用。搭配生命週期策略，系統就能自動執行滾動（Rollover）與刪除舊資料，大幅降低維運負擔。

接下來，我們將透過四個步驟完成設定。

## 步驟一：建立 Lifecycle Policy 🛠️

首先，我們需要建立一個 Index Lifecycle Management (ILM) 策略，用來定義資料何時該切分新檔、何時該刪除。以下範例設定當單一主分片（Primary Shard）達到 50GB 或建立滿 7 天時自動滾動，並在資料滿 30 天後自動刪除：

```json
PUT _ilm/policy/my-lifecycle-policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_primary_shard_size": "50gb",
            "max_age": "7d"
          }
        }
      },
      "delete": {
        "min_age": "30d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}

```

如果公司內部有設定 Elasticsearch 的 API Domain，也可以直接透過 curl 指令呼叫 API 建立：

```bash
curl -X PUT "https://your-api-domain/_ilm/policy/my-lifecycle-policy" \
  -H 'Content-Type: application/json' \
  -d '{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_primary_shard_size": "50gb",
            "max_age": "7d"
          }
        }
      },
      "delete": {
        "min_age": "30d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}'

```

## 步驟二：建立 Component Template 🔧

接著，我們需要建立 Component Template 來定義 Index 的設定（Settings）與欄位映射（Mappings）。將兩者拆開建立的好處是未來可以重複套用到不同的 Template 中：

```json
PUT _component_template/my-logs-settings
{
  "template": {
    "settings": {
      "index.lifecycle.name": "my-lifecycle-policy", // 綁定剛剛建立的 ILM 策略
      "index.codec": "best_compression"             // 啟用高壓縮比以節省磁碟空間
    }
  }
}

PUT _component_template/my-logs-mappings
{
  "template": {
    "mappings": {
      "properties": {
        "@timestamp": { "type": "date" }, // Data Stream 強制要求必須包含 @timestamp 欄位
        "message": { "type": "text" }
      }
    }
  }
}

```

## 步驟三：建立 Index Template 📂

完成組件後，我們建立一個 Index Template，將剛才的設定組合起來並啟用 Data Stream 功能：

```json
PUT _index_template/my-logs-template
{
  "index_patterns": ["logs-my-app-*"], // 符合此命名模式的寫入請求將自動建立為 Data Stream
  "data_stream": {},                  // 啟用 Data Stream 功能
  "composed_of": [ "my-logs-settings", "my-logs-mappings" ],
  "priority": 500                     // 建議設為大於 200，避免與系統內建範本衝突
}

```

建立完成後，可以前往 Kibana 的 Index Management 頁面，確認 my-logs-template 是否已正確建立，如下圖所示：

![Index Template 範例](/img/elastic/data-streams/template_example.png "Index Template 範例")

### 補充說明 ⭐️

composed_of 屬性主要用來模組化管理多個 Component Template。如果結構單純，你也可以省略步驟二，直接將 settings 與 mappings 寫進 Index Template 裡。

## 步驟四：測試與驗證 Data Stream 🚀

前置作業完成後，就可以開始寫入資料進行測試了。你可以使用任何 Log Agent 工具（如 Filebeat、Fluentd 等），將包含 @timestamp 的日誌寫入符合模式的名稱（例如 logs-my-app-prod）。

當第一筆資料寫入時，Elasticsearch 會自動建立名為 logs-my-app-prod 的 Data Stream，並開始依據 ILM 策略進行管理。下圖為成功從 Server 收集日誌並寫入 Data Stream 的畫面：

![Data Stream 日誌寫入範例](/img/elastic/data-streams/logs_index.png "Data Stream 日誌寫入範例")

### 補充說明 ⭐️

Data Stream 實際儲存資料的底層 Index 預設為隱藏狀態，且命名規則為 .ds-<data-stream>-<yyyy.MM.dd>-<generation>（例如 .ds-logs-my-app-prod-2026.01.21-000001）。若想在 Kibana 的 Index 列表中檢視它們，記得勾選 Include hidden indices 選項。

## 結語📝

透過 Elastic 的 Data Streams 搭配 ILM 策略，我們能以極低的維護成本自動化管理日誌的生命週期，不僅解決了磁碟空間爆滿的隱憂，也讓整體系統架構更加穩定。希望這篇文章能幫助你快速上手 Data Streams！

## 參考文獻📚

- [Elastic 官方文件 - Data Streams](https://www.elastic.co/docs/manage-data/data-store/data-streams)
- [Elastic 官方文件 - Set up a data stream](https://www.elastic.co/docs/manage-data/data-store/data-streams/set-up-data-stream)
