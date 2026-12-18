---
title: 設定服務
description: 瞭解如何在雲端基礎結構上設定Adobe Commerce使用的服務，例如MySQL、Redis和Elasticsearch。
feature: Cloud, Configuration, Services
exl-id: ddf44b7c-e4ae-48f0-97a9-a219e6012492
last-update: 2026-09-01
TQID: 'https://experienceleague.adobe.com/qvCjqNc8E9QGme-zM42vMg-kb1WjwTlWUqjbm-NI2bg'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 5a951749-fac9-5bc7-9a98-ebe4ff066437
    internal-label: Cloud
  - id: da76473c-f99b-5ad0-9b14-896aed473f8a
    internal-label: Services
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 0cc9fc7a7e7c02d42104727aa3fb3dd4430f0888
workflow-type: tm+mt
source-wordcount: '1229'
ht-degree: 0%
---
# 設定服務

`services.yaml`檔案定義Adobe Commerce在雲端基礎結構上支援及使用的服務，例如MySQL、Redis或Valkey，以及Elasticsearch或OpenSearch。 您不需要訂閱外部服務提供者。

>[!NOTE]
>
>`.magento/services.yaml`檔案是在您專案的`.magento`目錄中本機管理的。 在部署期間，雲端基礎結構上的Adobe Commerce會使用此設定，為目標環境布建支援的服務。 `.magento`目錄會在部署後從遠端伺服器移除，因此部署的環境中不存在`services.yaml`。

