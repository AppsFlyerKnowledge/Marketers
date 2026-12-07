---
title: Data Locker - 云存储工具设置说明
metadata:
  keywords:
    - Advertisers
    - Marketers
    - Data Locker
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-rona-einat
    - Marketers
    - Data Locker
  created_at: '2021-02-10T17:35:25Z'
  edited_at: '2026-12-03T13:19:47Z'
  id: 360017603577
  locale: zh-cn
  section: Data Locker
  section_id: 6550945728657
  url: https://support.appsflyer.com/hc/zh-cn/articles/360017603577
---
> **概览**：配置 GCS、AWS、BigQuery 或 Snowflake 云服务，以接收来自 Data Locker 的数据。

通过 Data Locker，您可以将数据实时传输到自己选择和管理的存储解决方案中，包括存储桶（bucket）和数据仓库。请按照以下任一流程配置您的云服务。

<div id="bucket-cloud-storage" />

## 存储桶云存储

<div id="gcs-storage" />

<Accordion title="GCS 存储">

开始前，请注意以下事项：

* 本节所述流程必须由您的 Google Cloud 管理员执行。
* 在数据写入存储桶的25小时之后，您可以将相关文件从 Data Locker 中删除，在此之前，请勿删除这些文件。

**GCS 管理员须知**

Data Locker 是 AppsFlyer 的一种解决方案，用于将数据流式传输到存储。

**配置要求**

* 创建一个供 Data Locker 专用的 GCS 存储桶。「专用」是指没有其他服务向该存储桶写入数据。
* 建议的存储桶名称：`af-datalocker`。
* 按照以下流程为 Data Locker 授予权限。

**为 Data Locker 授予权限：**

执行以下流程时，请将 `data-locker-example` 替换为您之前为 Data Locker 创建的存储桶名称。

1. 登录 GCS 控制台。
2. 前往**存储** > **存储浏览器**。

   <Image align="center" alt="mceclip0.png" src="https://files.readme.io/933df60c2073a7eba97429f3cf95967ae04513a50a14e8c22ec9ee0a94f480d7-360016875898.png" />
3. 选择您之前创建的存储桶，例如 `data-locker-example`。
4. 前往**权限**选项卡。
5. 点击 **+添加**。  
   「添加成员」窗口会随即打开。
6. 请按如下方式完成：
   1. 在**新成员**字段中粘贴以下代码片段。

      ```http
      af-data-delivery@af-raw-data.iam.gserviceaccount.com
      ```
   2. 在**选择角色**中，选择**云存储** > **存储对象管理员**。

      <Image align="center" alt="mceclip0.png" src="https://files.readme.io/925501e1f16f4276d4a7aa0be8a78c94057fbdf07d48929e55bafe489f01cd42-360017059798.png" />
7. 点击**保存**。

</Accordion>

<div id="aws-storage" />

<Accordion title="AWS 存储">

开始前，请注意以下事项：

* 本节中的操作必须由您的 AWS 账户管理员完成。
* 文件写入 Data Locker 至少 25 小时后，您才可以将其删除。请勿在此之前删除这些文件。

**AWS 账户管理员须知**

Data Locker 是 AppsFlyer 的解决方案，用于将数据流式传输到存储空间。

**配置要求**

* 创建名为 af-datalocker-mybucket. 的 AWS 存储桶。存储桶名称必须包含前缀 af-datalocker-。后缀可自定义。
* 建议使用 af-datalocker-yyyy-mm-dd-hh-mm-free-text。其中，yyyy-mm-dd-hh-mm 表示当前日期和时间；您可以在后面添加任意文本，如下图所示。

**AWS 控制台界面**

<Image align="center" alt="MyBucket.jpg" src="https://files.readme.io/b8a16d185279200026388e146cfb3eb03ae3c7737ac26da3aa0d116a0cf9c078-4403551836305.jpg" />

创建存储桶后，请按以下步骤向 AppsFlyer 授予权限。

**要创建存储桶并向 AppsFlyer 授予权限，请执行以下操作：**

