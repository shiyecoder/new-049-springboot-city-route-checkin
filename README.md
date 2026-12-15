# 基于SpringBoot+Vue的城市漫步路线共创与打卡系统

**项目编号** `NEW-049`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-049，基于SpringBoot+Vue的城市漫步路线共创与打卡系统」。具体材料以回复为准。

## 项目简介

让用户共创路线（标点、写解读、传照片），审核后上线，其他人可跟着走并打卡集章，沿线商户可认领点位做优惠，形成内容与商业的闭环。

City Walk 火了之后，攻略散在小红书，路线无法导航也不会更新。沿街小店想被路过的人发现，却没有稳定入口。

#### 适用角色

- **漫步者**　浏览路线、跟走打卡、创建路线。
- **内容审核**　审核路线与点位内容。
- **商户**　认领点位、发布优惠、核销。

#### 核心功能

- **地图标点**　拖拽选点，填写解读。

- **到点打卡**　定位校验 100 米内。

- **点位认领**　商户申请认领沿街点位。

#### 业务流程与规则

**核心业务流程**

用户创建路线，地图上标点并写每站解读。其他用户选路线跟走，到点打卡。集满一条路线获得电子徽章。沿线商户认领点位，发布到店优惠。用户凭徽章或打卡记录到店核销优惠。

**关键业务规则**

打卡定位与点位距离超过 100 米视为无效。同一用户同一路线同一地点只能打卡一次。路线至少 3 个点位才可提交审核。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **漫步路线**　相关记录包括路线名、城市、主题、总距离 km、建议时长分钟、创建者、待审、已发布、驳回。
- **路线点位**　相关记录包括路线、顺序、点位名、经度、纬度、解读、照片。
- **打卡记录**　相关记录包括路线、用户、点位、打卡时间、打卡经度、打卡纬度。
- **电子徽章**　相关记录包括用户、路线、徽章名、获得时间。
- **商户优惠**　相关记录包括商户、点位、优惠名、优惠内容、核销数。

#### 技术栈与数据关联

案例采用 Spring Boot、MyBatis-Plus、Vue 3、Element Plus 和 MySQL。前端按角色提供操作页面、详情和查询入口，后端集中处理数据校验和业务状态，数据库保存流程各阶段产生的记录。阅读项目时可以先用漫步路线、路线点位、打卡记录定位核心数据，再对照页面操作前后的记录变化。查看业务页面时，可以把当前状态、提交人和处理结果放在一起核对。同一条记录从办理页面进入汇总查询之后，可以继续按对应业务条件回查详情，便于解释统计结果来自哪些操作。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-049/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-049/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-049/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-049/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-049/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-049/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-049/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-049/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-049/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-049/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-049/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-049/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-049/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-049/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-049/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-049/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-049/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-049/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-049/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-049/10.jpg)

### 功能要点

- 路线共创

- 跟走打卡

- 商户权益

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-049」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