部署指令碼使用`.magento`目錄中的組態檔，以設定的服務布建環境。 如果服務包含在`.magento.app.yaml`檔案的[`relationships`](../application/properties.md#relationships)屬性中，您的應用程式便可使用它。 `services.yaml`檔案包含&#x200B;_型別_&#x200B;和&#x200B;_磁碟_&#x200B;值。 服務型別定義服務&#x200B;_名稱_&#x200B;和&#x200B;_版本_。

`.magento/services.yaml`中的服務組態與`composer.json`中定義的PHP和Composer套件相依性不同，且鎖定在`composer.lock`中。

## 套用服務變更的位置

變更服務設定會讓部署在環境中布建更新的服務，進而影響下列環境：

- 所有入門環境，包括生產`master`
- Pro整合環境

{{$include /help/_includes/pro-services-support.md}}

## 預設與支援的服務

雲端基礎結構上的Adobe Commerce支援以下服務，這些服務可針對您的專案進行設定：

- [ActiveMQ](activemq.md)
- [MySQL](mysql.md)
- [Redis](redis.md)或[Valkey](valkey.md)
- [RabbitMQ](rabbitmq.md)
- [Elasticsearch](elasticsearch.md)
- [OpenSearch](opensearch.md)

>[!NOTE]
>[在可用的版本](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/configure/service/rabbitmq#upgrading-the-rabbitmq-service)之間依序升級RabbitMQ。 例如，請勿直接從3.9升級至4.1。
>
>為了確保升級至新版本後，在RabbitMQ中重新建立自訂訊息佇列，請觸發完整部署。

## 檢視已設定的服務和版本

您可以在目前的範本[`services.yaml`檔案](https://github.com/magento/magento-cloud/blob/master/.magento/services.yaml)中檢視範例服務定義和磁碟值。 實際的預設和支援服務版本取決於您的Adobe Commerce版本和目前的雲端範本。

下列範例顯示`services.yaml`組態檔中的服務定義：

```yaml
mysql:
    type: mysql:11.8
    disk: 5120

cache:
    type: valkey:9.0

opensearch:
    type: opensearch:3  # minor version not required; uses latest
    disk: 1024

rabbitmq:
    type: rabbitmq:4.3
    disk: 1024

activemq-artemis:
    type: activemq-artemis:2.42
    disk: 1024
```

## 服務值

提供服務識別碼和服務型別組態`type: <name>:<version>`。 如果服務使用永久儲存體，則必須提供磁碟值。

使用以下格式：

```yaml
<service-id>:
    type: <name>:<version>
    disk: <value-MB>
```

### `service-id`

`service-id`值會識別專案中的服務。 您只能使用小寫字母數字字元： `a`到`z`和`0`到`9`，例如`valkey`。

此&#x200B;_service-id_&#x200B;值用於`.magento.app.yaml`組態檔的[`relationships`](../application/properties.md#relationships)屬性：

```yaml
relationships:
    valkey: "valkey:valkey"
```

您可以為每種服務型別的多個執行個體命名。 例如，您可以使用多個Valkey例項，一個用於工作階段，一個用於快取。

```yaml
valkey:
    type: valkey:<version>

valkey2:
    type: valkey:<version>
```

重新命名`services.yaml`檔案中的服務：

- 使用您指定的新名稱建立服務之前的現有服務。
- 服務的所有現有資料都會被移除。 Adobe建議您[先備份您的Starter環境](../storage/snapshots.md)，然後再變更現有服務的名稱。

### `type`

`type`值指定服務名稱和版本。 例如：

```yaml
mysql:
    type: mysql:10.4
```

### `disk`

`disk`值指定要配置給服務的永久磁碟儲存大小（以MB為單位）。 使用永久儲存體的服務（例如MySQL）必須提供磁碟值。 使用記憶體而非永久儲存體的服務（例如Valkey）不需要磁碟值。

```yaml
mysql:
    type: mysql:10.4
    disk: 5120
```

目前每個專案的預設儲存容量為5 GB或5120 MB。 您可以在應用程式及其每項服務之間分配此金額。

## 服務關係

在雲端基礎結構專案的Adobe Commerce中，在`.magento.app.yaml`檔案中設定的服務[關係](../application/properties.md#relationships)會決定哪些服務可供您的應用程式使用。

您可以從[`$MAGENTO_CLOUD_RELATIONSHIPS`](../environment/variables-cloud.md)環境變數擷取所有服務關係的設定資料。 設定資料包括服務名稱、型別和版本，以及任何必要的連線詳細資訊，例如連線埠號碼和登入認證。

### 驗證來自您本機開發環境的關係

1. 從您的本機開發環境中，顯示使用中環境的關係。

   ```bash
   magento-cloud relationships
   ```

1. 確認回應中的`service`和`type`。 回應會提供連線資訊，例如IP位址和連線埠號碼。

   >縮寫的範例回應

   ```yaml
   valkey:
       -
   ...
           type: 'valkey:8.0'
           port: 6379
   opensearch:
       -
   ...
           type: 'opensearch:3'
           port: 9200
   database:
       -
   ...
           type: 'mysql:11.8'
           port: 3306
   ```

### 驗證遠端環境中的關係

1. 使用SSH登入遠端環境。

1. 列出在環境中設定的所有服務的關係設定資料。

   ```bash
   echo $MAGENTO_CLOUD_RELATIONSHIPS | base64 -d | json_pp
   ```

   或者，使用下列`ece-tools`命令檢視關係：

   ```bash
   php ./vendor/bin/ece-tools env:config:show services
   ```

1. 確認回應中的`service`和`type`。 回應會提供連線資訊，例如IP位址、連線埠號碼，以及必要的使用者名稱和密碼認證。

## 服務版本

在雲端基礎結構上部署和測試的版本，會決定雲端基礎結構上Adobe Commerce的服務版本和相容性支援，這有時與Adobe Commerce內部部署支援的版本不同。 請參閱&#x200B;_安裝_&#x200B;指南中的[系統需求](https://experienceleague.adobe.com/zh-hant/docs/commerce-operations/installation-guide/system-requirements)，以取得Adobe已針對特定Adobe Commerce和Magento Open Source版本測試的協力廠商軟體相依性清單。

### 軟體EOL檢查

在部署程式期間，`ece-tools`套件會根據每個服務的生命週期結束(EOL)日期檢查已安裝的服務版本。

- 如果服務版本在EOL日期後的三個月內，部署記錄中會顯示通知。
- 如果EOL日期是過去，則會顯示警告通知。

為維護商店安全性，請在已安裝軟體版本到達EOL之前更新這些版本。 您可以在[ece-tools&#39; `eol.yaml`檔案](https://github.com/magento/ece-tools/blob/develop/config/eol.yaml)中檢閱EOL日期。

### 移轉至OpenSearch

{{elasticsearch-support}}

若為Adobe Commerce 2.4.4版或更新版本，請參閱[設定OpenSearch服務](opensearch.md)。

## 變更服務版本

您可以升級已安裝的服務版本，使其與雲端環境中部署的Adobe Commerce版本相容。

您無法直接將已安裝服務的服務版本降級。 不過，您可以建立具有所需版本的服務。 請參閱[降級服務版本](#downgrade-version)。

### 升級已安裝的服務版本

您可以更新`services.yaml`檔案中的服務組態來升級已安裝的服務版本。

>[!IMPORTANT]
>
>在雲端基礎結構上的Adobe Commerce上，您無法直接將MariaDB從10.4版升級至11.4版。 首先從10.4升級至10.11，然後從10.11升級至11.4。 第一次升級使用`type: mysql:10.11`，第二次升級使用`type: mysql:11.4`。 等待每個部署完成，然後[驗證服務版本](#service-relationships)，再繼續下一次升級。

1. 變更`.magento/services.yaml`檔案中服務的[`type`](#type)值：

   > 原始服務定義

   ```yaml
   mysql:
       type: mysql:11.8
       disk: 2048
   ```

   > 已更新服務定義

   ```yaml
   mysql:
       type: mysql:12.3
       disk: 5120
   ```

1. 新增、提交和推送您的程式碼變更。

   ```bash
   git add .magento/services.yaml
   ```

   ```bash
   git commit -m "Upgrade MySQL from MariaDB 11.8 to 12.3."
   ```

   ```bash
   git push origin <branch-name>
   ```

### 降級版本

您無法直接降級已安裝的服務。 您有兩個選項：

1. 以新版本重新命名現有服務，移除現有服務和資料，並新增新服務和資料。

1. 建立服務並儲存現有服務的資料。

當您變更服務版本時，您必須更新`services.yaml`檔案中的服務組態，並更新`.magento.app.yaml`檔案中的關聯性。

#### 重新命名現有服務以降級服務版本

1. 重新命名`.magento/services.yaml`檔案中的現有服務並變更版本。

   >[!WARNING]
   >
   >重新命名現有服務會取代現有服務並刪除所有資料。 如果您需要保留資料，請建立服務，而非重新命名現有服務。

   例如，若要將&#x200B;_mysql_&#x200B;服務的MariaDB版本從10.4版降級為10.3版，請變更現有的&#x200B;_service-id_&#x200B;和&#x200B;_type_&#x200B;組態。

   > 原始`services.yaml`定義

   ```yaml
   mysql:
       type: mysql:10.4
       disk: 5120
   ```

   > 新`services.yaml`定義

   ```yaml
   mysql2:
        type: mysql:10.3
        disk: 5120
   ```

1. 更新`.magento.app.yaml`檔案中的關聯性。

   > 原始`.magento.app.yaml`設定

   ```yaml
   relationships:
       database: "mysql:mysql"
   ```

   > 已更新`.magento.app.yaml`設定

   ```yaml
   relationships:
       database: "mysql2:mysql"
   ```

1. 新增、提交和推送您的程式碼變更。

#### 藉由建立服務來降級服務

1. 將服務定義新增至具有降級版本規格的專案的`services.yaml`檔案。 請參閱下列範例中的&#x200B;_mysql2_：

   > services.yaml

   ```yaml
   mysql:
       type: mysql:10.4
       disk: 5120
   mysql2:
       type: mysql:10.3
       disk: 5120
   ```

1. 若要使用新服務，請變更`.magento.app.yaml`檔案中的關係組態。

   > 原始`.magento.app.yaml`設定

   ```yaml
   relationships:
       database: "mysql:mysql"
   ```

   > 新`.magento.app.yaml`設定

   ```yaml
   relationships:
       database: "mysql2:mysql"
   ```

1. 新增、提交和推送您的程式碼變更。

<!-- Last updated from includes: 2026-09-01 10:27:54 -->