1. 登录 AWS 控制台。
2. 前往 S3 服务。
3. **请按以下步骤创建存储桶**：
   1. 点击 **创建存储桶**。
   2. 按以下要求填写**存储桶名称**：以 `af-datalocker-` 开头，再按前文所述添加任意其他文本。
   3. 选择一个[受支持的 AWS 区域](#支持的-aws-区域)。
   4. 点击 **创建存储桶。**
4. **向 AppsFlyer 授权的方式如下：**
   1. 选择相关存储桶。
   2. 前往**权限**选项卡。
   3. 在**存储桶策略**部分，点击**编辑**。   
      存储桶策略窗口随即打开。
   4. 将以下代码片段粘贴到该窗口中。

      ```json
      {
        "Version": "2012-10-17",
        "Statement": [
          {
            "Sid": "AF_DataLocker_Direct",
            "Effect": "Allow",
            "Principal": {
              "AWS": "arn:aws:iam::195229424603:user/product=datalocker__envtype=prod__ns=default"
            },
            "Action": [
              "s3:GetObject",
              "s3:ListBucket",
              "s3:DeleteObject",
              "s3:PutObject"
            ],
            "Resource": [
              "arn:aws:s3:::af-datalocker-my-bucket",
              "arn:aws:s3:::af-datalocker-my-bucket/*"
            ]
          }
        ]
      }
      ```
5. 在代码片段中，将 `af-datalocker-my-bucket` 替换为您创建的存储桶名称。
6. 【可选】为 KMS 加密存储桶添加支持。为此，请在**密钥策略**部分选择**切换到策略视图**，然后将以下代码片段粘贴到**Statement 数组中。**

   ```json
   {
         "Sid": "Allow use of the key",
         "Effect": "Allow",
         "Principal": {
             "AWS": "arn:aws:iam::195229424603:user/product=datalocker__envtype=prod__ns=default"
         },
         "Action": "kms:GenerateDataKey*",
         "Resource": "*"
     }
   ```
7. 点击**保存更改**。
8. 完成<Anchor target="_blank" href="/marketers/zh/docs/data-locker-for-marketers#data-locker报告设置">Data Locker 设置流程。</Anchor>

<div id="supported-aws-regions" />

#### **支持的 AWS 区域**

Data Locker 支持以下 AWS 区域：

* 亚太地区（东京）：`ap-northeast-1`
* 亚太地区（首尔）：`ap-northeast-2`
* 亚太地区（孟买）：`ap-south-1`
* 亚太地区（新加坡）：`ap-southeast-1`
* 亚太地区（悉尼）：`ap-southeast-2`
* 加拿大（中部）：`ca-central-1`
* 欧盟（法兰克福）：`eu-central-1`
* 欧盟（爱尔兰）：`eu-west-1`
* 欧盟（伦敦）：`eu-west-2`
* 南美洲（圣保罗）：`sa-east-1`
* 美国东部（北。弗吉尼亚州）：`us-east-1`
* 美国东部（俄亥俄州）：`us-east-2`
* 美国西部（北。加利福尼亚州）：`us-west-1`
* 美国西部（俄勒冈州）：`us-west-2`

</Accordion>

<div id="beta--azure-storage" />

<Accordion title="Azure 存储账户">

开始前，请注意以下事项：

* 本节所述流程必须由您的 Azure Cloud 账户管理员执行。
* 文件写入后至少等待 25 小时，才能从 Data Locker 中删除。在此之前请勿删除这些文件。

**Azure 账户管理员须知**

Data Locker 是 AppsFlyer 的解决方案，用于将数据流式传输到您的存储账户。

**为 Data Locker 配置存储账户：**

1. 在 Azure 门户中，前往 [Azure 存储账户](https://portal.azure.com/#view/HubsExtension/BrowseResource/resourceType/Microsoft.Storage%2FStorageAccounts)。然后点击 <Image alt="predict_dashboard_plus_symbol.png" src="https://files.readme.io/b1840af83471c0604056a2045752f6d74603a83f371bf89c511e9b53f7e8f218-23044529420305.png" width="18px" />**Create**，创建用于获取 AppsFlyer 数据的存储账户。
2. 在 **Basic** 选项卡 **> Project details,** 中，从下拉菜单中选择：
   1. A **订阅**。
   2. A**资源组**。  
      可选：如果尚无资源组，请点击**新建**，创建资源组。
3. 在**实例详细信息**下：
   1. 输入**存储账户名称。**
   2. 从下拉菜单中选择**地区**。
4. 点击 **下一步：高级 >**
5. 在**安全** 选项卡中，选择 **启用分层命名空间。**
6. 点击**查看 > 创建**。
7. 部署完成后，返回[Azure 存储账户](https://portal.azure.com/#view/HubsExtension/BrowseResource/resourceType/Microsoft.Storage%2FStorageAccounts)页面，选择刚创建的账户。
8. 前往**访问密钥**，复制**存储账户名称**和其中一个**密钥**。
9. 前往 **存储浏览器 > Blob 容器**，点击 <Image alt="predict_dashboard_plus_symbol.png" src="https://files.readme.io/b1840af83471c0604056a2045752f6d74603a83f371bf89c511e9b53f7e8f218-23044529420305.png" width="18px" />**添加容器。**
   1. 为新容器输入 **名称**。
   2. 点击**创建。**
10. 启用后，在 AppsFlyer 中前往 <Anchor target="_blank" href="https://hq1.appsflyer.com/datalocker/overview">**Data Locker**</Anchor> **> <Image alt="predict_dashboard_plus_symbol.png" src="https://files.readme.io/b1840af83471c0604056a2045752f6d74603a83f371bf89c511e9b53f7e8f218-23044529420305.png" width="18px" />新建连接**。
11. 在新连接创建窗口中：
    1. 为新连接命名。
    2. 选择 **Azure Blob**。
    3. 在 **存储桶名称** 字段中输入您的 Azure **存储桶名称**（即您在步骤 9 中创建的名称）。
    4. 输入您在步骤 8 中复制的**存储账户名称**。
    5. 输入您在步骤 8 中复制的**密钥**。
    6. 点击**测试连接**。
    7. **保存。**

</Accordion>

<div id="yandex" />

<Accordion title="【beta】Yandex Cloud 存储">

开始前，请注意以下事项：

* 本节中的操作必须由您的 Yandex Cloud 管理员执行。
* 文件写入 Data Locker 至少 25 小时后，您才能将其删除。请勿在此之前删除这些文件。

**Yandex 账户管理员须知**

Data Locker 是 AppsFlyer 用于将数据流式传输至存储空间的解决方案。

**创建存储桶并向 Data Locker 授予权限：**

1. 在 <Anchor target="_blank" href="https://console.cloud.yandex.com/">Yandex Cloud 控制台</Anchor>中，前往**服务账户**选项卡，然后点击**创建服务账户**。
2. 为该服务账户命名，例如 `af-datalocker`。
3. 为服务账户创建静态访问密钥。在该服务账户中：
   1. 点击 **创建新密钥**。
   2. 选择 **创建静态访问密钥**。
   3. 保存**密钥 ID**和**密钥**。
4. 向新建的服务账户授予 **storage.editor** 权限。
   1. 在存储桶设置中，前往**访问权限绑定**，然后点击**分配绑定**。
   2. 为您新建的服务账户添加 **storage.editor** 角色，然后点击 **保存**。
5. 联系您的 AppsFlyer CSM，请其在 Data Locker 中启用 Yandex。
6. 启用后，在<Anchor target="_blank" href="/marketers/zh/docs/data-locker-for-marketers#set-up-data-locker">配置 Data Locker</Anchor>时使用密钥 ID 和密钥。

</Accordion>

<div id="data-warehouse-cloud-storage" />

## 云端数据仓库

<div id="bigquery" />

<Accordion title="BigQuery">

本节所述操作必须由您的 BigQuery 管理员执行。

**BigQuery 账户管理员须知**

Data Locker 是 AppsFlyer 提供的一种解决方案，用于将数据实时传输到您的存储工具中。

**配置要求**

* 创建 BigQuery 数据集

**创建 BigQuery 数据集：**

1. 在 BigQuery 中创建项目，或使用现有项目。
2. 在该项目中，点击**CREATE DATASET**。 ![GCSCreateDataSEt_1_.png](https://files.readme.io/702b81dcff4185ce98ad82afd0a9b545f99ef49e3f6292709f3b00330821472c-4405548469521.png)
3. 为该数据集设置一个合适的 ID。

   <div id="note" />

   > 📘 **注意**
   >
   > 确保目标项目或数据集已关联有效的计费账号。如果没有计费账号，Data Locker 将无法在 BigQuery 目标位置中创建表或向表写入数据，连接设置过程也可能失败。

4. 授予 AppsFlyer 访问该数据集的权限。<Anchor target="_blank" href="https://cloud.google.com/bigquery/docs/control-access-to-resources-iam#grant_access_to_a_resource">查看 BigQuery 操作说明</Anchor>
   * 在 **添加主体** 部分，使用以下 AppsFlyer 用户：[datalocker-bq-admin-prod@datalocker-bq-prod.iam.gserviceaccount.com](mailto:datalocker-bq-admin-prod@datalocker-bq-prod.iam.gserviceaccount.com)
   * 在 **分配角色** 部分，选择 BigQuery Data Editor。
5. 根据需要完成其余设置。

</Accordion>

<div id="snowflake" />

<Accordion title="Snowflake">

将 Data Locker 连接到您的 Snowflake 账户。这样，数据会发送到 Snowflake，并且仍可在您选择的云存储中使用。

**BI 开发者注意事项**

* 数据时效性与存储桶中提供的数据时效性相同。
* 数据的表和列结构与直接从 Data Locker 存储桶获取的数据等同。
* 向 Snowflake 共享中添加数据行时，`_ingestion_time` 列会按系统本地时区（而非 UTC）填入时间。为确保数据行的唯一性，并避免重复录入同一行数据，请执行以下操作：
  1. 为每个已录入的表保存其 `max_ingestion_time`。
  2. 每次运行数据录入流程时，仅录入满足 `_ingestion_time > max_ingestion_time` 条件的数据行

请按以下步骤将 Snowflake 连接到 Data Locker。

<div id="snowflake-connector-procedures" />

#### **Snowflake 连接器操作步骤**

**获取您的 Snowflake 账户 ID 和区域**：

1. 在 Snowflake 中，<Anchor target="_blank" href="https://docs.snowflake.com/en/user-guide/connecting.html#logging-in-using-the-web-interface">登录您的 Snowflake 账户</Anchor>。
2. 在菜单栏中，选择您的名称。  
   界面会显示您的账户 ID 和地区信息。

   <Image align="center" alt="Snowflake 账户详情" src="https://files.readme.io/6f508a5c2c6cd5dd84dd2639c73e62ff819e0a06ea3323d7a999a6b4fc717009-40394499797393.png" width="875px" />

**请按以下方式将 Data Locker 连接到 Snowflake**：

1. 在 AppsFlyer 中，前往 **报告** > **Data Locker**。
2. 选择 Snowflake。
3. 使用您之前从 Snowflake 获取的信息，输入 Snowflake 地区和账户定位符。
4. 点击**保存**。

**要在 Snowflake 中根据共享创建数据库**：

1. 在 Snowflake 中，<Anchor target="_blank" href="https://docs.snowflake.com/en/user-guide/connecting.html#logging-in-using-the-web-interface">登录您的 Snowflake 账户</Anchor>。
2. 将角色切换为 **Accountadmin**。参阅 <Anchor target="_blank" href="https://docs.snowflake.com/en/user-guide/data-share-consumers.html#creating-a-database-from-a-share">从共享创建数据库</Anchor>。
3. 选择 **Shares**。
4. 选择 AppsFlyer 共享，例如 APPSFLYER\_ACC\_XXX\_DATA\_LOCKER。
5. 点击 **从安全共享创建数据库，然后填写所需信息。**。**注意**！由于共享数据库中的数据仅在有限时间内可用（目前为 14 天），因此您必须将共享数据库中的数据加载到您的表中。
6. 请在您的数据库中查看导入的表单。这些表单的名称和结构与 Data Locker 存储桶中的对应内容相同。

</Accordion>

<div id="traits-and-limitations" />

## 特性与限制

| 特性 | 描述 |
| --- | --- |
| AppsFlyer 云连接 | 报告无法以未压缩格式存储 |
| BigQuery 数据集位置更改 | 如果您更改了 BigQuery 中的数据集位置，需要在 AppsFlyer 中重新保存连接。由于无需更改 AppsFlyer 连接设置中的配置，**保存** 按钮处于禁用状态。如需启用该按钮，请先临时更改一项设置并保存连接，然后将设置改回原样，再次保存连接。 |
| Snowflake 支持的区域 | **AWS 支持的区域：**<ul><li>us-east-1</li><li>us-east-2</li><li>us-west-2</li><li>eu-west-1</li><li>eu-west-2</li><li>eu-west-3</li><li>eu-central-1</li><li>eu-north-1</li><li>ca-central-1</li><li>sa-east-1</li><li>ap-south-1</li><li>ap-southeast-1</li><li>ap-southeast-2</li><li>ap-northeast-1</li><li>ap-northeast-2</li><li>ap-northeast-3</li></ul>**Azure 支持的区域：**<ul><li>australia-east</li><li>east-us-2</li><li>美国中部</li><li>美国中南部</li><li>西欧</li><li>美国西部 2</li></ul>**GCP 支持的区域：**<ul><li>支持有限。请联系 AppsFlyer 支持团队，确认您所在区域是否可用。</li></ul> |

<div data-zendesk-anchors="bucket-cloud-storage=%E5%AD%98%E5%82%A8%E6%A1%B6%E4%BA%91%E5%AD%98%E5%82%A8 h_01HE2SPKYZWFXA63YD5NK4KJRD=%E5%AD%98%E5%82%A8%E6%A1%B6%E4%BA%91%E5%AD%98%E5%82%A8 h_01HE2SPKYZM9QQCGFN86J7FNDY=gcs-storage h_01HE2SPKYZK4F9E22MG3K8SJE8=aws-storage supported-aws-regions=%E6%94%AF%E6%8C%81%E7%9A%84-aws-%E5%8C%BA%E5%9F%9F h_01J2DSZ4NVVMTTNSXP2Z9DAS0Q=%E6%94%AF%E6%8C%81%E7%9A%84-aws-%E5%8C%BA%E5%9F%9F %5Bbeta%5D-azure-storage=beta--azure-storage h_01HE2SRAJA94R8ZKHRBEFNKX8D=beta--azure-storage h_01HE2SPKYZXAXMKPH5DQV40X1W=yandex data-warehouse-cloud-storage=%E4%BA%91%E7%AB%AF%E6%95%B0%E6%8D%AE%E4%BB%93%E5%BA%93 h_01HE2SPKYZ77X8WP9ZNRB1D05B=%E4%BA%91%E7%AB%AF%E6%95%B0%E6%8D%AE%E4%BB%93%E5%BA%93 h_01HE2SPKYZMNW776CZRZAFVV5H=bigquery h_01JXQM7DAHD40DJYERY106H826=%E6%B3%A8%E6%84%8F h_01HE2SPKYZC3W4G3YXFM10H9D3=snowflake snowflake-connector-procedures=snowflake-%E8%BF%9E%E6%8E%A5%E5%99%A8%E6%93%8D%E4%BD%9C%E6%AD%A5%E9%AA%A4 h_01HE2SPKYZ11B1MJYX2HRCS07D=snowflake-%E8%BF%9E%E6%8E%A5%E5%99%A8%E6%93%8D%E4%BD%9C%E6%AD%A5%E9%AA%A4 traits-and-limitations=%E7%89%B9%E6%80%A7%E4%B8%8E%E9%99%90%E5%88%B6 h_01J6S6HS0H0M6GQ81WGZ3XT0P9=%E7%89%B9%E6%80%A7%E4%B8%8E%E9%99%90%E5%88%B6 h_01KYVRP8CVMD01EZY5561W2RCJ=%E7%89%B9%E6%80%A7%E4%B8%8E%E9%99%90%E5%88%B6" />
