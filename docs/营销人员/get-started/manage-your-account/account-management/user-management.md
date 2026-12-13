---
title: 用户管理
metadata:
  keywords:
    - Advertisers
    - Marketers
    - Platform essentials
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roy-negri
    - Marketers
    - Platform essentials
  created_at: '2021-10-17T11:54:49Z'
  edited_at: '2026-11-29T08:56:17Z'
  id: 4409128270481
  locale: zh-cn
  section: Account management
  section_id: 6551191075473
  url: https://support.appsflyer.com/hc/zh-cn/articles/4409128270481
---
> **概览：** 本文主要讲解了创建和管理您账户中的 AppsFlyer 用户，并为他们分配访问功能、应用和数据的权限。

<div id="overview" />

## 数据总览

AppsFlyer 账户支持多个用户，并且每个用户的权限都可单独管理。每个账户的用户数量上限取决于您订阅的套餐。

每个用户的权限分为以下 3 个主要维度：

* **角色**（访问功能和执行操作的能力）
* **应用访问权限**：适用于现有应用和未来新增应用
* **数据访问权限**：按媒体渠道和地理位置划分
  * 重要提示！如果用户对媒体渠道和地理位置的数据访问权限受限（媒体渠道和地理位置），则无法使用部分 AppsFlyer 数据面板和功能。详情请见[数据面板和功能列表](#dashboard-and-feature-availability-for-users-with-limited-media-sourcegeo-access)。

这些维度中的权限彼此独立分配。也就是说，您可以为用户分配一个具备广泛功能权限的**角色**，但仅允许其在一组严格限定的**应用、媒体渠道和地理位置范围内**使用这些功能。 唯一的例外是下文所述的 [管理员角色](#管理员)，该角色拥有对所有功能、应用、媒体渠道和地理位置的访问权限。

管理员可以[将用户添加到多个账户](#multiple-accounts)，方便用户在账户之间切换。

<div id="user-management-page" />

## 用户管理页面

**进入用户管理页面，请按以下步骤操作：**

* 在顶部栏中，打开账户菜单（电子邮件地址下拉菜单）> **用户管理**。

<Image align="center" alt="user-management-page.jpg" src="https://files.readme.io/0ca6dd472b6f50bfde693bba9c131ce9454dc1df90e3a0fb029e2e05b2330db4-31780969019665.jpg" />

<div id="users-tab" />

<Accordion title="用户选项卡">

**用户**选项卡会以表格形式显示您账户中的所有现有用户。您可以从这里创建、管理和删除用户。

浏览「用户」选项卡的提示：

* 点击**用户**列标题，可按字母顺序对表格进行排序（升序或降序）。
* 使用搜索框查找具体用户。
* 点击筛选图标 <Image alt="filter_icon.png" src="https://files.readme.io/1ceaac3efead3a218909988be1d50a2f0af93b07360f7197cd398b11d661992b-16162502598417.png" width="25px" /> 在 **角色** 列标题中，点击筛选图标，按角色（包括临时角色）筛选用户。
  * 要清除筛选条件，请在筛选条件下拉菜单中选择 **无**。
* 点击 **最近一次登录** 列标题，按用户最近一次登录 AppsFlyer 的日期排序。
  * **提示：** 使用此功能可轻松识别并[删除](#deleting-users)不活跃用户，防止未授权登录，保障您的账户安全。
* 使用复选框选择多个用户，并同时[编辑这些用户](#多用户编辑)。
* 仅限管理员：点击下载图标 <Image alt="download_icon.png" src="https://files.readme.io/fba5d56ceb7f6b3dc3191e5ec33c85ccbba0f7dc409ad0390de238c12b479b61-31780969029777.png" width="24px" /> 在页面右上角，点击下载图标，将完整的用户表下载为 CSV 文件。
  * 下载的文件包含与 **用户** 选项卡中的表相同的列。

</Accordion>

<div id="roles-tab" />

<Accordion title="角色选项卡">

**角色** 选项卡列出您账户中定义的所有角色，包括：

* [预设角色](#预设角色)
* 您已创建的[自定义角色](#管理自定义角色)
* 当前分配给用户的所有[临时角色](#临时角色)

每个角色旁都会显示当前分配到该角色的用户数。

点击左侧面板中的任意角色名称，即可查看该角色的所有可用功能详情。

</Accordion>

查看下方的可用操作，以有效管理用户及其角色。

<div id="manage-users" />

## 管理用户

管理员可以创建新用户、将其添加到多个账户、编辑用户的详细信息（如角色以及对应用和数据的访问权限）以及删除用户。 其中部分操作可以[使用专用 API 批量执行](#通过-api-批量管理用户)。

<div id="creating-users" />

<Accordion title="创建用户">

<Embed title="用户管理" typeOfEmbed="youtube" url="https://www.youtube.com/embed/wLCXP5dFrKg" providerUrl="https://www.youtube.com" />

创建或编辑用户的页面包含多个部分。请按下文说明完成各部分的设置。完成必要的更改后，点击页面右下角的**保存**。

<div id="user-details" />

#### 用户详情

1. 在**用户**选项卡中，点击**新建用户**。
2. 输入用户姓名（必填）：
   * 可包含字母、数字、空格、句号（.）、连字符（-）、下划线（\_），以及单引号（'）或双引号（"）。
   * 不允许使用其他特殊字符。
3. 输入用户的电子邮件地址（必填）：

   * 可包含字母、数字、撇号（'）、和号（&）、美元符号（$）、井号（#）、连字符（-）、下划线（\_）和句号（.）
   * 不允许连续使用两个句号（..）或使用其他特殊字符。
   * 必须以有效的电子邮件域名结尾。

   <div id="important" />

   > 🚧 **重要提示！**
   >
   > 用户的电子邮件地址用于在 AppsFlyer 平台上识别用户，这意味着：
   >
   > * 如果不删除并重新创建该用户，就无法更改其电子邮件地址。
   > * 必须是用户可以接收邮件的有效电子邮件地址。
   > * 不能与任何 AppsFlyer 账户中的其他用户关联，[属于多个账户的用户除外](#multiple-accounts)。如果该电子邮件地址已被使用（无论是在您的账户中还是在其他账户中），您将看到提示信息 *Can't create this user.* 请按照[下方的排查步骤](/docs/user-management#troubleshooting-can-t-create-this-user)解决此问题。

4. 【可选】选择该用户所属的部门。

<div id="role" />

#### 角色

选择用户的角色（必填）——可以是预设角色，也可以是您已创建的自定义角色。

<div id="app-access" />

#### 应用访问权限

选择用户可以访问的应用：

* 默认设置允许访问账户中所有现有和未来新增的应用。如需更改此设置，请使用复选框选择或取消选择应用。
* 只有当用户拥有所有现有应用的访问权限时，才能授予其所有未来新增应用的访问权限。

<div id="data-access" />

#### 数据访问权限

设置用户对媒体渠道和地理位置的访问级别。决定是授予所有访问权限，还是仅授予特定选项的访问权限。

<div id="note" />

> 📘 **注意**
>
> 对媒体渠道或地理位置访问权限受限的用户无法访问某些[数据面板和功能](/docs/user-management#dashboard-and-feature-availability-for-users-with-limited-media-sourcegeo-access)。

<div id="media-sources" />

#### 媒体渠道

默认情况下，**全部**设置允许访问账户内的所有媒体渠道。其中包括未来新增的媒体渠道。选择特定媒体渠道则不包含未来新增媒体渠道的访问权限。

<div id="note-1" />

> 📘 **注意**
>
> * 对媒体渠道访问权限受限的用户无法访问某些[数据面板和功能](/docs/user-management#dashboard-and-feature-availability-for-users-with-limited-media-sourcegeo-access)。
> * 管理员和安全角色可不受限制地访问所有媒体渠道。此设置无法更改。

**媒体渠道类型：**

列表中显示两种类型的媒体渠道：

* **付费媒体渠道：** 广告网络、自报告广告网络（SRN）和代理
* **<span id="custom_media_sources"></span>自定义媒体渠道：** 预定义的媒体渠道。其中可包括自有媒体链接、单一渠道链接、OneLink 链接，以及广告主在 AppsFlyer 之外创建的链接。

**媒体渠道列表的规则：**

* 显示过去 24 个月内有流量的媒体渠道，并按最近产生流量的时间排序
* 代理单独归为一组，显示在列表底部
* 最多包含 100,000 个媒体渠道：
  * 最多 50,000 个广告网络、SRN 和自定义媒体渠道
  * 最多 50,000 个代理
* 每天更新一次。新增的媒体渠道只有在流量进入系统一天后才会显示在列表中。
* 超过 5 年没有流量的媒体渠道会从列表中移除。

**更改默认设置：**

1. 在**媒体渠道**下，点击**全部**。
2. 从下拉列表中选择要授予该用户访问权限的特定媒体渠道。

保存这些设置后，该用户的数据面板将只显示所选媒体渠道的数据。

<div id="geos" />

#### 地理位置

选择用户可以访问**全部**地理位置的数据，还是仅可访问特定地理位置的数据。默认设置允许访问所有地理位置。 访问权限受限意味着用户无法访问某些[数据面板和功能](/docs/user-management#dashboard-and-feature-availability-for-users-with-limited-media-sourcegeo-access)。

**更改默认设置：**

1. 在**地理位置**下，点击**全部**。
2. 从下拉列表中选择要授予该用户访问权限的特定地理位置。

<div id="user-activation" />

#### 用户激活

创建用户后，您会在用户表中看到该用户带有信封图标 ![pending_invitation_icon.png](https://files.readme.io/68ac08ab6e52191a592350f82996f7ade9d181773d0bdbc6e2cb60315b60a8f2-16162502609553.png)。这表示邀请已发送，账户正等待激活。用户必须使用电子邮件中的链接激活其账户。激活链接的有效期为 48 小时。用户激活账户后，信封图标就会消失。

<div id="note-2" />

> 📘 **注意**
>
> 如果用户未收到邀请，或链接已过期，您可以[重新发送邀请](/docs/user-management#resending-a-user-invitation)。

</Accordion>

<div id="multiple-accounts" />

<Accordion title="将用户添加到多个账户">

用户可以被添加到多个账户，并在每个账户中分配不同的角色。这样，用户无需重新输入凭据，即可在不同账户中工作。

<div id="log-in-to-multiple-accounts" />

#### 登录多个账户

用户可以使用所有登录方式登录多个账户：凭据（用户名和密码）、<Anchor target="_blank" href="/marketers/zh/docs/implementing-and-using-2fa-login">2FA</Anchor> 和 <Anchor target="_blank" href="/marketers/zh/docs/set-up-sso-authentication-with-your-identity-provider-idp">SSO</Anchor>。

<div id="note-3" />

> 📘 **注意**
>
> 在账户之间切换时（首次登录时除外），无论用户使用哪种登录方式，还必须输入发送到其电子邮件的 6 位验证码。<Anchor target="_blank" href="/marketers/zh/docs/welcome-to-appsflyer#在账户之间切换">有关如何切换账户的更多信息，请参阅此文章</Anchor>。

<div id="supported-accounts-and-users" />

#### 适用的账户和用户

广告主账户支持将同一用户添加到多个账户。在具备相应权限的情况下，他们可以将用户添加到自己的所有账户。请参阅下方的限制。

<div id="limitations-on-adding-users-to-multiple-accounts" />

#### 将用户添加到多个账户的限制

* 此功能仅适用于广告主账户，且仅适用于具备相应用户管理权限的用户。
* 一个用户只能在一个账户中担任[账户所有者](#账户所有者)角色。在其他账户中，该用户可以担任任何其他角色。
* 尚未[激活账户](#用户激活)的用户无法被添加到其他账户。

<div id="add-users-to-multiple-accounts" />

#### 将用户添加到多个账户

**要将同一用户添加到多个账户：**

1. 登录要添加用户的账户。
2. 在菜单栏中，点击**电子邮件地址下拉菜单** > **用户管理**。
3. 在**用户**选项卡中，点击**新建用户**。
4. 输入必填信息，选择该用户在此账户中的角色，然后点击**保存**。
5. 重复第 1-4 步，将用户添加到其他账户。

</Accordion>

<div id="editing-users" />

<Accordion title="编辑用户">

您可以逐个编辑用户，也可以批量编辑用户。

<div id="individual-editing" />

#### 单个用户编辑

**要编辑单个用户：**

1. 在**用户**选项卡中，点击用户所在行最右侧的**操作** <Image alt="actions_icon.png" src="https://files.readme.io/24ad987d1e77d9dfa8559a370733a7b62a6d86954ec1d552eac9c406445ed927-16162502616593.png" width="25px" /> 按钮。
2. 从菜单中选择**编辑**。
3. 根据需要编辑用户设置。
4. 除电子邮件地址外，所有设置均可编辑（包括角色、应用、媒体渠道和地理位置）。
5. 点击**保存**。

<div id="multi-user-editing" />

#### 多用户编辑

多用户编辑可以一次性高效地更改多个用户的账户权限。将此功能与**用户**选项卡的搜索和筛选功能结合使用，在管理大量用户时尤其有帮助。

<div id="note-4" />

> 📘 **注意**
>
> 您无法使用多用户编辑将用户分配到管理员角色。

**要编辑多个用户：**

1. 在**用户**选项卡中，勾选您要编辑的一个或多个用户的复选框。
   * 勾选列标题中的复选框，可选择所有可见用户。
   * 当前已选用户的数量会显示在搜索框右侧。请注意，[账户所有者](#账户所有者)无法被选中，也不计入已选用户的数量。
2. 表格右上角会显示一系列按钮：**角色、应用、媒体渠道**和**地理位置。**
   * 如果所选用户中有一个或多个拥有未来新增应用的访问权限，则**应用**按钮不可用。（请参阅下方的[临时角色限制](/docs/user-management#临时角色的限制)。）
3. 点击与您要更改的权限对应的按钮。
4. 使用显示的对话框或下拉列表进行必要的更改。
   * 请注意，您的更改将应用于所有已选用户！
5. 已编辑的用户会在表格中高亮显示，并按保存更改后的状态显示。不过，您仍可在下一步中检查更改，并确认或取消。
6. 检查您的更改。点击**保存**确认，或点击**取消**撤销更改。

<div id="example" />

> 📄 **示例**
>
> * 您的账户中有 30 个用户。其中 10 个用户的角色为**营销——部分权限**。
> * Alice、Bill 和 Charlie 刚刚获得晋升，您希望将他们的角色从**营销——部分权限**更改为**营销**。
> * Alice 将负责 Astounding 应用。 Bill 将负责 Beautiful 应用。 Charlie 将负责 Charming 应用。
>
> **步骤：**
>
> 1. 使用角色筛选器 <Image alt="filter_icon.png" src="https://files.readme.io/1ceaac3efead3a218909988be1d50a2f0af93b07360f7197cd398b11d661992b-16162502598417.png" width="25px" /> 仅查看**营销——部分权限**角色的用户。
> 2. 将 Alice、Bill 和 Charlie 的角色更改为**营销**：
>    * 勾选 Alice、Bill 和 Charlie 的复选框。
>    * 点击**角色**按钮。
>    * 从下拉列表中选择**营销**。
>    * 点击**保存**确认。
>    * 请注意，确认更改后，**角色**筛选器将被清除，表格会显示所有用户。
> 3. 为 Alice、Bill 和 Charlie 授予相应的应用访问权限：
>    * 使用搜索框找到 Alice，然后单独编辑该用户，授予她对 Astounding 应用的访问权限。
>    * 对 Bill 和 Charlie 重复上述步骤，分别授予他们对 Beautiful 和 Charming 的访问权限。

</Accordion>

<div id="deleting-users" />

<Accordion title="删除用户">

可以批量从账户中删除多个用户。

<div id="note-5" />

> 📘 **注意**
>
> * [账户所有者](/docs/user-management#账户所有者)无法被删除
> * 删除用户后无法恢复

<span id="to-delete-users"></span>**要删除用户：**

1. 在**用户**选项卡中，勾选您要删除的用户的复选框。您可以使用搜索和筛选功能来查找用户。
2. 选择用户后，点击表格右上角此时出现的**删除**按钮。
3. 确认窗口会列出将被删除的用户。点击**是，删除**以确认删除。

</Accordion>

<div id="manage-users-in-bulk-via-api" />

### 通过 API 批量管理用户

部分用户管理操作可以使用<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/bulk-users-management-overview">专用 API</Anchor> 批量执行：

* [创建](https://dev.appsflyer.com/hc/reference/bulk-users-post)多个用户
* <Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/bulk-users-delete">删除</Anchor>多个用户
* <Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/bulk-users-get">获取</Anchor>多个用户的访问详情

该 API 支持平台上的主要用户管理功能，并包含相同的错误验证。

<div id="manage-roles" />

## 管理角色

AppsFlyer 账户中的每个用户都必须被分配一个角色。每个角色定义了用户可以访问的具体 AppsFlyer 功能以及可以执行的操作。各角色的完整功能列表可在**用户管理**页面的[角色选项卡](#roles-tab)中查看。

AppsFlyer 中的角色可以是[预设角色](#预设角色)、[自定义角色](#自定义角色)，或（在特定情况下）[临时角色](#临时角色)。

<div id="predefined-roles" />

### 预设角色

AppsFlyer 配置了多种预设角色：

* [管理员——特殊角色](#管理员)
* 团队经理
* 营销负责人
* 营销
* 营销——部分权限
* 协作方
* 财务
* 安全
* 质量保证

<div id="note-6" />

> 📘 **注意**
>
> 这些预设角色的功能权限都是固定的：不允许「混搭」。不过，您可以随时通过将用户分配到其他预设角色或自定义角色来更改其功能权限（[账户所有者](#账户所有者)除外，详见下文）。

<div id="example-1" />

> 📄 **示例**
>
> 您已将 Bill Bates 的角色设置为<strong>团队经理。</strong>该角色使 Bill 能够管理 <strong>OneLink 模板，</strong>但不允许他访问**我的套餐**和**付款**页面。
>
> **问题：** 我能否让 Bill 保持团队经理角色，同时赋予他访问「我的套餐」和「付款」页面的权限？能否取消他管理 OneLink 模板的权限？
>
> **回答：** 不能。只要 Bill 保持团队经理角色，您就无法赋予他访问「我的套餐」和「付款」页面的权限。也无法取消他管理 OneLink 模板的权限。当然，您可以将 Bill 分配到其他预设角色，他的功能权限将随之变为该角色所定义的权限。或者，您可以为 Bill 创建自定义角色，根据您的需求更改其功能权限。

<div id="admin" />

### 管理员

一个 AppsFlyer 账户可以有**一名或多名管理员**。该角色具有以下几个独特之处：

<div id="access" />

#### 访问权限

管理员角色可以访问**所有账户功能**，包括：

* 所有功能和操作
* 所有现有和未来新增的应用
* 所有媒体渠道和地理位置

管理员角色的这一「全部访问」特性无法更改或限制。

<div id="manage-tokens" />

#### 管理令牌

只有管理员角色的用户才能<Anchor target="_blank" href="/marketers/zh/docs/managing-appsflyer-tokens">管理令牌</Anchor>：创建、重命名和删除 API 令牌与服务器到服务器令牌。

<div id="role-duplication" />

#### 角色复制

创建[自定义角色](#管理自定义角色)时，**无法复制**管理员角色。

<div id="invite-new-partners-to-appsflyer" />

#### 邀请新渠道加入 AppsFlyer

管理员角色的用户可以通过 Partner Marketplace <Anchor target="_blank" href="/marketers/zh/docs/partner-integrations#在appsflyer中添加新的对接渠道">发送邀请链接</Anchor>，邀请尚未与 AppsFlyer 对接的渠道。

<div id="account-owner" />

### 账户所有者

开通账户时创建的用户即为「账户所有者」，其**默认被分配管理员角色**。在创建出其他具备用户管理功能的用户之前，账户所有者负责创建其他用户。

账户所有者具有超出非账户所有者的管理员角色的独特特性。与任何管理员不同，账户所有者**无法**被删除、无法被移出管理员角色，也无法在[**用户管理**](/docs/user-management#用户管理页面)页面中进行其他编辑。如果您需要更改账户所有者，请按照[下方列出的步骤](#changing-the-account-owner)操作

<div id="custom-roles" />

### 自定义角色

AppsFlyer 的预设角色已配置为大多数情况下所需的特定功能组合。因此，许多广告主发现无需进一步自定义角色。不过，在需要额外自定义时，预设角色仍然是管理用户功能权限的良好起点。

详细了解[管理自定义角色](#管理自定义角色)。

<div id="temp-roles" />

### 临时角色

如果您的 AppsFlyer 账户存在于我们之前的用户管理系统中（当时仅有管理员和团队成员两种账户类型），所有用户都已按原有功能权限迁移到新系统。因此，这些用户中的大多数在当前系统中显示为**临时角色**。

详细了解[管理临时角色](#managing-temp-roles)。

<div id="get-roles-data-via-api" />

### 通过 API 获取角色数据

通过<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/get_roles">获取角色 API</Anchor>，您可以检索账户当前的角色列表及其对应的属性。

<div id="manage-custom-roles" />

## 管理自定义角色

<div id="creating-custom-roles" />

<Accordion title="创建自定义角色">

* **前提条件：** 只有[账户所有者](#账户所有者)或具备[管理员角色权限](#管理员)的用户才能创建自定义角色。

**要创建自定义角色：**

1. 在**角色**选项卡的左侧面板中，搜索栏下方，点击 **+ 新建自定义角色**。
2. **角色名称：** 输入您要创建的新角色的名称。
   * **注意：** 自定义角色保存后，角色名称无法编辑。
   * **建议：** 使用具有描述性、便于日后识别的名称。
3. **角色模板：** 作为起点，选择一个功能和权限与新自定义角色最接近的预设角色。
4. 根据自定义角色的需求，调整所选角色模板的设置。所有可编辑功能的权限级别均以按钮形式显示。点击这些按钮可更改新自定义角色的权限级别。（请务必向下滚动以查看完整的功能列表。）
   * **注意：** 未显示为按钮的功能目前无法编辑。
5. 为所有相关功能设置权限后，点击**保存角色**。  
   新的自定义角色会显示在左侧面板中，可在创建新用户或编辑现有用户时分配。

</Accordion>

<div id="editing-custom-roles" />

<Accordion title="编辑自定义角色">

**要编辑自定义角色：**

1. 在**角色**选项卡的左侧面板中，点击要编辑的自定义角色的名称。
2. 点击**编辑**图标 <Image alt="edit-icon.jpg" src="https://files.readme.io/d32f150cb5d0271c5504fb3c107e23f73e59c9a3be1630769ad309edf4e79ea0-31780971794321.jpg" width="25px" /> ，该图标位于页面右上角。右侧面板的显示内容会发生变化，您可以编辑角色的权限设置。
   * **注意：** 角色名称无法编辑。如需更改名称，必须删除该角色，并以其他名称重新创建一个新角色。
3. 所有可编辑功能的权限级别均以按钮形式显示。点击这些按钮可更改新自定义角色的权限级别。（请务必向下滚动以查看完整的功能列表。）
4. 对所有选择都满意后，点击**保存角色**按钮。
5. 该角色的权限级别将对所有新用户和现有用户生效。

<div id="important-1" />

> 🚧 **重要提示！**
>
> 您对自定义角色所做的任何更改都会自动应用于该角色下的**所有现有用户**。

</Accordion>

<div id="deleting-custom-roles" />

<Accordion title="删除自定义角色">

**要删除自定义角色：**

1. 在**角色**选项卡的左侧面板中，点击要删除的自定义角色的名称。
2. 点击页面右上角的**删除**图标 <Image alt="delete-icon.jpg" src="https://files.readme.io/87f206e21926af0836690be064a5af7cb3bce0007f0fc62301b2925701b1d9f9-31780971797265.jpg" width="24px" />。
3. 确认要删除该角色。
   * 只有当自定义角色下没有分配任何用户时，才能将其删除。如果当前有用户被分配到自定义角色，请先将这些用户分配到其他角色，再删除该自定义角色。

</Accordion>

<div id="special-situations-and-additional-procedures" />

## 特殊情况和其他操作

<div id="managing-temp-roles" />

<Accordion title="管理临时角色">

如果您的账户之前使用的是我们原先的用户管理系统，系统会为现有用户分配[**临时角色**](/docs/user-management#临时角色)，以确保他们在迁移到新系统后功能权限保持不变。

* 具有相同功能权限的用户会被分配相同的临时角色。
* 使用[角色选项卡](/docs/user-management#roles-tab)的功能查看每个临时角色的功能权限以及当前属于该角色的用户列表。

<div id="temp-role-limitations" />

#### 临时角色的限制

临时角色专为从我们原先的用户管理系统无缝过渡而设计。因此，它们仅在有限的情况下可用：

* 临时角色无法分配给其他用户（无论是新用户还是现有用户）。
* 拥有临时角色的用户无法被分配到其他临时角色（不过您可以更改其可访问的应用、媒体渠道和地理位置）。
  * 请注意，用户处于临时角色时，其对未来新增应用的访问权限**无法**更改。
* 当拥有临时角色的用户被改为预设角色后，就无法再将其恢复到之前分配的临时角色（或任何其他临时角色）。
* 如果某个临时角色中的最后一名用户被移出，该角色将不再显示在您的账户中。

<div id="example-2" />

> 📄 **示例**
>
> 您的账户之前使用的是我们原先的用户管理系统。在您的账户迁移到新系统时，Diana 和 Edward 是现有用户。 Diana 现在属于临时角色 1，Edward 属于临时角色 2。
>
> * 您雇用了一名新员工 Fiona。您可以为 Fiona 分配任意一种[预设角色](/docs/user-management#预设角色)。但是，您无法为 Fiona 分配临时角色 1 或临时角色 2。
> * Diana 无法从临时角色 1 转移到临时角色 2。不过，您可以将她分配到任意预设角色。您还可以根据需要更改她对应用、媒体渠道和地理位置的访问权限。
> * 如果您将 Diana 从临时角色 1 转移到财务角色，她之后就无法再转回临时角色 1。
> * 如果在您将 Diana 转移到财务角色时，她是临时角色 1 中的最后一名用户，则临时角色 1 将不再显示在您的账户中。

</Accordion>

<div id="dashboard-and-feature-availability-for-users-with-limited-media-sourcegeo-access" />

<Accordion title="媒体渠道/地理位置访问权限受限用户的数据面板和功能可用性">

以下 AppsFlyer 数据面板**不适用于**访问权限仅限于特定媒体渠道和地理位置的用户：

* SKAN 总览
* SKAN 转化值操作台
* Protect360
* 留存
* 基于用户的归因
* 增量

此外，以下 AppsFlyer 功能**不适用于**这些用户：

* 数据透视
* OneLink
* 验证规则
* 受众（不适用于受媒体渠道限制的用户；受地理位置限制的用户只能访问包含「国家/地区」筛选条件的受众，且仅限其有权访问的国家/地区）
* SDK 信息
* 广告花费数据导入
* Cost ETL

</Accordion>

<div id="combined-media-source-and-agency-access" />

<Accordion title="媒体渠道与代理组合访问权限">

当您授予用户对特定代理**和**特定媒体渠道的访问权限时，其数据访问范围仅为两者的交集。他们无法看到该代理在所有媒体渠道上的全部数据，也无法看到该媒体渠道在所有代理处的全部数据——只能看到两项权限重叠的部分。

<div id="example-3" />

> 📄 **示例**
>
> 您授予某用户对代理 B 和媒体渠道 A 的访问权限。代理 B 管理来自多个媒体渠道（包括媒体渠道 A）的应用激活。该用户只能看到代理 B 所管理的来自媒体渠道 A 的激活，而看不到代理 B 在其他媒体渠道的数据，也看不到由其他代理管理的媒体渠道 A 的数据。

</Accordion>

<div id="changing-the-account-owner" />

<Accordion title="更改账户所有者">

由于所有管理员的权限与账户所有者基本相同，通常无需更改账户所有者。但如果您确实需要更改账户所有者，请按以下步骤操作。

<div id="important-2" />

> 🚧 **重要提示！**
>
> 更改账户所有者必须按照以下步骤手动完成。无法在**用户管理**页面中完成。

<div id="1assign-a-team-member-the-admin-role" />

#### #1–指定一名团队成员担任管理员角色

只有管理员角色的用户才能提出更改账户所有者的请求。因此，建议您：

* 指定一名能够完成所有步骤的团队成员担任**管理员**角色。
* 该用户必须激活其账户（即至少登录一次）。

<div id="2send-an-email-request" />

#### #2–发送邮件申请

管理员角色的用户必须**使用当前账户所有者的电子邮件地址**向 AppsFlyer 发送邮件申请。

* 请确保这是当前账户所有者在您的 AppsFlyer 账户中显示的电子邮件地址。
* 如果当前账户所有者已离开贵公司，请联系贵公司 IT 团队，使您能够使用其邮箱地址发送邮件。

请在申请中包含以下信息：

| 收件人： | 您的 AppsFlyer CSM 或 hello@appsflyer.com |
| --- | --- |
| 抄送： | 新账户所有者的电子邮件地址 |
| 主题： | Request to change the account owner for `{account name}（申请更改 {account name}` 的账户所有者） |
| 正文： | 简短说明，包括新账户所有者的姓名和职位 |

可参考此示例邮件：

<Image align="center" alt="account_owner_change_email.png" src="https://files.readme.io/eb10736386a7a8cfc274979a3aa933e23288c74d1b26c0f06d72005ceebafe06-31780969048081.png" />

<div id="3next-steps" />

#### #3–后续步骤

变更处理完成后，您会收到来自 AppsFlyer 的邮件通知。

* 如果您希望原账户所有者继续使用您的 AppsFlyer 账户，请为其[创建新用户](/docs/user-management#creating-users)并分配新角色。
* 使用 token v2 的 API 不受账户所有者变更的影响。<Anchor target="_blank" href="/marketers/zh/docs/managing-appsflyer-tokens">详细了解如何管理令牌</Anchor>。

</Accordion>

<div id="troubleshooting-can-t-create-this-user" />

<Accordion title="故障排查：「Can’t create this user」">

如果在输入新用户的电子邮件地址时收到错误消息 *Can’t create this user*，通常表示该电子邮件地址已与某个 AppsFlyer 用户关联（无论是在您的账户中还是在其他账户中）。请根据您的情况执行相应步骤：

如果该用户在您的账户中：

* 检查该用户是否已激活其账户。如果没有，请根据需要[重新发送邀请](/docs/user-management#resending-a-user-invitation)。
* 如果该用户已激活账户，请让其使用与该用户关联的电子邮件地址再次尝试登录。如有需要，建议其按照**忘记密码**的步骤操作。

如果该用户的电子邮件地址在另一个账户中使用，或者您无法确定该电子邮件地址在哪个账户中使用，请选择以下选项之一：

* 将其从另一个账户中删除，然后添加到您的账户中（需要您或该用户在另一个账户中拥有所需权限）；或
* 使用其他电子邮件地址将其添加到您的账户中。该电子邮件地址必须是有效的，且用户能够实际接收邮件；或
* 联系您的客户成功经理（CSM），或发送邮件至我们的客户互动团队：[hello@appsflyer.com](mailto:hello@appsflyer.com)。

</Accordion>

<div id="resending-a-user-invitation" />

<Accordion title="重新发送用户邀请">

如果新用户没有收到[账户激活邀请](#用户激活)，或未在 48 小时内激活，您可以按以下方式重新发送邮件：

1. 在**用户**选项卡中，点击**操作**按钮 <Image alt="actions_icon.png" src="https://files.readme.io/24ad987d1e77d9dfa8559a370733a7b62a6d86954ec1d552eac9c406445ed927-16162502616593.png" width="25px" /> 位于用户所在行的最右侧。
   * 请注意，该用户仍显示信封图标 ![pending_invitation_icon.png](https://files.readme.io/68ac08ab6e52191a592350f82996f7ade9d181773d0bdbc6e2cb60315b60a8f2-16162502609553.png)，表示其尚未激活账户。
2. 从菜单中选择**重新发送邮件邀请**。

</Accordion>

<div id="resetting-twofactor-authentication-2fa" />

<Accordion title="重置用户的双重身份验证（2FA）">

如果您的账户使用 2FA，有时您可能需要重置用户的 2FA 设置。操作方法如下：

1. 在**用户**选项卡中，点击用户所在行最右侧的**操作**按钮 <Image alt="actions_icon.png" src="https://files.readme.io/24ad987d1e77d9dfa8559a370733a7b62a6d86954ec1d552eac9c406445ed927-16162502616593.png" width="25px" />。
2. 从菜单中选择**重置 2FA**。

**注意：** 管理员可以重置除自己和[账户所有者](#账户所有者)以外的任何其他管理员的 2FA。要重置账户所有者的 2FA，请联系 AppsFlyer 支持团队。

</Accordion>

<div data-zendesk-anchors="background=%E6%95%B0%E6%8D%AE%E6%80%BB%E8%A7%88 h_01H9Q9007QP8YMPDVZ57N4M1HD=%E6%95%B0%E6%8D%AE%E6%80%BB%E8%A7%88 user-management-page=%E7%94%A8%E6%88%B7%E7%AE%A1%E7%90%86%E9%A1%B5%E9%9D%A2 h_01H9Q9007QW1RD3MTTV01Q8QRE=%E7%94%A8%E6%88%B7%E7%AE%A1%E7%90%86%E9%A1%B5%E9%9D%A2 h_01J6W88SQ45MA3AZ29K3WMW9PV=users-tab h_01J6W88SQ5B16Q897YMJ7ZNMQX=roles-tab managing-users=%E7%AE%A1%E7%90%86%E7%94%A8%E6%88%B7 h_01H9Q9007QYSJZYZMP0C8NA98G=%E7%AE%A1%E7%90%86%E7%94%A8%E6%88%B7 h_01H9Q9007QH3ME2P8PHC9DJBZV=creating-users user-details=%E7%94%A8%E6%88%B7%E8%AF%A6%E6%83%85 h_01HMP4EYM562HFSP80MQQ82B47=%E7%94%A8%E6%88%B7%E8%AF%A6%E6%83%85 h_01H9Q9007Q6SK4391P8C3A147N=%E9%87%8D%E8%A6%81%E6%8F%90%E7%A4%BA role=%E8%A7%92%E8%89%B2 h_01HMP4Q56XP10343YFW17VX00W=%E8%A7%92%E8%89%B2 app-access=%E5%BA%94%E7%94%A8%E8%AE%BF%E9%97%AE%E6%9D%83%E9%99%90 h_01HMP4RDXVRM3Z0WDCJD3P2W8S=%E5%BA%94%E7%94%A8%E8%AE%BF%E9%97%AE%E6%9D%83%E9%99%90 data-access=%E6%95%B0%E6%8D%AE%E8%AE%BF%E9%97%AE%E6%9D%83%E9%99%90 h_01HMP4SW7RMESGDFNP1KFN7641=%E6%95%B0%E6%8D%AE%E8%AE%BF%E9%97%AE%E6%9D%83%E9%99%90 h_01HR6VBJHTZM48493B29FCWQT8=%E6%B3%A8%E6%84%8F media-sources=%E5%AA%92%E4%BD%93%E6%B8%A0%E9%81%93 h_01HRPRS4BHX2AMR9W4FNGE0N1P=%E5%AA%92%E4%BD%93%E6%B8%A0%E9%81%93 01HRPRSF0F8ENJ9ZAE1ZDTMAMB=%E6%B3%A8%E6%84%8F-1 geos=%E5%9C%B0%E7%90%86%E4%BD%8D%E7%BD%AE h_01HRPRVXYFX4P2ZG0H5HPNF2AG=%E5%9C%B0%E7%90%86%E4%BD%8D%E7%BD%AE user-activation=%E7%94%A8%E6%88%B7%E6%BF%80%E6%B4%BB h_01HFRCWNR8T5J990TV68K6B45T=%E7%94%A8%E6%88%B7%E6%BF%80%E6%B4%BB h_01HFRFRQXD1RD66EBRQH0T7Q78=%E6%B3%A8%E6%84%8F-2 01HFRF6SENRY51A4ZAQJTMTDA3=multiple-accounts log-in-to-multiple-accounts=%E7%99%BB%E5%BD%95%E5%A4%9A%E4%B8%AA%E8%B4%A6%E6%88%B7 h_01J2GN6ZA29SFC12HR4ZVBDFDT=%E7%99%BB%E5%BD%95%E5%A4%9A%E4%B8%AA%E8%B4%A6%E6%88%B7 h_01M2ZBMHB9P3FEAFDA637ZH4MC=%E6%B3%A8%E6%84%8F-3 supported-accounts-and-users=%E9%80%82%E7%94%A8%E7%9A%84%E8%B4%A6%E6%88%B7%E5%92%8C%E7%94%A8%E6%88%B7 h_01H9Z7XXE0CKRSE191ZN017MGE=%E9%80%82%E7%94%A8%E7%9A%84%E8%B4%A6%E6%88%B7%E5%92%8C%E7%94%A8%E6%88%B7 limitations-on-adding-users-to-multiple-accounts=%E5%B0%86%E7%94%A8%E6%88%B7%E6%B7%BB%E5%8A%A0%E5%88%B0%E5%A4%9A%E4%B8%AA%E8%B4%A6%E6%88%B7%E7%9A%84%E9%99%90%E5%88%B6 01J2GMV7ZYV5G0Q6C18RRY1TY0=%E5%B0%86%E7%94%A8%E6%88%B7%E6%B7%BB%E5%8A%A0%E5%88%B0%E5%A4%9A%E4%B8%AA%E8%B4%A6%E6%88%B7%E7%9A%84%E9%99%90%E5%88%B6 add-users-to-multiple-accounts=%E5%B0%86%E7%94%A8%E6%88%B7%E6%B7%BB%E5%8A%A0%E5%88%B0%E5%A4%9A%E4%B8%AA%E8%B4%A6%E6%88%B7 h_01H9G1MP3Z7VCQQ8ZSQDGSWPC3=%E5%B0%86%E7%94%A8%E6%88%B7%E6%B7%BB%E5%8A%A0%E5%88%B0%E5%A4%9A%E4%B8%AA%E8%B4%A6%E6%88%B7 h_01H9Q9007RTMXVRMR4RM6J80CW=editing-users individual-editing=%E5%8D%95%E4%B8%AA%E7%94%A8%E6%88%B7%E7%BC%96%E8%BE%91 h_01H9Q9007R3QW4AYRJBTF0X7B9=%E5%8D%95%E4%B8%AA%E7%94%A8%E6%88%B7%E7%BC%96%E8%BE%91 multiuser-editing=%E5%A4%9A%E7%94%A8%E6%88%B7%E7%BC%96%E8%BE%91 h_01H9Q9007R4JQPKQS2HVB251GH=%E5%A4%9A%E7%94%A8%E6%88%B7%E7%BC%96%E8%BE%91 h_01H9Q9007R9M9YDMJ2YYNZDW3D=%E6%B3%A8%E6%84%8F-4 h_01H9Q9007RAFXB899YK6CADD9R=%E7%A4%BA%E4%BE%8B h_01H9Q9007RF8QKS7YBZ1GRXVCF=deleting-users h_01HGTR4NEBYJZTW4BA5V9JJX5X=%E6%B3%A8%E6%84%8F-5 h_01HGTK2664A0R2RBJM37EYWNZG=to-delete-users manage-users-in-bulk-via-api=%E9%80%9A%E8%BF%87-api-%E6%89%B9%E9%87%8F%E7%AE%A1%E7%90%86%E7%94%A8%E6%88%B7 h_01HYASD07FG0HGX22FTHEQ9APP=%E9%80%9A%E8%BF%87-api-%E6%89%B9%E9%87%8F%E7%AE%A1%E7%90%86%E7%94%A8%E6%88%B7 more-about-roles=%E7%AE%A1%E7%90%86%E8%A7%92%E8%89%B2 h_01H9Q9007Q8CMR2RD6E4KN26YE=%E7%AE%A1%E7%90%86%E8%A7%92%E8%89%B2 predefined-roles=%E9%A2%84%E8%AE%BE%E8%A7%92%E8%89%B2 h_01H9Q9007Q28D43B6JRP71NDQM=%E9%A2%84%E8%AE%BE%E8%A7%92%E8%89%B2 h_01J6VZ7ANV3JHJZ5EVBF1BY585=%E6%B3%A8%E6%84%8F-6 h_01H9Q9007QXSGG375PR2SCS7QS=%E7%A4%BA%E4%BE%8B-1 admin%E2%80%94a-special-role=%E7%AE%A1%E7%90%86%E5%91%98 h_01H9Q9007Q4A6KETAAGAWEPQQ9=%E7%AE%A1%E7%90%86%E5%91%98 access=%E8%AE%BF%E9%97%AE%E6%9D%83%E9%99%90 h_01HF8N2Z8ZP3HV06XJPMQ19DTK=%E8%AE%BF%E9%97%AE%E6%9D%83%E9%99%90 manage-tokens=%E7%AE%A1%E7%90%86%E4%BB%A4%E7%89%8C h_01HV1F5S0FE083B73P8MEYX4FM=%E7%AE%A1%E7%90%86%E4%BB%A4%E7%89%8C role-duplication=%E8%A7%92%E8%89%B2%E5%A4%8D%E5%88%B6 h_01HF8N6DKWYKMBE35QKKB55KEM=%E8%A7%92%E8%89%B2%E5%A4%8D%E5%88%B6 invite-new-partners-to-appsflyer=%E9%82%80%E8%AF%B7%E6%96%B0%E6%B8%A0%E9%81%93%E5%8A%A0%E5%85%A5-appsflyer h_01HVK8EB3SMC09VD8TJND9YWCD=%E9%82%80%E8%AF%B7%E6%96%B0%E6%B8%A0%E9%81%93%E5%8A%A0%E5%85%A5-appsflyer account-owner=%E8%B4%A6%E6%88%B7%E6%89%80%E6%9C%89%E8%80%85 h_01HF8N69VYE3ZJVFW1ENC0XA62=%E8%B4%A6%E6%88%B7%E6%89%80%E6%9C%89%E8%80%85 custom-roles=%E8%87%AA%E5%AE%9A%E4%B9%89%E8%A7%92%E8%89%B2 h_01H9Q9007QZ7F2TX8B9D1TNYPN=%E8%87%AA%E5%AE%9A%E4%B9%89%E8%A7%92%E8%89%B2 temp-roles=%E4%B8%B4%E6%97%B6%E8%A7%92%E8%89%B2 h_01H9Q9007QE8YT1DNRPNTFQWYH=%E4%B8%B4%E6%97%B6%E8%A7%92%E8%89%B2 get-roles-data-via-api=%E9%80%9A%E8%BF%87-api-%E8%8E%B7%E5%8F%96%E8%A7%92%E8%89%B2%E6%95%B0%E6%8D%AE h_01J6VZ2XP6HM6NJ2TB5DJXD6SA=%E9%80%9A%E8%BF%87-api-%E8%8E%B7%E5%8F%96%E8%A7%92%E8%89%B2%E6%95%B0%E6%8D%AE managing-custom-roles=%E7%AE%A1%E7%90%86%E8%87%AA%E5%AE%9A%E4%B9%89%E8%A7%92%E8%89%B2 h_01H9Q9007RQHHNHZ3M38E88YPW=%E7%AE%A1%E7%90%86%E8%87%AA%E5%AE%9A%E4%B9%89%E8%A7%92%E8%89%B2 h_01H9Q9007RYZD19CFNSM60EARZ=creating-custom-roles h_01H9Q9007R6E6JGD8BC2WY8G3G=editing-custom-roles h_01H9Q9007RANMZP4T6S8R6WA1B=%E9%87%8D%E8%A6%81%E6%8F%90%E7%A4%BA-1 h_01H9Q9007R16190B6RB884FY61=deleting-custom-roles special-situations-and-additional-procedures=%E7%89%B9%E6%AE%8A%E6%83%85%E5%86%B5%E5%92%8C%E5%85%B6%E4%BB%96%E6%93%8D%E4%BD%9C h_01H9Q9007RSWFVAZQ5DNVNN7T2=%E7%89%B9%E6%AE%8A%E6%83%85%E5%86%B5%E5%92%8C%E5%85%B6%E4%BB%96%E6%93%8D%E4%BD%9C h_01H9Q9007RNZ28128XDB76ZVZC=managing-temp-roles temp-role-limitations=%E4%B8%B4%E6%97%B6%E8%A7%92%E8%89%B2%E7%9A%84%E9%99%90%E5%88%B6 h_01H9Q9007RJ0CQRGEYNEQJ2QR5=%E4%B8%B4%E6%97%B6%E8%A7%92%E8%89%B2%E7%9A%84%E9%99%90%E5%88%B6 h_01H9Q9007RHBYD2B6PHQRD7TWV=%E7%A4%BA%E4%BE%8B-2 h_01H9Q9007RRY6QERXQ0C4FSYCN=dashboard-and-feature-availability-for-users-with-limited-media-sourcegeo-access h_01K7B3N5G8R2M4X9Y1D6W0T3PQ=combined-media-source-and-agency-access h_01K7B3N7H9S3N5Y0Z2E7X1U4RT=%E7%A4%BA%E4%BE%8B-3 h_01H9Q9007R221KXA7DFTXJY0PE=changing-the-account-owner h_01H9Q9007RR4M8V599A19B2M0F=%E9%87%8D%E8%A6%81%E6%8F%90%E7%A4%BA-2 1%E2%80%93send-an-email-request=1%E6%8C%87%E5%AE%9A%E4%B8%80%E5%90%8D%E5%9B%A2%E9%98%9F%E6%88%90%E5%91%98%E6%8B%85%E4%BB%BB%E7%AE%A1%E7%90%86%E5%91%98%E8%A7%92%E8%89%B2 h_01H9Q9007RSA5406WXCB1E4JRK=1%E6%8C%87%E5%AE%9A%E4%B8%80%E5%90%8D%E5%9B%A2%E9%98%9F%E6%88%90%E5%91%98%E6%8B%85%E4%BB%BB%E7%AE%A1%E7%90%86%E5%91%98%E8%A7%92%E8%89%B2 h_01K5P1G80QACK6YMKX4AGJA5ZK=2%E5%8F%91%E9%80%81%E9%82%AE%E4%BB%B6%E7%94%B3%E8%AF%B7 2%E2%80%93next-steps=3%E5%90%8E%E7%BB%AD%E6%AD%A5%E9%AA%A4 h_01H9Q9007RZ2X9RAY8067SZETF=3%E5%90%8E%E7%BB%AD%E6%AD%A5%E9%AA%A4 troubleshooting-can%E2%80%99t-create-this-user=troubleshooting-can-t-create-this-user h_01H9Q9007RR4VYEPGT90MEHV3T=troubleshooting-can-t-create-this-user h_01H9Q9007R11BQWQZC66X5FV0N=resending-a-user-invitation h_01H9Q9007R72FAH89XW58MWCXT=resetting-twofactor-authentication-2fa" />
