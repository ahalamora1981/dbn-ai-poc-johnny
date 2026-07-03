# SQL:数据资产\&AI问数POC

### dim_bip_enterprise

```SQL
create table if not exists dim.dim_bip_enterprise
(
    `EnterpriseId` BIGINT NULL COMMENT '单位ID',
    `EnterpriseCode` BIGINT NULL COMMENT '单位编码，对应OA里的ID',
    `EnterpriseName` varchar(1152) NULL COMMENT '单位名称',
    `EnterpriseShortName` varchar(1152) NULL COMMENT '单位简称',
    `EnterpriseInnerCode` varchar(2304) NULL COMMENT '单位内部码',
    `IndustryId` BIGINT NULL COMMENT '所属产业Id',
    `IndustryName` varchar(1152) NULL COMMENT '所属产业名称',
    `PlatformId` BIGINT NULL COMMENT '所属平台Id',
    `PlatformName` varchar(1152) NULL COMMENT '所属平台名称',
    `DivisionId` BIGINT NULL COMMENT '所属事业部Id',
    `DivisionName` varchar(1152) NULL COMMENT '所属事业部名称',
    `EnterprisePath` varchar(2304) NULL COMMENT '单位根到节点路径',
    `EnterprisePathName` varchar(2304) NULL COMMENT '单位根到节点路径名称',
    `CompanyType` varchar(108) NULL COMMENT '公司类型',
    `CompanyTypeName` varchar(1152) NULL COMMENT '公司类型名称',
    `ParentId` BIGINT NULL COMMENT '上级节点',
    `ParentName` varchar(1152) NULL COMMENT '上级节点名称',
    `BelongSector` BIGINT NULL COMMENT '所属板块',
    `BelongSectorName` varchar(1152) NULL COMMENT '所属板块名称',
    `ExchangeRate` varchar(108) NULL COMMENT '汇率类型',
    `ExchangeRateName` varchar(108) NULL COMMENT '汇率类型名称',
    `UnitType` BIGINT NULL COMMENT '单位性质',
    `UnitTypeName` varchar(108) NULL COMMENT '单位性质名称',
    `TaxpayerId` varchar(108) NULL COMMENT '纳税人识别号',
    `TaxpayerName` varchar(1152) NULL COMMENT '纳税人名称',
    `TaxpayerType` tinyint NULL COMMENT '纳税人类型（1 一般纳税人，2 小规模纳税人）',
    `Principal` BIGINT NULL COMMENT '负责人',
    `PrincipalName` varchar(1152) NULL COMMENT '负责人名称',
    `BranchLeader` BIGINT NULL COMMENT '分管领导',
    `BranchLeaderlName` varchar(1152) NULL COMMENT '分管领导名称',
    `ContactId` varchar(150) NULL COMMENT '联系人',
    `ContactPhone` varchar(150) NULL COMMENT '联系电话',
    `Address` varchar(768) NULL COMMENT '联系地址',
    `Country` varchar(108) NULL COMMENT '国家地区',
    `Region` varchar(108) NULL COMMENT '行政区划',
    `Level` int NULL COMMENT '层级',
    `IsEnd` int NULL COMMENT '是否末级节点：0-否，1-是',
    `IsHqUnit` varchar(30) NULL COMMENT '是否总部单位：01-是，02-否',
    `IsRegionUnit` varchar(30) NULL COMMENT '是否省区单位：01-是，02-否',
    `IsTaxableEntity` int NULL COMMENT '是否应税企业',
    `StartTime` DATETIME NULL COMMENT '开始时间',
    `EndTime` DATETIME NULL COMMENT '结束时间',
    `Effectivedate` DATETIME NULL COMMENT '生效日期',
    `Expirationdate` DATETIME NULL COMMENT '失效日期',
    `Enabled` int NULL COMMENT '是否启用',
    `CreateId` varchar(1152) NULL COMMENT '创建者id',
    `CreateName` varchar(1152) NULL COMMENT '创建者名称',
    `CreateTime` DATETIME NULL COMMENT '创建时间',
    `ModifyId` varchar(1152) NULL COMMENT '修改人id',
    `ModifyName` varchar(1152) NULL COMMENT '修改人名称',
    `ModifyTime` DATETIME NULL COMMENT '修改时间',
    `RunTime` DATETIME DEFAULT NULL COMMENT '跑批时间'
)
ENGINE=OLAP
UNIQUE KEY(`EnterpriseId`)
COMMENT 'BIP_组织维度表'
DISTRIBUTED BY HASH(`EnterpriseId`) BUCKETS 10
PROPERTIES (
    "replication_allocation" = "tag.location.default: 3",
    "min_load_replica_num" = "-1",
    "is_being_synced" = "false",
    "storage_format" = "V2",
    "light_schema_change" = "true",
    "disable_auto_compaction" = "false"
);


INSERT OVERWRITE table dim.dim_bip_enterprise

with tmp as (
SELECT
    ooo.id                 AS EnterpriseId,
    ooo.code               AS EnterpriseCode,
    ooo.name               AS EnterpriseName,
    ooo.shortname          AS EnterpriseShortName,
    ooo.innercode          AS EnterpriseInnerCode,
    ooof.vcol25            AS IndustryId,
    ooo2.name                            AS IndustryName,
    ooof.vcol26            AS PlatformId,
    ooo3.name                            AS PlatformName,
    ooof.vcol27            AS DivitionId,
    ooo4.name                            AS DivitionName,
    CONCAT_WS('|',
        CASE WHEN LENGTH(ooo.innercode)/4 >= 1 THEN t1.id END,
        CASE WHEN LENGTH(ooo.innercode)/4 >= 2 THEN t2.id END,
        CASE WHEN LENGTH(ooo.innercode)/4 >= 3 THEN t3.id END,
        CASE WHEN LENGTH(ooo.innercode)/4 >= 4 THEN t4.id END,
        CASE WHEN LENGTH(ooo.innercode)/4 >= 5 THEN t5.id END,
        CASE WHEN LENGTH(ooo.innercode)/4 >= 6 THEN t6.id END,
        CASE WHEN LENGTH(ooo.innercode)/4 >= 7 THEN t7.id END,
        CASE WHEN LENGTH(ooo.innercode)/4 >= 8 THEN t8.id END,
        CASE WHEN LENGTH(ooo.innercode)/4 >= 9 THEN t9.id END
    ) AS EnterprisePath,
    CONCAT_WS('|',
        CASE WHEN LENGTH(ooo.innercode)/4 >= 1 THEN t1.name END,
        CASE WHEN LENGTH(ooo.innercode)/4 >= 2 THEN t2.name END,
        CASE WHEN LENGTH(ooo.innercode)/4 >= 3 THEN t3.name END,
        CASE WHEN LENGTH(ooo.innercode)/4 >= 4 THEN t4.name END,
        CASE WHEN LENGTH(ooo.innercode)/4 >= 5 THEN t5.name END,
        CASE WHEN LENGTH(ooo.innercode)/4 >= 6 THEN t6.name END,
        CASE WHEN LENGTH(ooo.innercode)/4 >= 7 THEN t7.name END,
        CASE WHEN LENGTH(ooo.innercode)/4 >= 8 THEN t8.name END,
        CASE WHEN LENGTH(ooo.innercode)/4 >= 9 THEN t9.name END
    ) AS EnterprisePathName,
    ooo.companytype        AS CompanyType,
    ooct.name                           AS CompanyTypeName,
    ooo.parentid           AS ParentId,
    ooo1.name                            AS ParentName,
    ooof.vcol14            AS BelongSector,
    obcd0.name                           AS BelongSectorName,
    ooo.exchangerate       AS ExchangeRate,
    obet.name                  AS ExchangeRateName,
    ooof.vcol22            AS UnitType,
    obcd3.name                           AS UnitTypeName,
    ooo.taxpayerid         AS TaxpayerId,
    ooo.taxpayername       AS TaxpayerName,
    ooo.taxpayertype       AS TaxpayerType,
    ooo.principal          AS Principal,
    obs1.name                           AS PrincipalName,
    ooo.branchleader       AS BranchLeader,
    obs2.name                           AS BranchLeaderName,
    ooo.contact            AS ContactId,
    ooo.telephone          AS ContactPhone,
    ooo.address            AS Address,
    ooo.countryzone        AS Country,
    ooo.region             AS Region,
    LENGTH(ooo.innercode)/4 AS Level,
    ooo.isend              AS IsEnd,
    obcd1.code             AS IsHqUnit,
    obcd2.code             AS IsRegionUnit,
    ooof.bcol1             AS IsTaxableEntity,
    ooo.start_time         AS StartTime,
    ooo.end_time           AS EndTime,
    ooo.effectivedate      AS Effectivedate,
    ooo.expirationdate     AS Expirationdate,
    ooo.enable             AS Enabled,
    ooo.creator            AS CreateId,
    obu1.name              AS CreateName,
    ooo.creationtime       AS CreateTime,
    ooo.modifier           AS ModifyId,
    obu2.name              AS ModifyName,
    ooo.modifiedtime       AS ModifyTime,
    NOW()                  AS RunTime
FROM ods_bip_iuap_apdoc_basedoc.ods_org_orgs ooo
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_org_orgs t1
    ON SUBSTRING(ooo.innercode, 1, 4) = t1.innercode
    AND LENGTH(t1.innercode)/4 = 1
    AND t1.orgtype = 1 AND t1.dr = 0 AND t1.enable IN (1, 2) AND t1.ytenant_id = 'j80zc0cv'
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_org_orgs t2
    ON SUBSTRING(ooo.innercode, 1, 8) = t2.innercode
    AND LENGTH(t2.innercode)/4 = 2
    AND t2.orgtype = 1 AND t2.dr = 0 AND t2.enable IN (1, 2) AND t2.ytenant_id = 'j80zc0cv'
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_org_orgs t3
    ON SUBSTRING(ooo.innercode, 1, 12) = t3.innercode
    AND LENGTH(t3.innercode)/4 = 3
    AND t3.orgtype = 1 AND t3.dr = 0 AND t3.enable IN (1, 2) AND t3.ytenant_id = 'j80zc0cv'
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_org_orgs t4
    ON SUBSTRING(ooo.innercode, 1, 16) = t4.innercode
    AND LENGTH(t4.innercode)/4 = 4
    AND t4.orgtype = 1 AND t4.dr = 0 AND t4.enable IN (1, 2) AND t4.ytenant_id = 'j80zc0cv'
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_org_orgs t5
    ON SUBSTRING(ooo.innercode, 1, 20) = t5.innercode
    AND LENGTH(t5.innercode)/4 = 5
    AND t5.orgtype = 1 AND t5.dr = 0 AND t5.enable IN (1, 2) AND t5.ytenant_id = 'j80zc0cv'
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_org_orgs t6
    ON SUBSTRING(ooo.innercode, 1, 24) = t6.innercode
    AND LENGTH(t6.innercode)/4 = 6
    AND t6.orgtype = 1 AND t6.dr = 0 AND t6.enable IN (1, 2) AND t6.ytenant_id = 'j80zc0cv'
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_org_orgs t7
    ON SUBSTRING(ooo.innercode, 1, 28) = t7.innercode
    AND LENGTH(t7.innercode)/4 = 7
    AND t7.orgtype = 1 AND t7.dr = 0 AND t7.enable IN (1, 2) AND t7.ytenant_id = 'j80zc0cv'
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_org_orgs t8
    ON SUBSTRING(ooo.innercode, 1, 32) = t8.innercode
    AND LENGTH(t8.innercode)/4 = 8
    AND t8.orgtype = 1 AND t8.dr = 0 AND t8.enable IN (1, 2) AND t8.ytenant_id = 'j80zc0cv'
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_org_orgs t9
    ON SUBSTRING(ooo.innercode, 1, 36) = t9.innercode
    AND LENGTH(t9.innercode)/4 = 9
    AND t9.orgtype = 1 AND t9.dr = 0 AND t9.enable IN (1, 2) AND t9.ytenant_id = 'j80zc0cv'
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_org_company_type ooct
    ON ooo.companytype = ooct.id AND ooct.dr = 0 AND ooct.enable = 1 AND ooct.ytenant_id = 'j80zc0cv'
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_org_orgs ooo1
    ON ooo.parentid = ooo1.id AND ooo1.orgtype = 1 AND ooo1.dr = 0 AND ooo1.enable IN (1, 2) AND ooo1.ytenant_id = 'j80zc0cv'
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_bd_exchangerate_type obet
    ON ooo.exchangerate = obet.id AND obet.dr = 0 AND obet.enable = 1 AND obet.ytenant_id = 'j80zc0cv'
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_bd_staff obs1
    ON ooo.principal = obs1.id AND obs1.dr = 0 AND obs1.enable IN (1, 2) AND obs1.ytenant_id = 'j80zc0cv'
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_bd_staff obs2
    ON ooo.branchleader = obs2.id AND obs2.dr = 0 AND obs2.enable IN (1, 2) AND obs2.ytenant_id = 'j80zc0cv'
LEFT JOIN ods_bip_iuap_apcom_auth.ods_ba_user obu1
    ON ooo.creator = obu1.id AND obu1.enable = 1 AND obu1.ytenant_id = 'j80zc0cv'
LEFT JOIN ods_bip_iuap_apcom_auth.ods_ba_user obu2
    ON ooo.modifier = obu2.id AND obu2.enable = 1 AND obu2.ytenant_id = 'j80zc0cv'
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_org_orgs_feature_1 ooof
    ON ooo.characterid = ooof.id AND ooof.ytenant_id = 'j80zc0cv'
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_bd_cust_doc obcd0
    ON ooof.vcol14 = obcd0.id AND obcd0.dr = 0 AND obcd0.enable = 1 AND obcd0.ytenant_id = 'j80zc0cv'
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_bd_cust_doc obcd1
    ON ooof.vcol15 = obcd1.id AND obcd1.dr = 0 AND obcd1.enable = 1 AND obcd1.ytenant_id = 'j80zc0cv'
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_bd_cust_doc obcd2
    ON ooof.vcol16 = obcd2.id AND obcd2.dr = 0 AND obcd2.enable = 1 AND obcd2.ytenant_id = 'j80zc0cv'
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_bd_cust_doc obcd3
    ON ooof.vcol22 = obcd3.id AND obcd3.dr = 0 AND obcd3.enable = 1 AND obcd3.ytenant_id = 'j80zc0cv'
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_org_orgs ooo2
    ON ooof.vcol25 = ooo2.id AND ooo2.orgtype = 1 AND ooo2.dr = 0 AND ooo2.enable IN (1, 2) AND ooo2.ytenant_id = 'j80zc0cv'
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_org_orgs ooo3
    ON ooof.vcol26 = ooo3.id AND ooo3.orgtype = 1 AND ooo3.dr = 0 AND ooo3.enable IN (1, 2) AND ooo3.ytenant_id = 'j80zc0cv'
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_org_orgs ooo4
    ON ooof.vcol27 = ooo4.id AND ooo4.orgtype = 1 AND ooo4.dr = 0 AND ooo4.enable IN (1, 2) AND ooo4.ytenant_id = 'j80zc0cv'
WHERE ooo.orgtype = 1 AND ooo.dr = 0 AND ooo.enable IN (1, 2) AND ooo.ytenant_id = 'j80zc0cv'
)
select *from tmp
where EnterprisePathName not like '北京大北农科技集团股份有限公司|集团单位|演示数据-测试%'
and EnterprisePathName not like  '大北农管理组织|演示数据-测试%'
and EnterprisePathName not like  '企业账号级'
and CompanyTypeName is not null
and EnterprisePathName like '北京大北农科技集团股份有限公司|%'
and  CompanyTypeName = '公司'
```

### dim_bip_market

```SQL
create table if not exists dim.dim_bip_market
(
        `MarketId` BIGINT NULL COMMENT '部门ID',
        `MarketCode` BIGINT NULL COMMENT '部门编码',
        `MarketName` varchar(1152) NULL COMMENT '部门名称',
        `MarketShortName` varchar(1152) NULL COMMENT '部门简称',
        `MarketInnerCode` varchar(2304) NULL COMMENT '部门内部码',
        `OrgId` BIGINT NULL COMMENT '所属组织',
    `OrgName` varchar(1152) NULL COMMENT '所属组织名称',
    OrgShortName varchar(1152) NULL COMMENT '所属组织简称',
    `MarketPath` varchar(2304) NULL COMMENT '部门根到节点路径',
    `MarketPathName` varchar(2304) NULL COMMENT '部门根到节点路径名称',
        `ParentId` BIGINT NULL COMMENT '上级节点',
    `ParentName` varchar(1152) NULL COMMENT '上级节点名称',
        `MarketType` BIGINT NULL COMMENT '部门性质',
    `MarketTypeName` varchar(108) NULL COMMENT '部门性质名称',
        `Principal` BIGINT NULL COMMENT '负责人',
    `PrincipalName` varchar(1152) NULL COMMENT '负责人名称',
          `BranchLeader` BIGINT NULL COMMENT '分管领导',
    `BranchLeaderlName` varchar(1152) NULL COMMENT '分管领导名称',
          `ContactId` varchar(150) NULL COMMENT '联系人',
          `ContactPhone` varchar(150) NULL COMMENT '联系电话',
          `Address` varchar(768) NULL COMMENT '联系地址',
          `Country` varchar(108) NULL COMMENT '国家地区',
          `Region` varchar(108) NULL COMMENT '行政区划',
          `Level` int NULL COMMENT '层级',
          `IsEnd` int NULL COMMENT '是否末级节点',
    `IsFinDept` varchar(30) NULL COMMENT '是否财务部门',
    `IsPigBusiness` varchar(30) NULL COMMENT '是否猪场业务',
    `IsClean` varchar(30) NULL COMMENT '是否清场期间',
          `StartTime` DATETIME NULL COMMENT '开始时间',
          `EndTime` DATETIME NULL COMMENT '结束时间',
          `Effectivedate` DATETIME NULL COMMENT '生效日期',
          `Expirationdate` DATETIME NULL COMMENT '失效日期',
          `Enabled` int NULL COMMENT '是否启用,1是启动2是停用',
          `CreateId` varchar(1152) NULL COMMENT '创建者id',
    `CreateName` varchar(1152) NULL COMMENT '创建者名称',
          `CreateTime` DATETIME NULL COMMENT '创建时间',
         `ModifyId` varchar(1152) NULL COMMENT '修改人id',
    `ModifyName` varchar(1152) NULL COMMENT '修改人名称',
          `ModifyTime` DATETIME NULL COMMENT '修改时间',
          `RunTime` DATETIME DEFAULT NULL COMMENT '跑批时间'
)
ENGINE=OLAP
UNIQUE KEY(`MarketId`)
COMMENT 'BIP_部门维度表'
DISTRIBUTED BY HASH(`MarketId`) BUCKETS 10
PROPERTIES (
    "replication_allocation" = "tag.location.default: 3",
    "min_load_replica_num" = "-1",
    "is_being_synced" = "false",
    "storage_format" = "V2",
    "light_schema_change" = "true",
    "disable_auto_compaction" = "false"
);




INSERT OVERWRITE TABLE dim.dim_bip_market
SELECT
    ooa.id                 AS MarketId,
    ooa.code               AS MarketCode,
    ooa.name               AS MarketName,
    ooa.shortname          AS MarketShortName,
    ooa.innercode          AS MarketInnerCode,
    ooa.parentorgid        AS OrgId,
    ooo.name               AS OrgName,
    ooo.shortname               AS OrgShortName,
    CONCAT_WS('|',
        CASE WHEN (LENGTH(ooa.innercode) - LENGTH(ooo.innercode)) / 4 >= 1 THEN t1.id END,
        CASE WHEN (LENGTH(ooa.innercode) - LENGTH(ooo.innercode)) / 4 >= 2 THEN t2.id END,
        CASE WHEN (LENGTH(ooa.innercode) - LENGTH(ooo.innercode)) / 4 >= 3 THEN t3.id END,
        CASE WHEN (LENGTH(ooa.innercode) - LENGTH(ooo.innercode)) / 4 >= 4 THEN t4.id END,
        CASE WHEN (LENGTH(ooa.innercode) - LENGTH(ooo.innercode)) / 4 >= 5 THEN t5.id END,
        CASE WHEN (LENGTH(ooa.innercode) - LENGTH(ooo.innercode)) / 4 >= 6 THEN t6.id END,
        CASE WHEN (LENGTH(ooa.innercode) - LENGTH(ooo.innercode)) / 4 >= 7 THEN t7.id END,
        CASE WHEN (LENGTH(ooa.innercode) - LENGTH(ooo.innercode)) / 4 >= 8 THEN t8.id END,
        CASE WHEN (LENGTH(ooa.innercode) - LENGTH(ooo.innercode)) / 4 >= 9 THEN t9.id END
    ) AS MarketPath,
    -- 部门路径名称
    CONCAT_WS('|',
        CASE WHEN (LENGTH(ooa.innercode) - LENGTH(ooo.innercode)) / 4 >= 1 THEN t1.name END,
        CASE WHEN (LENGTH(ooa.innercode) - LENGTH(ooo.innercode)) / 4 >= 2 THEN t2.name END,
        CASE WHEN (LENGTH(ooa.innercode) - LENGTH(ooo.innercode)) / 4 >= 3 THEN t3.name END,
        CASE WHEN (LENGTH(ooa.innercode) - LENGTH(ooo.innercode)) / 4 >= 4 THEN t4.name END,
        CASE WHEN (LENGTH(ooa.innercode) - LENGTH(ooo.innercode)) / 4 >= 5 THEN t5.name END,
        CASE WHEN (LENGTH(ooa.innercode) - LENGTH(ooo.innercode)) / 4 >= 6 THEN t6.name END,
        CASE WHEN (LENGTH(ooa.innercode) - LENGTH(ooo.innercode)) / 4 >= 7 THEN t7.name END,
        CASE WHEN (LENGTH(ooa.innercode) - LENGTH(ooo.innercode)) / 4 >= 8 THEN t8.name END,
        CASE WHEN (LENGTH(ooa.innercode) - LENGTH(ooo.innercode)) / 4 >= 9 THEN t9.name END
    ) AS MarketPathName,
    ooa.parentid           AS ParentId,
    ooa2.name              AS ParentName,
    ooa.depttype           AS MarketType,
    oodt.name              AS MarketTypeName,
    ooa.principal          AS Principal,
    obs1.name              AS PrincipalName,
    ooa.branchleader       AS BranchLeader,
    obs2.name              AS BranchLeaderName,
    ooa.contact            AS ContactId,
    ooa.telephone          AS ContactPhone,
    ooa.address            AS Address,
    ooa.countryzone        AS Country,
    ooa.region             AS Region,
    (LENGTH(ooa.innercode) - LENGTH(ooo.innercode)) / 4 AS Level,
    ooa.isend              AS IsEnd,
    obcd0.name             AS IsFinDept,
    obcd1.name             AS IsPigBusiness,
    ooaf.bcol1             AS IsClean,
    ooaf.dcol1             AS StartTime,
    ooaf.dcol2             AS EndTime,
    ooa.effectivedate      AS Effectivedate,
    ooa.expirationdate     AS Expirationdate,
    ooa.enable             AS Enabled,
    ooa.creator            AS CreateId,
    obu1.name              AS CreateName,
    ooa.creationtime       AS CreateTime,
    ooa.modifier           AS ModifyId,
    obu2.name              AS ModifyName,
    ooa.modifiedtime       AS ModifyTime,
    NOW()                  AS RunTime
FROM ods_bip_iuap_apdoc_basedoc.ods_org_admin ooa
-- 关联所属单位（获取单位 innercode 用于计算部门偏移）
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_org_orgs ooo
    ON ooa.parentorgid = ooo.id
    AND ooo.orgtype = 1
    AND ooo.dr = 0
    AND ooo.enable IN (1, 2)
    AND ooo.ytenant_id = 'j80zc0cv'
-- 关联上级部门（用于取父部门名称）
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_org_admin ooa2
    ON ooa.parentid = ooa2.id
    AND ooa2.orgtype = 2
    AND ooa2.dr = 0
    AND ooa2.enable IN (1, 2)
    AND ooa2.ytenant_id = 'j80zc0cv'
-- 关联部门层级 t1（一级部门）
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_org_admin t1
    ON SUBSTRING(ooa.innercode, 1, LENGTH(ooo.innercode) + 4) = t1.innercode
    AND t1.orgtype = 2
    AND LENGTH(t1.innercode) = LENGTH(ooo.innercode) + 4
    AND t1.dr = 0
    AND t1.enable IN (1, 2)
    AND t1.ytenant_id = 'j80zc0cv'
-- 关联部门层级 t2（二级部门）
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_org_admin t2
    ON SUBSTRING(ooa.innercode, 1, LENGTH(ooo.innercode) + 8) = t2.innercode
    AND t2.orgtype = 2
    AND LENGTH(t2.innercode) = LENGTH(ooo.innercode) + 8
    AND t2.dr = 0
    AND t2.enable IN (1, 2)
    AND t2.ytenant_id = 'j80zc0cv'
-- 关联部门层级 t3（三级部门）
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_org_admin t3
    ON SUBSTRING(ooa.innercode, 1, LENGTH(ooo.innercode) + 12) = t3.innercode
    AND t3.orgtype = 2
    AND LENGTH(t3.innercode) = LENGTH(ooo.innercode) + 12
    AND t3.dr = 0
    AND t3.enable IN (1, 2)
    AND t3.ytenant_id = 'j80zc0cv'
-- 关联部门层级 t4（四级部门）
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_org_admin t4
    ON SUBSTRING(ooa.innercode, 1, LENGTH(ooo.innercode) + 16) = t4.innercode
    AND t4.orgtype = 2
    AND LENGTH(t4.innercode) = LENGTH(ooo.innercode) + 16
    AND t4.dr = 0
    AND t4.enable IN (1, 2)
    AND t4.ytenant_id = 'j80zc0cv'
-- 关联部门层级 t5（五级部门）
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_org_admin t5
    ON SUBSTRING(ooa.innercode, 1, LENGTH(ooo.innercode) + 20) = t5.innercode
    AND t5.orgtype = 2
    AND LENGTH(t5.innercode) = LENGTH(ooo.innercode) + 20
    AND t5.dr = 0
    AND t5.enable IN (1, 2)
    AND t5.ytenant_id = 'j80zc0cv'
-- 关联部门层级 t6（六级部门）
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_org_admin t6
    ON SUBSTRING(ooa.innercode, 1, LENGTH(ooo.innercode) + 24) = t6.innercode
    AND t6.orgtype = 2
    AND LENGTH(t6.innercode) = LENGTH(ooo.innercode) + 24
    AND t6.dr = 0
    AND t6.enable IN (1, 2)
    AND t6.ytenant_id = 'j80zc0cv'
-- 关联部门层级 t7（七级部门）
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_org_admin t7
    ON SUBSTRING(ooa.innercode, 1, LENGTH(ooo.innercode) + 28) = t7.innercode
    AND t7.orgtype = 2
    AND LENGTH(t7.innercode) = LENGTH(ooo.innercode) + 28
    AND t7.dr = 0
    AND t7.enable IN (1, 2)
    AND t7.ytenant_id = 'j80zc0cv'
-- 关联部门层级 t8（八级部门）
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_org_admin t8
    ON SUBSTRING(ooa.innercode, 1, LENGTH(ooo.innercode) + 32) = t8.innercode
    AND t8.orgtype = 2
    AND LENGTH(t8.innercode) = LENGTH(ooo.innercode) + 32
    AND t8.dr = 0
    AND t8.enable IN (1, 2)
    AND t8.ytenant_id = 'j80zc0cv'
-- 关联部门层级 t9（九级部门）
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_org_admin t9
    ON SUBSTRING(ooa.innercode, 1, LENGTH(ooo.innercode) + 36) = t9.innercode
    AND t9.orgtype = 2
    AND LENGTH(t9.innercode) = LENGTH(ooo.innercode) + 36
    AND t9.dr = 0
    AND t9.enable IN (1, 2)
    AND t9.ytenant_id = 'j80zc0cv'
-- 关联部门性质
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_org_dept_type oodt
    ON ooa.depttype = oodt.id
    AND oodt.dr = 0
    AND oodt.enable = 1
    AND oodt.ytenant_id = 'j80zc0cv'
-- 关联负责人
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_bd_staff obs1
    ON ooa.principal = obs1.id
    AND obs1.dr = 0
    AND obs1.enable IN (1, 2)
    AND obs1.ytenant_id = 'j80zc0cv'
-- 关联分管领导
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_bd_staff obs2
    ON ooa.branchleader = obs2.id
    AND obs2.dr = 0
    AND obs2.enable IN (1, 2)
    AND obs2.ytenant_id = 'j80zc0cv'
-- 关联创建人
LEFT JOIN ods_bip_iuap_apcom_auth.ods_ba_user obu1
    ON ooa.creator = obu1.id
    AND obu1.enable = 1
    AND obu1.ytenant_id = 'j80zc0cv'
-- 关联修改人
LEFT JOIN ods_bip_iuap_apcom_auth.ods_ba_user obu2
    ON ooa.modifier = obu2.id
    AND obu2.enable = 1
    AND obu2.ytenant_id = 'j80zc0cv'
-- 关联自定义特征
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_org_admin_feature_1 ooaf
    ON ooa.deptcharacterid = ooaf.id
    AND ooaf.ytenant_id = 'j80zc0cv'
-- 关联自定义特征——是否财务部门
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_bd_cust_doc obcd0
    ON ooaf.vcol17 = obcd0.id
    AND obcd0.dr = 0
    AND obcd0.enable = 1
    AND obcd0.ytenant_id = 'j80zc0cv'
-- 关联自定义特征——是否猪场业务
LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_bd_cust_doc obcd1
    ON ooaf.vcol18 = obcd1.id
    AND obcd1.dr = 0
    AND obcd1.enable = 1
    AND obcd1.ytenant_id = 'j80zc0cv'
-- 只要单架构的部门
inner join
 (
         select id
         from  ods_bip_iuap_apdoc_basedoc.ods_org_orgs ooo
        where innercode like 'EQTB%' and innercode not like 'EQTBDY4EQIZK%'
        and orgtype = 1 AND dr = 0 AND enable IN (1, 2) AND ytenant_id = 'j80zc0cv'
 ) ss on ooa.parentorgid = ss.id
 WHERE ooa.orgtype = 2
    AND ooa.dr = 0
    AND ooa.enable IN (1, 2)
    AND ooa.ytenant_id = 'j80zc0cv'
-- 只取当前年的版本
    and year(ooaf.dcol2) = year(now());
```

### dim_crm_customer

```SQL
CREATE TABLE IF not EXISTS dim.dim_crm_customer (
  CustomerId BIGINT NULL COMMENT '客户ID',
  CustomerName VARCHAR(765) COMMENT '客户名称', -- 上移动
  ShortName VARCHAR(60) COMMENT '客户名称简写', -- 上移动
  MdmCode VARCHAR(150) COMMENT 'MDM代码',
  IsPersonal BOOLEAN NULL COMMENT '是否个人客户',
  CustomerTypeId BIGINT COMMENT '客户分类id;客户分类：直销猪场/分销网点/代工公司/区域生态圈',
  CustomerTypeName VARCHAR(60) COMMENT '客户分类名称',
  LegalName VARCHAR(765) COMMENT '法人姓名',
  LegalPhone VARCHAR(60) COMMENT '法人电话',
  PrincipalName VARCHAR(60) COMMENT '负责人姓名',
  PrincipalPhone VARCHAR(60) COMMENT '负责人电话',
  UniformCode VARCHAR(765) COMMENT '统一社会信用代码',
  AreaCode VARCHAR(765) COMMENT '地区编码',
  AreaName varchar(300) COMMENT '地区名称',
  Address VARCHAR(765) COMMENT '详细地址',
  Longitude DECIMAL(38,18) COMMENT '经度',
  Latitude DECIMAL(38,18) COMMENT '纬度',
  EnterpriseTypeId BIGINT COMMENT '企业类型id（eg:民营/股份/国企/合资 etc）',
  EnterpriseTypeName VARCHAR(60) COMMENT '企业类型名称',
  IndustryTypeInfo VARCHAR(15360) COMMENT '所属行业类型(json)',
  SourceCodeId BIGINT COMMENT '客户来源id',
  SourceCodeName VARCHAR(60) COMMENT '客户来源代码',
  CustomerLevelId BIGINT COMMENT '客户级别id',
  CustomerLevelName VARCHAR(60) COMMENT '客户级别名称',
  CustomerCreditLevelId BIGINT COMMENT '客户信用级别id',
  CustomerCreditLevelName VARCHAR(60) COMMENT '客户信用级别名称',
  UnitRelatedType BIGINT COMMENT '单位关联类型code',
  UnitRelatedName VARCHAR(150) COMMENT '单位关联类型名称',
  GroupRelatedType BIGINT COMMENT '集团关联类型code',
  GroupRelatedName VARCHAR(150) COMMENT '集团关联类型名称',
  CooperationTypeId BIGINT COMMENT '合作类型Id',
  CooperationTypeName VARCHAR(60) COMMENT '合作类型名称',
  CooperationModeId BIGINT COMMENT '合作模式id',
  CooperationModeName VARCHAR(60) COMMENT '合作模式名称',
  CustomerStatusId BIGINT COMMENT '客户状态id',
  CustomerStatusName VARCHAR(60) COMMENT '客户状态名称:合作客户,流失客户,商机客户,立项客户,线索客户',
  BusinessRange VARCHAR(765) COMMENT '业务范围',
  RegisterTime DATETIME COMMENT '注册时间',
  IsAuthenticated BOOLEAN NULL COMMENT '是否认证',
  AuthenticatedTime DATETIME COMMENT '认证时间',
  DisabledDate DATETIME COMMENT '禁用日期',
  OpenAccountStatus TINYINT NULL DEFAULT '0' COMMENT '开户状态(0-未开户，1-开户成功)',
  Remarks VARCHAR(2700) COMMENT '备注',
  RegisteredCapital VARCHAR(90) COMMENT '注册资本',
  PaidInCapital VARCHAR(90) COMMENT '实收资本',
  SowNumPerMonth INT NULL DEFAULT '0' COMMENT '母猪存栏（头/月）',
  FatNumPerMonth INT NULL DEFAULT '0' COMMENT '肥猪存栏（头/月）',
  FatOutNumPerYear INT NULL DEFAULT '0' COMMENT '肥猪出栏（头/年）',
  Label VARCHAR(500) COMMENT '标签：目标，激活',
  ActivateDate DATETIME COMMENT '激活日期',
  Enabled TINYINT DEFAULT '1' COMMENT '启用标识（1启用/0停用/2删除）',
  CreatedId BIGINT NULL COMMENT '创建人Id',
  CreatedName VARCHAR(150) COMMENT '创建人姓名',
  CreatedTime DATETIME NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  ModifyId BIGINT COMMENT '更新人id',
  ModifyName VARCHAR(150) COMMENT '更新人姓名',
  ModifyTime DATETIME DEFAULT CURRENT_TIMESTAMP COMMENT '更新时间',
  RunTime datetime DEFAULT NULL COMMENT '跑批时间'
) ENGINE = OLAP UNIQUE KEY (CustomerId) COMMENT 'CRM_客户维度表' DISTRIBUTED BY HASH (CustomerId) BUCKETS 10 PROPERTIES (
  "replication_allocation" = "tag.location.default: 3",
  "min_load_replica_num" = "-1",
  "is_being_synced" = "false",
  "storage_medium" = "ssd",
  "storage_format" = "V2",
  "inverted_index_storage_format" = "V1",
  "enable_unique_key_merge_on_write" = "true",
  "light_schema_change" = "true",
  "disable_auto_compaction" = "false",
  "enable_single_replica_compaction" = "false",
  "group_commit_interval_ms" = "10000",
  "group_commit_data_bytes" = "134217728",
  "enable_mow_light_delete" = "false"
);

insert overwrite table dim.dim_crm_customer
SELECT
  -- 主表字段
  t1.id,
  t1.customer_name AS customerName,
  t1.short_name AS shortName,
  t1.mdm_code AS mdmCode,
  t1.is_personal AS isPersonal,
  t1.customer_type_id AS customerTypeId,
  t1.customer_type AS customerType,
  t1.operator_name AS operatorName,
  t1.operator_phone AS operatorPhone,
  t1.principal_name AS principalName,
  t1.principal_phone AS principalPhone,
  t1.uniform_code AS uniformCode,
  t1.area_code AS areaCode,
  t3.name as areaName,
  t1.address,
  t1.longitude,
  t1.latitude,
  t1.enterprise_type_id AS enterpriseTypeId,
  t1.enterprise_type AS enterpriseType,
  t1.industry_type_info AS industryTypeInfo,
  t1.source_code_id AS sourceCodeId,
  t1.source_code AS sourceCode,
  t1.customer_level_id AS customerLevelId,
  t1.customer_level AS customerLevel,
  t1.customer_credit_level_id AS customerCreditLevelId,
  t1.customer_credit_level AS customerCreditLevel,
  t1.unit_related_type AS unitRelatedType,
  t1.unit_related AS unitRelated,
  t1.group_related_type AS groupRelatedType,
  t1.group_related AS groupRelated,
  t1.cooperation_type_id AS cooperationTypeId,
  t1.cooperation_type AS cooperationType,
  t1.cooperation_mode_id AS cooperationModeId,
  t1.cooperation_mode AS cooperationMode,
  t1.customer_status_id AS customerStatusId,
  t1.customer_status AS customerStatus,
  t1.business_range AS businessRange,
  t1.register_at AS registerAt,
  t1.is_authenticated AS isAuthenticated,
  t1.authenticated_at AS authenticatedAt,
  t1.disabled_at AS disabledAt,
  t1.open_account_status AS openAccountStatus,
  t1.remarks,
  t1.registered_capital AS registeredCapital,
  t1.paid_in_capital AS paidInCapital,
  t2.sow_count AS sowCount,
  t2.fat_count AS fatCount,
  t2.fat_out_count AS fatOutCount,
  t2.label,
  t2.activate_on AS activateOn,
  t1.profile_state AS profileState,
  t1.created_by AS createdBy,
  t1.created_name AS createdName,
  t1.created_on AS createdOn,
  t1.updated_by AS updatedBy,
  t1.updated_name AS updatedName,
  t1.updated_on AS updatedOn,
  now ()
FROM
  ods_crm_qlw_mk_uniondigital.ods_crm_customer_profile t1
  LEFT JOIN ods_crm_qlw_mk_uniondigital.ods_crm_customer_profile_ext t2 ON t1.id = t2.customer_id
  LEFT JOIN ods_crm_qlw_mk_uniondigital.ods_crm_district_code t3 on t1.area_code = t3.code
WHERE
  t1.profile_state IN (1, 0)
  AND t2.status IN (1, 0);
```

### dim_crm_customer_enterprise

```SQL
CREATE TABLE if not exists dim.dim_crm_customer_enteprise (
  `Id` bigint DEFAULT NULL COMMENT 'Id',
  `CustomerId` bigint DEFAULT NULL COMMENT '客户Id',
  `CustomerName` VARCHAR(150) DEFAULT NULL COMMENT '客户名称',
  `EnterpriseId` BIGINT NULL COMMENT '单位ID',
  `EnterpriseFullName` VARCHAR(300) NULL COMMENT '单位全称',
  `EnterpriseName` VARCHAR(300) NULL COMMENT '单位名称',
  `MarketId` BIGINT NULL COMMENT '部门ID',
  `MarketName` VARCHAR(300) NULL COMMENT '部门名称',
  `PersonId` bigint DEFAULT NULL COMMENT '服务人员Id',
  `PersonName` VARCHAR(150) DEFAULT NULL COMMENT '服务人员名称',
  `FarmId` bigint DEFAULT NULL COMMENT '所属客户猪场id',
  `FarmName` VARCHAR(150) DEFAULT NULL COMMENT '所属客户猪场名称',
  `ServiceItem` VARCHAR(2400) DEFAULT NULL COMMENT '服务内容（JSON格式）',
  `IsMaster` VARCHAR(60) DEFAULT NULL COMMENT '主要负责人标识',
  `IsSaleman` VARCHAR(60) DEFAULT NULL COMMENT '销售负责人标识',
  `IsDefault` VARCHAR(60) DEFAULT NULL COMMENT '默认标识',
  `Enabled` tinyint DEFAULT NULL COMMENT '启用标识（0：停用/1：启用/2：删除）',
  `Remarks` VARCHAR(600) DEFAULT NULL COMMENT '备注',
  `CreatedId` bigint DEFAULT NULL COMMENT '创建人Id',
  `CreatedName` varchar(150) DEFAULT NULL COMMENT '创建人名称',
  `CreatedTime` datetime DEFAULT NULL COMMENT '创建时间',
  `ModifyId` bigint DEFAULT NULL COMMENT '更新人id',
  `ModifyName` varchar(150) DEFAULT NULL COMMENT '更新人名称',
  `ModifyTime` datetime DEFAULT NULL COMMENT '更新时间',
  `RunTime` datetime DEFAULT NULL COMMENT '跑批时间'
) ENGINE = OLAP UNIQUE KEY (`Id`) COMMENT 'CRM_客户使用单位维度表' DISTRIBUTED BY HASH (`Id`) BUCKETS 8 PROPERTIES (
  "replication_allocation" = "tag.location.default: 3",
  "min_load_replica_num" = "-1",
  "is_being_synced" = "false",
  "storage_format" = "V2",
  "light_schema_change" = "true",
  "disable_auto_compaction" = "false"
);


insert overwrite table dim.dim_crm_customer_enteprise
SELECT
  ccss.id AS Id,
  ccss.customer_id AS CustomerId,
  ccp.customer_name AS CustomerName,
  CAST(t1.unit_id AS BIGINT)  as EnterpriceId,
  org1.name as EnterpriseName,
  org1.shortname as EnterpriseShortName,
  CAST(t1.dept_id AS BIGINT)  as MarketId,
  org.name as MarketName,
  ccss.staff_id AS StaffId,
  ccss.staff_name AS StaffName,
  ccss.farm_id AS FarmId,
  cpfp.farm_name AS FarmName,
  ccss.service_item AS ServiceItem,
  ccss.is_master AS IsMaster,
  ccss.is_saleman AS IsSaleman,
  ccss.is_default AS IsDefault,
  ccss.enabled AS Enabled,
  ccss.remarks AS Remarks,
  ccss.created_by AS CreatedId,
  ccss.created_name AS CreatedName,
  ccss.created_on AS CreatedTime,
  ccss.updated_by AS ModifyId,
  ccss.updated_name AS ModifyName,
  ccss.updated_on AS ModifyTime,
  NOW () AS RunTime
FROM
  ods_crm_qlw_mk_uniondigital.ods_crm_customer_service_staff ccss
  LEFT JOIN ods_crm_qlw_mk_uniondigital.ods_crm_customer_profile ccp ON ccss.customer_id = ccp.Id
  and ccp.profile_state in (0, 1)
  LEFT JOIN ods_crm_qlw_mk_uniondigital.ods_crm_pig_farm_profile cpfp ON ccss.farm_id = cpfp.Id
  and cpfp.status in (0, 1)
  LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_bd_staff t1 ON ccss.staff_id = t1.weixin
  AND t1.dr = 0
  AND t1.enable IN (1, 2)
  AND t1.candidate_flag = 0
  AND t1.tenantid = 'j80zc0cv'
  LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_org_admin org ON t1.dept_id = org.id
  AND org.dr = 0
  AND org.tenantid = 'j80zc0cv'
  LEFT JOIN ods_bip_iuap_apdoc_basedoc.ods_org_orgs org1 ON t1.unit_id = org1.id
  AND org.dr = 0
  AND org.tenantid = 'j80zc0cv'
WHERE
  ccss.enabled IN (0, 1)
```

### dwd_crm_mkt_leads

```SQL

CREATE TABLE IF NOT EXISTS dwd.dwd_crm_mkt_leads (
  `LeadId` bigint DEFAULT NULL COMMENT '线索Id',
  `CustomerId` bigint DEFAULT NULL COMMENT '客户客档Id',
  `LeadNo` VARCHAR(96) DEFAULT NULL COMMENT '线索编号',
  `LeadsContent` VARCHAR(1200) DEFAULT NULL COMMENT '线索内容',
  `SourceCodeId` bigint DEFAULT NULL COMMENT '线索来源Id',
  `SourceCodeName` VARCHAR(60) DEFAULT NULL COMMENT '线索来源名称',
  `CustomerName` VARCHAR(300) DEFAULT NULL COMMENT '客户名称',
  `CustomerTypeId` bigint DEFAULT NULL COMMENT '客户分类Id',
  `CustomerTypeName` VARCHAR(60) DEFAULT NULL COMMENT '客户分类名称',
  `IsPersonal` TINYINT DEFAULT NULL COMMENT '企业/个人标识（0：企业/1：个人）',
  `CompanyName` VARCHAR(600) DEFAULT NULL COMMENT '企业名称',
  `CreditCode` VARCHAR(150) DEFAULT NULL COMMENT '统一社会信用代码',
  `CertificationStatus` tinyint DEFAULT NULL COMMENT '认证状态：0-未认证，1-已认证，2-认证失败',
  `CertificationStatusName` VARCHAR(60) DEFAULT NULL COMMENT '认证状态名称',
  `CertificationCustomerName` VARCHAR(150) DEFAULT NULL COMMENT '认证时的客户姓名',
  `CertificationIdCard` VARCHAR(300) DEFAULT NULL COMMENT '认证时的身份证号（加密存储）',
  `CertificationOperatorId` bigint DEFAULT NULL COMMENT '认证操作人Id',
  `CertificationTime` DATETIME DEFAULT NULL COMMENT '认证时间',
  `ProvinceId` bigint DEFAULT NULL COMMENT '省Id',
  `ProvinceName` VARCHAR(150) DEFAULT NULL COMMENT '省名称',
  `CityId` bigint DEFAULT NULL COMMENT '市Id',
  `CityName` VARCHAR(150) DEFAULT NULL COMMENT '市名称',
  `CountyId` bigint DEFAULT NULL COMMENT '区县Id',
  `CountyName` VARCHAR(150) DEFAULT NULL COMMENT '区县名称',
  `AreaCode` VARCHAR(60) DEFAULT NULL COMMENT '行政区编码',
  `Address` VARCHAR(300) DEFAULT NULL COMMENT '详细地址',
  `Longitude` DECIMAL(18, 9) DEFAULT NULL COMMENT '经度',
  `Latitude` DECIMAL(18, 9) DEFAULT NULL COMMENT '纬度',
  `BreedTypeId` bigint DEFAULT NULL COMMENT '养殖类型Id',
  `BreedTypeName` VARCHAR(60) DEFAULT NULL COMMENT '养殖类型名称',
  `FarmName` VARCHAR(600) DEFAULT NULL COMMENT '猪场名称',
  `PigFarmId` bigint DEFAULT NULL COMMENT '关联猪场Id',
  `TotalSowPig` int DEFAULT NULL COMMENT '母猪存栏数量(头)',
  `TotalBoarPig` int DEFAULT NULL COMMENT '公猪存栏数量(头)',
  `TotalPigletPig` int DEFAULT NULL COMMENT '仔猪存栏数量(头)',
  `TotalStockMarketPig` int DEFAULT NULL COMMENT '肥猪存栏数量(头)',a
  `LeadsStatus` tinyint DEFAULT NULL COMMENT '线索状态(0:待跟进/1:已沟通/2:已转化/3:无效)',
  `LeadsStatusName` VARCHAR(60) DEFAULT NULL COMMENT '线索状态名称',
  `LeadsIntent` tinyint DEFAULT NULL COMMENT '线索意向（0：有意向/1：无意向/2：不确定）',
  `LeadsIntentName` VARCHAR(60) DEFAULT NULL COMMENT '线索意向名称',
  `LastFollowUpAt` DATETIME DEFAULT NULL COMMENT '最后一次跟进时间',
  `NextFollowUpAt` DATETIME DEFAULT NULL COMMENT '下次跟进时间',
  `FirstFollowUpAt` DATETIME DEFAULT NULL COMMENT '首次跟进时间',
  `FollowUpCount` int DEFAULT NULL COMMENT '跟进次数合计',
  `OpportunityId` bigint DEFAULT NULL COMMENT '关联商机Id',
  `OpportunityName` VARCHAR(300) DEFAULT NULL COMMENT '关联商机名称',
  `OpportunityDesc` VARCHAR(9000) DEFAULT NULL COMMENT '机会描述',
  `InvalidReason` VARCHAR(1500) DEFAULT NULL COMMENT '无效原因',
  `InfoCompleteness` DECIMAL(5, 2) DEFAULT NULL COMMENT '信息完整度百分比',
  `Enabled` TINYINT DEFAULT NULL COMMENT '数据状态：0-停用，1-启用',
  `Remarks` VARCHAR(2700) DEFAULT NULL COMMENT '备注',
  `CreatedId` bigint DEFAULT NULL COMMENT '创建人Id',
  `CreatedName` VARCHAR(150) DEFAULT NULL COMMENT '创建人名称',
  `CreatedTime` DATETIME DEFAULT NULL COMMENT '创建时间',
  `ModifyId` bigint DEFAULT NULL COMMENT '更新人Id',
  `ModifyName` VARCHAR(150) DEFAULT NULL COMMENT '更新人名称',
  `ModifyTime` DATETIME DEFAULT NULL COMMENT '更新时间',
  `RunTime` DATETIME DEFAULT NULL COMMENT '跑批时间'
)
ENGINE=OLAP
DUPLICATE KEY(`LeadId`, `CustomerId`)
COMMENT '业务线索事实表'
DISTRIBUTED BY HASH(`LeadId`, `CustomerId`) BUCKETS 10
PROPERTIES (
    "replication_allocation" = "tag.location.default: 3",
    "min_load_replica_num" = "-1",
    "is_being_synced" = "false",
    "storage_format" = "V2",
    "light_schema_change" = "true",
    "disable_auto_compaction" = "false"
);

INSERT OVERWRITE TABLE dwd.dwd_crm_mkt_leads
SELECT
    cl.Id                              AS LeadId,                  *-- 线索Id*
    cl.customer_id                     AS CustomerId,              *-- 客户客档Id*
    cl.lead_no                         AS LeadNo,                  *-- 线索编号*
    cl.leads_content                   AS LeadsContent,            *-- 线索内容*
    cl.source_code_id                  AS SourceCodeId,            *-- 线索来源Id*
    cl.source_code                     AS SourceCodeName,          *-- 线索来源名称*
    cl.customer_name                   AS CustomerName,            *-- 客户名称*
    cl.customer_type_id                AS CustomerTypeId,          *-- 客户分类Id*
    cl.customer_type                   AS CustomerTypeName,        *-- 客户分类名称*
    CAST(cl.is_personal AS TINYINT)    AS IsPersonal,              *-- 企业/个人标识（0：企业/1：个人）*
    cl.company_name                    AS CompanyName,             *-- 企业名称*
    cl.credit_code                     AS CreditCode,              *-- 统一社会信用代码*
    cl.certification_status            AS CertificationStatus,     *-- 认证状态：0-未认证，1-已认证，2-认证失败*
    CASE cl.certification_status
        WHEN 0 THEN '未认证'
        WHEN 1 THEN '已认证'
        WHEN 2 THEN '认证失败'
    END                                AS CertificationStatusName, *-- 认证状态名称*
    cl.certification_customer_name     AS CertificationCustomerName, *-- 认证时的客户姓名*
    cl.certification_id_card           AS CertificationIdCard,     *-- 认证时的身份证号（加密存储）*
    cl.certification_operator_id       AS CertificationOperatorId, *-- 认证操作人Id*
    cl.certification_time              AS CertificationTime,       *-- 认证时间*
    cl.province_id                     AS ProvinceId,              *-- 省Id*
    cl.province                        AS ProvinceName,            *-- 省名称*
    cl.city_id                         AS CityId,                  *-- 市Id*
    cl.city                            AS CityName,                *-- 市名称*
    cl.county_id                       AS CountyId,                *-- 区县Id*
    cl.county                          AS CountyName,              *-- 区县名称*
    cl.area_code                       AS AreaCode,                *-- 行政区编码*
    cl.address                         AS Address,                 *-- 详细地址*
    cl.longitude                       AS Longitude,               *-- 经度*
    cl.latitude                        AS Latitude,                *-- 纬度*
    cl.breed_type_id                   AS BreedTypeId,             *-- 养殖类型Id*
    cl.breed_type_name                 AS BreedTypeName,           *-- 养殖类型名称*
    cl.farm_name                       AS FarmName,                *-- 猪场名称*
    cl.pig_farm_id                     AS PigFarmId,               *-- 关联猪场Id*
    cl.total_sow_pig                   AS TotalSowPig,             *-- 母猪存栏数量(头)*
    cl.total_boar_pig                  AS TotalBoarPig,            *-- 公猪存栏数量(头)*
    cl.total_piglet_pig                AS TotalPigletPig,          *-- 仔猪存栏数量(头)*
    cl.total_stock_market_pig          AS TotalStockMarketPig,     *-- 肥猪存栏数量(头)*
    cl.leads_status                    AS LeadsStatus,             *-- 线索状态(0:待跟进/1:已沟通/2:已转化/3:无效)*
    CASE cl.leads_status
        WHEN 0 THEN '待跟进'
        WHEN 1 THEN '已沟通'
        WHEN 2 THEN '已转化'
        WHEN 3 THEN '无效'
    END                                AS LeadsStatusName,         *-- 线索状态名称*
    cl.leads_intent                    AS LeadsIntent,             *-- 线索意向（0：有意向/1：无意向/2：不确定）*
    CASE cl.leads_intent
        WHEN 0 THEN '有意向'
        WHEN 1 THEN '无意向'
        WHEN 2 THEN '不确定'
    END                                AS LeadsIntentName,         *-- 线索意向名称*
    cl.last_follow_up_at               AS LastFollowUpAt,          *-- 最后一次跟进时间*
    cl.next_follow_up_at               AS NextFollowUpAt,          *-- 下次跟进时间*
    cl.first_follow_up_at              AS FirstFollowUpAt,         *-- 首次跟进时间*
    cl.follow_up_count                 AS FollowUpCount,           *-- 跟进次数合计*
    cl.opportunity_id                  AS OpportunityId,           *-- 关联商机Id*
    co.opportunity_name                AS OpportunityName,         *-- 关联商机名称*
    cl.opportunity_desc                AS OpportunityDesc,         *-- 机会描述*
    cl.invalid_reason                  AS InvalidReason,           *-- 无效原因*
    cl.info_completeness               AS InfoCompleteness,        *-- 信息完整度百分比*
    cl.data_status                     AS Enabled,                 *-- 数据状态：0-停用，1-启用*
    cl.remarks                         AS Remarks,                 *-- 备注*
    cl.created_by                      AS CreatedId,               *-- 创建人Id*
    cl.created_name                    AS CreatedName,             *-- 创建人名称*
    cl.created_on                      AS CreatedTime,             *-- 创建时间*
    cl.updated_by                      AS ModifyId,                *-- 更新人Id*
    cl.updated_name                    AS ModifyName,              *-- 更新人名称*
    cl.updated_on                      AS ModifyTime,              *-- 更新时间*
    NOW()                              AS RunTime                  *-- 跑批时间*
FROM ods_crm_qlw_mk_uniondigital.ods_crm_leads cl
LEFT JOIN ods_crm_qlw_mk_uniondigital.ods_crm_opportunity co
    ON cl.opportunity_id = co.id
    AND co.enabled IN (0, 1)
WHERE cl.data_status IN (0, 1);
```

### dwd_crm_mkt_opportunity

```SQL
CREATE TABLE IF NOT EXISTS dwd.dwd_crm_mkt_opportunity (
  `OpportunityId` bigint DEFAULT NULL COMMENT '商机Id',
  `CustomerId` bigint DEFAULT NULL COMMENT '客户Id',
  `OpportunityCode` VARCHAR(60) DEFAULT NULL COMMENT '商机代码',
  `OpportunityName` VARCHAR(300) DEFAULT NULL COMMENT '商机名称',
  `OpportunityTypeId` bigint DEFAULT NULL COMMENT '商机类型Id',
  `OpportunityTypeName` VARCHAR(150) DEFAULT NULL COMMENT '商机类型名称',
  `MarketActivityId` bigint DEFAULT NULL COMMENT '市场活动Id',
  `MarketActivityName` VARCHAR(60) DEFAULT NULL COMMENT '市场活动名称',
  `CustomerName` VARCHAR(255) DEFAULT NULL COMMENT '客户名称',
  `Source` tinyint DEFAULT NULL COMMENT '商机来源（0:商机创建，1:客户开发创建）',
  `Description` VARCHAR(3000) DEFAULT NULL COMMENT '商机描述',
  `StageId` bigint DEFAULT NULL COMMENT '当前阶段Id',
  `StageName` VARCHAR(150) DEFAULT NULL COMMENT '当前阶段名称',
  `StageOperatorType` tinyint DEFAULT NULL COMMENT '商机阶段操作类型，0-自动，1-手动',
  `OpportunityStage` VARCHAR(3000) DEFAULT NULL COMMENT '商机阶段(JSON格式)',
  `CloseDate` DATETIME DEFAULT NULL COMMENT '商机关闭时间',
  `OpportunityFee` DECIMAL(18, 6) DEFAULT NULL COMMENT '商机金额',
  `Status` tinyint DEFAULT NULL COMMENT '生命周期:1草稿/2已提交',
  `OpportunityLevel` tinyint DEFAULT NULL COMMENT '合作可能性等级1-4',
  `InfoCompleteness` DECIMAL(5, 2) DEFAULT NULL COMMENT '信息完整度百分比',
  `LastCommunicationOn` DATETIME DEFAULT NULL COMMENT '最近有效沟通时间',
  `FollowUpRemindedOn` DATETIME DEFAULT NULL COMMENT '30天无推进提醒时间',
  `ReturnedToLeadOn` DATETIME DEFAULT NULL COMMENT '退回线索时间',
  `PigFarmName` VARCHAR(300) DEFAULT NULL COMMENT '猪场名称(一场一项目)',
  `BreedingTypeId` bigint DEFAULT NULL COMMENT '养殖类型字典Id',
  `BreedingTypeName` VARCHAR(150) DEFAULT NULL COMMENT '养殖类型名称',
  `CustomerSourceId` bigint DEFAULT NULL COMMENT '客户来源字典Id',
  `CustomerSourceName` VARCHAR(150) DEFAULT NULL COMMENT '客户来源名称',
  `MarketInventoryId` bigint DEFAULT NULL COMMENT '关联用料盘点主表Id',
  `EquityRemarks` VARCHAR(2700) DEFAULT NULL COMMENT '股权结构备注(非结构化)',
  `LobCode` VARCHAR(60) DEFAULT NULL COMMENT '业务线代码（预留）',
  `Enabled` TINYINT DEFAULT NULL COMMENT '启用状态:0禁用/1启用/2删除',
  `Remarks` VARCHAR(2700) DEFAULT NULL COMMENT '备注',
  `CreatedId` bigint DEFAULT NULL COMMENT '创建人Id',
  `CreatedName` VARCHAR(150) DEFAULT NULL COMMENT '创建人名称',
  `CreatedTime` DATETIME DEFAULT NULL COMMENT '创建时间',
  `ModifyId` bigint DEFAULT NULL COMMENT '更新人Id',
  `ModifyName` VARCHAR(150) DEFAULT NULL COMMENT '更新人名称',
  `ModifyTime` DATETIME DEFAULT NULL COMMENT '更新时间',
  `RunTime` DATETIME DEFAULT NULL COMMENT '跑批时间'
)
ENGINE=OLAP
DUPLICATE KEY(`OpportunityId`, `CustomerId`)
COMMENT '商机信息事实表'
DISTRIBUTED BY HASH(`OpportunityId`, `CustomerId`) BUCKETS 10
PROPERTIES (
    "replication_allocation" = "tag.location.default: 3",
    "min_load_replica_num" = "-1",
    "is_being_synced" = "false",
    "storage_format" = "V2",
    "light_schema_change" = "true",
    "disable_auto_compaction" = "false"
);

INSERT OVERWRITE TABLE dwd.dwd_crm_mkt_opportunity
SELECT
    co.id                              AS OpportunityId,           *-- 商机Id*
    co.customer_id                     AS CustomerId,              *-- 客户Id*
    co.opportunity_code                AS OpportunityCode,         *-- 商机代码*
    co.opportunity_name                AS OpportunityName,         *-- 商机名称*
    co.opportunity_type_id             AS OpportunityTypeId,       *-- 商机类型Id*
    COALESCE(co.opportunity_type, cot.name) AS OpportunityTypeName, *-- 商机类型名称*
    co.market_activity_id              AS MarketActivityId,        *-- 市场活动Id*
    co.market_activity                 AS MarketActivityName,      *-- 市场活动名称*
    ccp.customer_name                  AS CustomerName,            *-- 客户名称*
    co.source                          AS Source,                  *-- 商机来源（0:商机创建，1:客户开发创建）*
    co.description                     AS Description,             *-- 商机描述*
    co.stage_id                        AS StageId,                 *-- 当前阶段Id*
    cos.stage_name                     AS StageName,               *-- 当前阶段名称*
    co.stage_operator_type             AS StageOperatorType,       *-- 商机阶段操作类型，0-自动，1-手动*
    co.opportunity_stage               AS OpportunityStage,        *-- 商机阶段(JSON格式)*
    co.close_date                      AS CloseDate,               *-- 商机关闭时间*
    co.opportunity_fee                 AS OpportunityFee,          *-- 商机金额*
    co.status                          AS Status,                  *-- 生命周期:1草稿/2已提交*
    co.opportunity_level               AS OpportunityLevel,        *-- 合作可能性等级1-4*
    co.info_completeness               AS InfoCompleteness,        *-- 信息完整度百分比*
    co.last_communication_on           AS LastCommunicationOn,     *-- 最近有效沟通时间*
    co.follow_up_reminded_on           AS FollowUpRemindedOn,      *-- 30天无推进提醒时间*
    co.returned_to_lead_on             AS ReturnedToLeadOn,        *-- 退回线索时间*
    co.pig_farm_name                   AS PigFarmName,             *-- 猪场名称(一场一项目)*
    co.breeding_type_id                AS BreedingTypeId,          *-- 养殖类型字典Id*
    cdc_breed.name                     AS BreedingTypeName,        *-- 养殖类型名称*
    co.customer_source_id              AS CustomerSourceId,        *-- 客户来源字典Id*
    cdc_source.name                    AS CustomerSourceName,      *-- 客户来源名称*
    co.market_inventory_id             AS MarketInventoryId,       *-- 关联用料盘点主表Id*
    co.equity_remarks                  AS EquityRemarks,           *-- 股权结构备注(非结构化)*
    co.lob_code                        AS LobCode,                 *-- 业务线代码（预留）*
    co.enabled                         AS Enabled,                 *-- 启用状态:0禁用/1启用/2删除*
    co.remarks                         AS Remarks,                 *-- 备注*
    co.created_by                      AS CreatedId,               *-- 创建人Id*
    co.created_name                    AS CreatedName,             *-- 创建人名称*
    co.created_on                      AS CreatedTime,             *-- 创建时间*
    co.updated_by                      AS ModifyId,                *-- 更新人Id*
    co.updated_name                    AS ModifyName,              *-- 更新人名称*
    co.updated_on                      AS ModifyTime,              *-- 更新时间*
    NOW()                              AS RunTime                  *-- 跑批时间*
FROM ods_crm_qlw_mk_uniondigital.ods_crm_opportunity co
LEFT JOIN ods_crm_qlw_mk_uniondigital.ods_crm_customer_profile ccp
    ON co.customer_id = ccp.Id
    AND ccp.profile_state IN (0, 1)
LEFT JOIN ods_crm_qlw_mk_uniondigital.ods_crm_opportunity_stage cos
    ON co.stage_id = cos.id
LEFT JOIN ods_crm_qlw_mk_uniondigital.ods_crm_opportunity_type cot
    ON co.opportunity_type_id = cot.Id
LEFT JOIN ods_crm_qlw_mk_uniondigital.ods_crm_dict_catalog cdc_breed
    ON co.breeding_type_id = cdc_breed.Id
    AND cdc_breed.parent_code = '202212071732370001'
LEFT JOIN ods_crm_qlw_mk_uniondigital.ods_crm_dict_catalog cdc_source
    ON co.customer_source_id = cdc_source.Id
    AND cdc_source.parent_code = '2507121016210000200'
WHERE co.enabled IN (0, 1);
```

### dwd_crm_mkt_projectproposal

```SQL
CREATE TABLE IF NOT EXISTS dwd.dwd_crm_mkt_projectproposal (
    ProjectId               BIGINT        NOT NULL COMMENT '项目ID',
    ProjectNo               VARCHAR(60)   COMMENT '立项编号',
    ProjectName             VARCHAR(300)  COMMENT '项目名称',
    -- 客户
    CustomerId              BIGINT        COMMENT '客户ID',
    CustomerName            VARCHAR(300)  COMMENT '客户名称',
    -- 猪场
    PigFarmId               BIGINT        COMMENT '猪场ID',
    PigFarmName             VARCHAR(150)  COMMENT '猪场名称',
    -- 项目经理
    ManagerId               BIGINT        COMMENT '项目经理用户ID',
    ManagerName             VARCHAR(60)   COMMENT '项目经理姓名',
    -- 商机
    OpportunityId           BIGINT        COMMENT '商机ID',
    OpportunityName         VARCHAR(300)  COMMENT '商机名称',
    -- 养殖类型
    BreedingTypeId          BIGINT        COMMENT '养殖类型ID',
    BreedingTypeName        VARCHAR(60)   COMMENT '养殖类型',
    -- 业务状态
    Status                  TINYINT       COMMENT '项目业务状态;0待启动,10推进中,20已转合作,30退回商机,40失败',
    StatusName              VARCHAR(60)   COMMENT '项目业务状态名称',
    FlowStatus              TINYINT       COMMENT '审批状态;0草稿,10审批中,20通过,30驳回,40撤回',
    FlowStatusName          VARCHAR(60)   COMMENT '审批状态名称',
    ProposalStatus          TINYINT       COMMENT '数据状态;0禁用,1启用,2删除',
    ProposalStatusName      VARCHAR(60)   COMMENT '数据状态名称',
    -- 存栏度量
    TotalStockMarketPig     INT           COMMENT '肥猪存栏',
    TotalSowPig             INT           COMMENT '母猪存栏',
    -- 计划与实际日期
    PlannedStartDate        DATE          COMMENT '计划开始日期',
    PlannedEndDate          DATE          COMMENT '计划结束日期',
    ActualStartDate         DATE          COMMENT '实际开始日期',
    ActualEndDate           DATE          COMMENT '实际结束日期',
    CauseFailure            VARCHAR(1200) COMMENT '失败原因',
    -- json
    RequirementSelections   VARCHAR(6000) COMMENT '需求分析JSON',
    FeedIngredientsJson     VARCHAR(3000) COMMENT '饲料配方JSON',
    -- 资源方案 - 切入产品
    InitialProductCategoryId   BIGINT        COMMENT '切入产品种类ID',
    InitialProductCategoryName VARCHAR(60)   COMMENT '产品种类名称',
    -- 资源方案 - 产品
    ProductAdvantage        VARCHAR(1200) COMMENT '产品核心优势',
    ProductPolicy           VARCHAR(1200) COMMENT '产品价格政策',
    ProductExpectedEffect   VARCHAR(1200) COMMENT '产品预期效果',
    -- 资源方案 - 服务
    ServiceTechnical        VARCHAR(1200) COMMENT '技术服务内容',
    ServiceExpectedEffect   VARCHAR(1200) COMMENT '服务预期效果',
    ServiceAfterSalesGuarantee VARCHAR(1200) COMMENT '售后保障',
    -- 资源方案 - 资金
    FinanceCreditLimitAmount    DECIMAL(18,6) COMMENT '信用额度(元)',
    FinancePaymentTermPolicy    VARCHAR(1200) COMMENT '账期政策',
    FinanceExpectedEffect        VARCHAR(60)   COMMENT '资金预期效果',
    FinanceOtherSupport          VARCHAR(60)   COMMENT '资金其他支持',
    -- 目标
    AnnualTarget            DECIMAL(18,6) COMMENT '销售年目标(吨)',
    FirstOrderTarget        DECIMAL(18,6) COMMENT '首单目标(吨)',
    -- 所有者
    OwnerId                 BIGINT        COMMENT '所有者ID',
    OwnerName               VARCHAR(150)  COMMENT '所有者姓名',
    -- 审计
    CreateId                BIGINT        COMMENT '创建人ID',
    CreateName              VARCHAR(150)  COMMENT '创建人姓名',
    CreateTime              DATETIME      COMMENT '创建时间',
    ModifyId                BIGINT        COMMENT '修改人ID',
    ModifyName              VARCHAR(150)  COMMENT '修改人姓名',
    ModifyTime              DATETIME      COMMENT '修改时间',
    RunTime                 DATETIME      COMMENT '跑批时间'
) ENGINE = OLAP
DUPLICATE KEY (ProjectId)
COMMENT '项目立项事实表'
DISTRIBUTED BY HASH (ProjectId) BUCKETS 10
PROPERTIES (
    "replication_num" = "3"
);

INSERT OVERWRITE TABLE dwd.dwd_crm_mkt_projectproposal
SELECT
    p.id                                AS ProjectId,                 -- 项目ID
    p.project_no                        AS ProjectNo,                 -- 立项编号
    p.project_name                      AS ProjectName,               -- 项目名称
    p.customer_id                       AS CustomerId,                -- 客户ID
    c.customer_name                     AS CustomerName,              -- 客户名称(来自客户档案)
    p.pig_farm_id                       AS PigFarmId,                 -- 猪场ID
    p.pig_farm_name                     AS PigFarmName,               -- 猪场名称
    p.manager_id                        AS ManagerId,                 -- 项目经理用户ID
    p.manager_name                      AS ManagerName,               -- 项目经理姓名
    p.opportunity_id                    AS OpportunityId,             -- 商机ID
    co.opportunity_name                 AS OpportunityName,         -- 商机名称
    p.breeding_type_id                  AS BreedingTypeId,            -- 养殖类型ID
    p.breeding_type                     AS BreedingTypeName,              -- 养殖类型
    p.status                            AS Status,                    -- 项目业务状态
    CASE p.status
        WHEN 0 THEN '待启动'
        WHEN 10 THEN '推进中'
        WHEN 20 THEN '已转合作'
        WHEN 30 THEN '退回商机'
        WHEN 40 THEN '项目失败'
    END                                 AS StatusName,                -- 项目业务状态名称
    p.flow_status                       AS FlowStatus,                -- 审批状态
    CASE p.flow_status
        WHEN 0 THEN '草稿'
        WHEN 10 THEN '审批中'
        WHEN 20 THEN '审批通过'
        WHEN 30 THEN '审批驳回'
        WHEN 40 THEN '已撤回'
    END                                 AS FlowStatusName,            -- 审批状态名称
    p.proposal_status                   AS ProposalStatus,            -- 数据状态
    CASE p.proposal_status
        WHEN 0 THEN '禁用'
        WHEN 1 THEN '启用'
        WHEN 2 THEN '删除'
    END                                 AS ProposalStatusName,        -- 数据状态名称
    p.total_stock_market_pig            AS TotalStockMarketPig,       -- 肥猪存栏
    p.total_sow_pig                     AS TotalSowPig,               -- 母猪存栏
    p.planned_start_date                AS PlannedStartDate,          -- 计划开始日期
    p.planned_end_date                  AS PlannedEndDate,            -- 计划结束日期
    p.actual_start_date                 AS ActualStartDate,           -- 实际开始日期
    p.actual_end_date                   AS ActualEndDate,             -- 实际结束日期
    p.cause_failure                     AS CauseFailure,              -- 失败原因
    p.requirement_selections            AS RequirementSelections,     -- 需求分析JSON
    p.feed_ingredients_json             AS FeedIngredientsJson,       -- 饲料配方JSON
    r.initial_product_category_id       AS InitialProductCategoryId,  -- 切入产品种类ID
    r.initial_product_category_name     AS InitialProductCategoryName,-- 产品种类名称
    r.product_advantage                 AS ProductAdvantage,          -- 产品核心优势
    r.product_policy                    AS ProductPolicy,             -- 产品价格政策
    r.product_expected_effect           AS ProductExpectedEffect,     -- 产品预期效果
    r.service_technical                 AS ServiceTechnical,          -- 技术服务内容
    r.service_expected_effect           AS ServiceExpectedEffect,     -- 服务预期效果
    r.service_after_sales_guarantee     AS ServiceAfterSalesGuarantee,-- 售后保障
    r.finance_credit_limit_amount       AS FinanceCreditLimitAmount,  -- 信用额度(元)
    r.finance_payment_term_policy       AS FinancePaymentTermPolicy,  -- 账期政策
    r.finance_expected_effect           AS FinanceExpectedEffect,     -- 资金预期效果
    r.finance_other_support             AS FinanceOtherSupport,       -- 资金其他支持
    r.annual_target                     AS AnnualTarget,              -- 销售年目标(吨)
    r.first_order_target                AS FirstOrderTarget,          -- 首单目标(吨)
    p.owner_id                          AS OwnerId,                   -- 所有者ID
    p.owner_name                        AS OwnerName,                 -- 所有者姓名
    p.created_by                        AS CreateId,                  -- 创建人ID
    p.created_name                      AS CreateName,                -- 创建人姓名
    p.created_on                        AS CreateTime,                -- 创建时间
    p.updated_by                        AS ModifyId,                  -- 修改人ID
    p.updated_name                      AS ModifyName,                -- 修改人姓名
    p.updated_on                        AS ModifyTime,                -- 修改时间
    NOW()                               AS RunTime                    -- 跑批时间
FROM ods_crm_qlw_mk_uniondigital.ods_crm_project_proposal p
LEFT JOIN ods_crm_qlw_mk_uniondigital.ods_crm_project_proposal_resource r
    ON p.id = r.project_id
LEFT JOIN ods_crm_qlw_mk_uniondigital.ods_crm_customer_profile c
    ON p.customer_id = c.id
Left join ods_crm_qlw_mk_uniondigital.ods_crm_opportunity co
    on co.id = p.opportunity_id
WHERE p.proposal_status = 1;
```

### dwd_crm_mkt_customervisit

```TypeScript
CREATE TABLE IF NOT EXISTS dwd.dwd_crm_mkt_customervisit (
  `VisitId` bigint DEFAULT NULL COMMENT '拜访记录Id' ,
  `VisitPlanId` bigint DEFAULT NULL COMMENT '拜访计划Id' ,
  `CustomerId` bigint DEFAULT NULL COMMENT '客户Id' ,
  `CustomerName` VARCHAR(255) DEFAULT NULL COMMENT '客户名称' ,
  `ContactId` bigint DEFAULT NULL COMMENT '联系人Id' ,
  `ContactName` VARCHAR(60) DEFAULT NULL COMMENT '联系人名称' ,
  `ContactTitle` VARCHAR(60) DEFAULT NULL COMMENT '联系人职务' ,
  `VisitTypeId` bigint DEFAULT NULL COMMENT '拜访类型Id' ,
  `VisitTypeName` VARCHAR(60) DEFAULT NULL COMMENT '拜访类型名称' ,
  `VisitPurpose` VARCHAR(60) DEFAULT NULL COMMENT '拜访目的' ,
  `VisitMtdId` bigint DEFAULT NULL COMMENT '拜访方式Id' ,
  `VisitMtdName` VARCHAR(300) DEFAULT NULL COMMENT '拜访方式名称' ,
  `VisitContent` VARCHAR(6000) DEFAULT NULL COMMENT '拜访主要内容' ,
  `VisitResult` VARCHAR(1200) DEFAULT NULL COMMENT '拜访成果' ,
  `ActualDate` DATE DEFAULT NULL COMMENT '实际拜访日期' ,
  `ActualStartTime` DATETIME DEFAULT NULL COMMENT '实际拜访开始时间' ,
  `ActualEndTime` DATETIME DEFAULT NULL COMMENT '实际拜访结束时间' ,
  `Location` VARCHAR(300) DEFAULT NULL COMMENT '拜访位置' ,
  `NextStep` VARCHAR(3000) DEFAULT NULL COMMENT '下一步计划' ,
  `NextContactDate` DATE DEFAULT NULL COMMENT '下次联系时间' ,
  `Participant` VARCHAR(6000) DEFAULT NULL COMMENT '客户方参会人员(JSON格式)' ,
  `CustomerFeedback` VARCHAR(6000) DEFAULT NULL COMMENT '客户反馈' ,
  `CustomerConcern` VARCHAR(6000) DEFAULT NULL COMMENT '客户主要关注点（JSON格式，标签）' ,
  `VoiceDuration` VARCHAR(300) DEFAULT NULL COMMENT '语音时长' ,
  `VoicePath` VARCHAR(600) DEFAULT NULL COMMENT '语音地址' ,
  `RelatedOpportunityId` bigint DEFAULT NULL COMMENT '关联商机id' ,
  `IsEffective` tinyint DEFAULT NULL COMMENT '有效拜访标识(0:无效/1:有效)' ,
  `Enabled` TINYINT DEFAULT NULL COMMENT '启用标识（0:禁用/1:启用/2:删除）' ,
  `CreatedId` bigint DEFAULT NULL COMMENT '创建人Id',
  `CreatedName` varchar(150) DEFAULT NULL COMMENT '创建人名称',
  `CreatedTime` datetime DEFAULT NULL COMMENT '创建时间',
  `ModifyId` bigint DEFAULT NULL COMMENT '更新人id',
  `ModifyName` varchar(150) DEFAULT NULL COMMENT '更新人名称',
  `ModifyTime` datetime DEFAULT NULL COMMENT '更新时间',
  `RunTime` datetime DEFAULT NULL COMMENT '跑批时间'
)
ENGINE=OLAP
DUPLICATE KEY(`VisitId`, `VisitPlanId`, `CustomerId`)
COMMENT '拜访客户记录事实表'
DISTRIBUTED BY HASH(`VisitId`, `VisitPlanId`, `CustomerId`) BUCKETS 8
PROPERTIES (
    "replication_allocation" = "tag.location.default: 3",
    "min_load_replica_num" = "-1",
    "is_being_synced" = "false",
    "storage_format" = "V2",
    "light_schema_change" = "true",
    "disable_auto_compaction" = "false"
);







INSERT OVERWRITE TABLE  dwd.dwd_crm_mkt_customervisit
select
    ccvr.Id AS VisitId,
    ccvr.plan_id AS VisitPlanId,
    ccvr.customer_id AS CustomerId,
    ccp.customer_name AS CustomerName,
    ccvr.contact_id AS ContactId,
    ccvr.contact_name AS ContactName,
    ccvr.contact_title AS ContactTitle,
    ccvr.visit_type_id AS VisitTypeId,
    ccvr.visit_type AS VisitTypeName,
    ccvr.visit_purpose AS VisitPurpose,
    ccvr.visit_mtd AS VisitMtdId,
    cvtc.name AS VisitMtdName,
    ccvr.visit_content AS VisitContent,
    ccvr.visit_result AS VisitResult,
    ccvr.actual_date AS ActualDate,
    ccvr.actual_start_time AS ActualStartTime,
    ccvr.actual_end_time AS ActualEndTime,
    ccvr.location AS Location,
    ccvr.next_step AS NextStep,
    ccvr.next_contact_date AS NextContactDate,
    ccvr.participant AS Participant,
    ccvr.customer_feedback AS CustomerFeedback,
    ccvr.customer_concern AS CustomerConcern,
    ccvr.voice_duration AS VoiceDuration,
    ccvr.voice_path AS VoicePath,
    ccvr.related_opportunity_id AS RelatedOpportunityId,
    ccvr.is_effective AS IsEffective,
    ccvr.status AS Enabled,
    ccvr.created_by AS CreatedId,
    ccvr.created_name AS CreatedName,
    ccvr.created_on AS CreatedTime,
    ccvr.updated_by AS ModifyId,
    ccvr.updated_name AS ModifyName,
    ccvr.updated_on AS ModifyTime,
    NOW() AS RunTime
from ods_crm_qlw_mk_uniondigital.ods_crm_customer_visit_record ccvr
left join ods_crm_qlw_mk_uniondigital.ods_crm_customer_profile ccp on ccvr.customer_id = ccp.Id and ccp.profile_state in (0,1)
left join ods_crm_qlw_mk_uniondigital.ods_crm_visit_type_code cvtc on ccvr.visit_mtd = cvtc.id
where ccvr.status in (0,1)
```

### dwd_oa_mkt_customerprofit

```SQL
-- name OA_市场_利润明细事实表
 -- datasourcename dbn数据中台_doris
 -- datasourcetype mysql
 -- dbname dwd
 -- author 任营
 -- createtime 2026-06-30 16:21:54




CREATE TABLE IF NOT EXISTS dwd.dwd_oa_mkt_customerprofit (
    -- 唯一标识，使用表体自增 RecordID 作为主键
    RecordId                BIGINT        NOT NULL COMMENT '明细记录ID（表体原主键）',

    -- 表头信息
    DataDate                DATE          NOT NULL COMMENT '单据日期',
    RemarksHeader           VARCHAR(6144) DEFAULT '' COMMENT '表头备注（原始长度2048，按3倍适配Doris）',
    GroupId                 BIGINT        NOT NULL COMMENT '集团ID',
    GroupName               VARCHAR(200)  NOT NULL DEFAULT '' COMMENT '集团名称',
    OwnerId                 BIGINT        NOT NULL COMMENT '制单人ID',
    OwnerName               VARCHAR(200)  NOT NULL DEFAULT '' COMMENT '制单人名称',
    CreatedDate             DATETIME      NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '单据创建日期',

    -- 表体关联字段
    NumericalOrder          BIGINT        NOT NULL COMMENT '流水号（主表流水号）',
    NumericalOrderDetail    BIGINT        NOT NULL COMMENT '明细流水号',
    Guid                    CHAR(36)      DEFAULT NULL COMMENT '全球唯一关键字',

    -- 业务维度
    MarketId                BIGINT        DEFAULT NULL COMMENT '部门ID',
    MarketName              VARCHAR(200)  NOT NULL DEFAULT '' COMMENT '部门名称',
    OrgId                   BIGINT        DEFAULT NULL COMMENT '管理组织ID',
    OrgName                 VARCHAR(200)  NOT NULL DEFAULT '' COMMENT '管理组织名称',
    PersonId                BIGINT        DEFAULT NULL COMMENT '项目经理ID',
    PersonName              VARCHAR(200)  NOT NULL DEFAULT '' COMMENT '项目经理名称',
    CustomerId              BIGINT        DEFAULT NULL COMMENT '客户ID',
    CustomerName            VARCHAR(200)  NOT NULL DEFAULT '' COMMENT '客户名称',

    -- 存栏与销量
    SowQuantity             DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '母猪存栏',
    FatQuantity             DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '肥猪存栏',
    StandardQuantity        DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '标准销量',
    Quantity                DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '销量',
    ConvertQuantity         DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '折合销量',
    QuantityRatio           DECIMAL(18,4) NOT NULL DEFAULT 0.0000 COMMENT '用量比例',

    -- 收入与毛利
    Amount                  DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '销售额',
    AmountNet               DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '销售净额',
    StandardSalesProfit     DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '标准毛利',
    SalesProfit             DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '实际毛利',

    -- 各项成本与费用
    FactoryCost             DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '工厂管理费用',
    Carriage                DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '运费',
    AdjustCost              DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '调整成本',
    FactoryProfit           DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '工厂利润',
    CapitalCost             DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '资金成本',
    ServiceCost             DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '服务成本',
    ProjectCost             DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '项目经理费用',
    ProvinceCost            DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '省区费用',
    PromotionCost           DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '促销费用',
    CustomerProfit          DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '客户利润',

    -- 效率指标
    CapitalEfficiency       DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '资金效率',
    ServiceEfficiency       DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '服务效率',

    -- 明细备注与修改时间
    Remarks_Detail          VARCHAR(6144) DEFAULT '' COMMENT '明细备注（原始长度2048，按3倍适配Doris）',
    ModifiedDate            DATETIME      NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '明细修改日期',

    -- 跑批时间
    RunTime               DATETIME      NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '跑批时间'
)
DUPLICATE KEY (RecordID, DataDate)
COMMENT '客户利润事实表'
DISTRIBUTED BY HASH(RecordID) BUCKETS 10
PROPERTIES (
    "replication_num" = "3"
);



INSERT OVERWRITE TABLE dwd.dwd_oa_mkt_customerprofit
SELECT
    d.RecordID                AS RecordId,
    h.DataDate                AS DataDate,
    h.Remarks                 AS RemarksHeader,
    h.EnterpriseID            AS GroupId,
    COALESCE(ent.EnterpriseName, '')   AS GroupName,          -- 来自 ods_biz_enterprise
    h.OwnerID                 AS OwnerId,
    COALESCE(owner.Name, '')           AS OwnerName,          -- 来自 ods_hr_person
    h.CreatedDate             AS CreatedDate,
    d.NumericalOrder          AS NumericalOrder,
    d.NumericalOrderDetail    AS NumericalOrderDetail,
    d.Guid                    AS Guid,
    d.MarketID                AS MarketId,
    COALESCE(mkt.SortName, '')       AS MarketName,         -- 来自 ods_biz_market
    d.SortID                  AS OrgId,
    COALESCE(org.SortName, '')         AS OrgName,            -- 来自 ods_bsorganizationsort
    d.PersonID                AS PersonId,
    COALESCE(person.Name, '')          AS PersonName,         -- 来自 ods_hr_person
    d.CustomerID              AS CustomerId,
    COALESCE(cust.CustomerName, '')    AS CustomerName,       -- 来自 ods_sa_customer
    d.SowQuantity             AS SowQuantity,
    d.FatQuantity             AS FatQuantity,
    d.StandardQuantity        AS StandardQuantity,
    d.Quantity                AS Quantity,
    d.ConvertQuantity         AS ConvertQuantity,
    d.QuantityRatio           AS QuantityRatio,
    d.Amount                  AS Amount,
    d.AmountNet               AS AmountNet,
    d.StandardSalesProfit     AS StandardSalesProfit,
    d.SalesProfit             AS SalesProfit,
    d.FactoryCost             AS FactoryCost,
    d.Carriage                AS Carriage,
    d.AdjustCost              AS AdjustCost,
    d.FactoryProfit           AS FactoryProfit,
    d.CapitalCost             AS CapitalCost,
    d.ServiceCost             AS ServiceCost,
    d.ProjectCost             AS ProjectCost,
    d.ProvinceCost            AS ProvinceCost,
    d.PromotionCost           AS PromotionCost,
    d.CustomerProfit          AS CustomerProfit,
    d.CapitalEfficiency       AS CapitalEfficiency,
    d.ServiceEfficiency       AS ServiceEfficiency,
    d.Remarks                 AS Remarks_Detail,
    d.ModifiedDate            AS ModifiedDate,
    NOW()                     AS RunTime
FROM ods_oa_nxin_qlw_business.ods_sa_customerprofit h
INNER JOIN ods_oa_nxin_qlw_business.ods_sa_customerprofitdetail d
    ON h.NumericalOrder = d.NumericalOrder
LEFT JOIN ods_oa_qlw_nxin_com.ods_biz_enterprise ent
    ON h.EnterpriseID = ent.EnterpriseID
LEFT JOIN ods_oa_nxin_qlw_business.ods_hr_person owner
    ON h.OwnerID = owner.bo_id
LEFT JOIN ods_oa_qlw_nxin_com.ods_bsorganizationsort mkt
    ON d.MarketID = mkt.SortID
LEFT JOIN ods_oa_qlw_nxin_com.ods_bsorganizationsort org
    ON d.SortID = org.SortID
LEFT JOIN ods_oa_qlw_nxin_com.ods_hr_person person
    ON d.PersonID = person.PersonID
LEFT JOIN ods_oa_nxin_qlw_business.ods_sa_customer cust
    ON d.CustomerID = cust.CustomerID and h.EnterpriseID = cust.EnterpriseID and cust.IsUse = 1;

```

### dwd_oa_mkt_customerdevelopment

```SQL
CREATE TABLE IF NOT EXISTS dwd.dwd_oa_mkt_customerdevelopment (
    RecordId                BIGINT        NOT NULL COMMENT '明细记录ID（表体原主键）',
    DataDate                DATE          NOT NULL COMMENT '单据日期',
    RemarksHeader           VARCHAR(6144) DEFAULT '' COMMENT '表头备注',
    GroupId                 BIGINT        NOT NULL COMMENT '集团ID',
    GroupName               VARCHAR(200)  NOT NULL DEFAULT '' COMMENT '集团名称',
    OwnerId                 BIGINT        NOT NULL COMMENT '制单人ID',
    OwnerName               VARCHAR(200)  NOT NULL DEFAULT '' COMMENT '制单人名称',
    CreatedDate             DATETIME      NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '单据创建日期',
    NumericalOrder          BIGINT        NOT NULL COMMENT '流水号（主表流水号）',
    NumericalOrderDetail    BIGINT        NOT NULL COMMENT '明细流水号',
    Guid                    CHAR(36)      DEFAULT NULL COMMENT '全球唯一关键字',
    MarketId                BIGINT        DEFAULT NULL COMMENT '部门ID',
    MarketName              VARCHAR(200)  NOT NULL DEFAULT '' COMMENT '部门名称',
    OrgId                   BIGINT        DEFAULT NULL COMMENT '管理组织ID',
    OrgName                 VARCHAR(200)  NOT NULL DEFAULT '' COMMENT '管理组织名称',
    PersonId                BIGINT        DEFAULT NULL COMMENT '项目经理ID',
    PersonName              VARCHAR(200)  NOT NULL DEFAULT '' COMMENT '项目经理名称',
    OnlineIncrement         DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '线索增量',
    OnlineStock             DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '线索存量',
    OnlineSowQuantity       DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '线索母猪存栏',
    OnlineFatQuantity       DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '线索肥猪存栏',
    BusinessIncrement       DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '商机增量',
    BusinessChurn           DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '商机流失',
    BusinessStock           DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '商机存量',
    BusinessSowQuantity     DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '商机母猪存栏',
    BusinessFatQuantity     DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '商机肥猪存栏',
    ProjectIncrement        DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '项目增量',
    ProjectChurn            DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '项目流失',
    ProjectStock            DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '项目存量',
    ProjectCooperate        DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '项目合作',
    ProjectSuccessRate      DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '项目累计成功率',
    ProjectSowQuantity      DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '项目母猪存栏',
    ProjectFatQuantity      DECIMAL(18,2) NOT NULL DEFAULT 0.00 COMMENT '项目肥猪存栏',
    Remarks_Detail          VARCHAR(6144) DEFAULT '' COMMENT '明细备注',
    ModifiedDate            DATETIME      NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '明细修改日期',
    RunTime                 DATETIME      NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '跑批时间'
)
ENGINE = OLAP
DUPLICATE KEY (RecordId, DataDate)
COMMENT '客户开发统计事实表'
DISTRIBUTED BY HASH(RecordId) BUCKETS 10
PROPERTIES (
    "replication_num" = "3"
);


INSERT OVERWRITE TABLE dwd.dwd_oa_mkt_customerdevelopment
SELECT
    d.RecordID                          AS RecordId,                -- 明细记录ID
    h.DataDate                          AS DataDate,                -- 单据日期
    h.Remarks                           AS RemarksHeader,           -- 表头备注
    h.EnterpriseID                      AS GroupId,                 -- 集团ID
    COALESCE(ent.EnterpriseName, '')    AS GroupName,               -- 集团名称
    h.OwnerID                           AS OwnerId,                 -- 制单人ID
    COALESCE(owner.Name, '')            AS OwnerName,               -- 制单人名称
    h.CreatedDate                       AS CreatedDate,             -- 单据创建日期
    d.NumericalOrder                    AS NumericalOrder,          -- 流水号
    d.NumericalOrderDetail              AS NumericalOrderDetail,    -- 明细流水号
    d.Guid                              AS Guid,                    -- 全球唯一关键字
    d.MarketID                          AS MarketId,                -- 部门ID
    COALESCE(mkt.SortName, '')          AS MarketName,              -- 部门名称
    d.SortID                            AS OrgId,                   -- 管理组织ID
    COALESCE(org.SortName, '')          AS OrgName,                 -- 管理组织名称
    d.PersonID                          AS PersonId,                -- 项目经理ID
    COALESCE(person.Name, '')           AS PersonName,              -- 项目经理名称
    d.OnlineIncrement                   AS OnlineIncrement,         -- 线索增量
    d.OnlineStock                       AS OnlineStock,             -- 线索存量
    d.OnlineSowQuantity                 AS OnlineSowQuantity,       -- 线索母猪存栏
    d.OnlineFatQuantity                 AS OnlineFatQuantity,       -- 线索肥猪存栏
    d.BusinessIncrement                 AS BusinessIncrement,       -- 商机增量
    d.BusinessChurn                     AS BusinessChurn,           -- 商机流失
    d.BusinessStock                     AS BusinessStock,           -- 商机存量
    d.BusinessSowQuantity               AS BusinessSowQuantity,     -- 商机母猪存栏
    d.BusinessFatQuantity               AS BusinessFatQuantity,     -- 商机肥猪存栏
    d.ProjectIncrement                  AS ProjectIncrement,        -- 项目增量
    d.ProjectChurn                      AS ProjectChurn,            -- 项目流失
    d.ProjectStock                      AS ProjectStock,            -- 项目存量
    d.ProjectCooperate                  AS ProjectCooperate,        -- 项目合作
    d.ProjectSuccessRate                AS ProjectSuccessRate,      -- 项目累计成功率
    d.ProjectSowQuantity                AS ProjectSowQuantity,      -- 项目母猪存栏
    d.ProjectFatQuantity                AS ProjectFatQuantity,      -- 项目肥猪存栏
    d.Remarks                           AS Remarks_Detail,          -- 明细备注
    d.ModifiedDate                      AS ModifiedDate,            -- 明细修改日期
    NOW()                               AS RunTime                  -- 跑批时间
FROM ods_oa_nxin_qlw_business.ods_sa_customerdevelopment h
INNER JOIN ods_oa_nxin_qlw_business.ods_sa_customerdevelopmentdetail d
    ON h.NumericalOrder = d.NumericalOrder
LEFT JOIN ods_oa_qlw_nxin_com.ods_biz_enterprise ent
    ON h.EnterpriseID = ent.EnterpriseID
LEFT JOIN ods_oa_nxin_qlw_business.ods_hr_person owner
    ON h.OwnerID = owner.bo_id
LEFT JOIN ods_oa_qlw_nxin_com.ods_bsorganizationsort mkt
    ON d.MarketID = mkt.SortID
LEFT JOIN ods_oa_qlw_nxin_com.ods_bsorganizationsort org
    ON d.SortID = org.SortID
LEFT JOIN ods_oa_qlw_nxin_com.ods_hr_person person
    ON d.PersonID = person.PersonID;

```

### dwd_oa_sd_sales

```TypeScript

CREATE TABLE if not exists dwd.dwd_oa_sd_sales (
  `RecordId` bigint NULL COMMENT "主键id",
  `NumericalOrder` bigint NULL COMMENT "流水号",
  `EnterpriseId` bigint NULL COMMENT "单位id",
  `DataDate` date NULL COMMENT "日期",
  `SalesType` bigint NULL COMMENT "销售类别",
  `SalesTypeName` varchar(800) NULL COMMENT "销售类别名称",
  `SalesAbstract` bigint NULL COMMENT "销售摘要",
  `SalesAbstractName` varchar(800) NULL COMMENT "销售摘要名称",
  `TicketedPointName` varchar(800) NULL COMMENT "单据字（开票点）名称",
  `TicketedPointId` bigint NULL COMMENT "字号（开票点）",
  `Number` bigint NULL COMMENT "单据号",
  `CustomerId` bigint NULL COMMENT "客户id",
  `CustomerName` varchar(2000) NULL COMMENT "客户名称",
  `SalesmanId` bigint NULL COMMENT "业务员",
  `SalesmanName` varchar(150) NULL COMMENT "业务员姓名",
  `MarketId` bigint NULL COMMENT "区域（部门）",
  `MarketName` varchar(200) NULL COMMENT "部门名称",
  `OrganizationSortId` bigint NULL COMMENT "业务单元",
  `ShippingAddress` varchar(5000) NULL COMMENT "发货地址",
  `DiscountReturn` decimal(18,4) NULL COMMENT "折扣返还",
  `DerateAmount` decimal(18,4) NULL COMMENT "抹零金额",
  `EnterpriseName` varchar(800) NULL COMMENT "单位名称",
  `EnterpriseFullName` varchar(800) NULL COMMENT "单位全称",
  `EnterprisePid` bigint NULL COMMENT "单位父级id",
  `PrintCount` bigint NULL COMMENT "打印次数",
  `ProductId` bigint NULL COMMENT "商品id",
  `ProductName` varchar(500) NULL COMMENT "商品id名称",
  `Specification` varchar(800) NULL COMMENT "规格",
  `ProductType` bigint NULL COMMENT "商品类型（字典表）",
  `ProductTypeName` varchar(800) NULL COMMENT "商品类型名称",
  `ScalingFactor` decimal(18,6) NULL COMMENT "换算系数",
  `MeasureUnit` varchar(120) NULL COMMENT "计量单位",
  `TaxRate` decimal(18,2) NULL COMMENT "税率",
  `Quantity` decimal(18,4) NULL COMMENT "数量",
  `*CompoundFeedQuantity` decimal(18,4) NULL COMMENT "换算成配合料的数量",*
  `Packages` decimal(18,4) NULL COMMENT "件（包）",
  `UnitPriceTax` decimal(18,4) NULL COMMENT "单价",
  `Amount` decimal(18,2) NULL COMMENT "金额",
  `UnitDiscount` decimal(18,4) NULL COMMENT "折扣金额（单位折扣）",
  `AmountAdjust` decimal(18,2) NULL COMMENT "调整金额",
  `AmountTotal` decimal(18,2) NULL COMMENT "总金额",
  `AmountNet` decimal(18,2) NULL COMMENT "销售净额",
  `IsGift` tinyint NULL COMMENT "赠送（0：否，1：是）",
  `Nconvert` decimal(18,4) NULL COMMENT "标准物折算系数,逻辑同换算系数",
  `AdjustPackages` decimal(18,4) NULL COMMENT "调整重量",
  `UnitDiscount1` decimal(18,4) NULL COMMENT "单位折扣1",
  `UnitDiscount2` decimal(18,4) NULL COMMENT "单位折扣2",
  `Remarks` varchar(5000) NULL COMMENT "备注",
  `DetailRemarks` varchar(5000) NULL COMMENT "详情备注",
  `CreateId` bigint NULL COMMENT "制单人id",
  `CreateTime` datetime NULL COMMENT "创建日期",
  `ModifyTime` datetime NULL COMMENT "最后修改日期",
  `RunTime` datetime NULL COMMENT "跑批时间"
) ENGINE=OLAP
DUPLICATE KEY(`RecordId`, `NumericalOrder`, `EnterpriseId`, `DataDate`, `SalesType`)
COMMENT 'OA_销售_销售单事实表'
DISTRIBUTED BY HASH(`RecordId`, `NumericalOrder`, `EnterpriseId`, `DataDate`, `SalesType`) BUCKETS 10;



insert overwrite table dwd.dwd_oa_sd_sales
**select**
       *ssd*.recordid **as** *RecordId*,
       *ss*.numericalorder **as** *NumericalOrder*,
       *ss*.enterpriseid **as** *EnterpriseId*,
       *ss*.datadate **as** *DataDate*,
       *ss*.salestype **as** *SalesType*,
       *type*.cdictname **as** *SalesTypeName*,
       *ss*.salesabstract **as** *SalesAbstract*,
       *abstract*.cdictname **as** *SalesAbstractName*,
       *t*.ticketedpointname **as** *TicketedPointName*,
       *ss*.ticketedpointid **as** *TicketedPointId*,
       *ss*.number **as** *Number*,
       *ss*.customerid **as** *CustomerId*,
       *cust*.customername **as** *CustomerName*,
       *ss*.salesmanid **as** *SalesmanId*,
       *person*.name **as** *SalesmanName*,
       *ss*.marketid **as** *MarketId*,
       *market*.marketname **as** *MarketName*,
       *ss*.organizationsortid **as** *OrganizationSortId*,
       *ss*.shippingaddress **as** *ShippingAddress*,
       *ss*.discountreturn **as** *DiscountReturn*,
       *ss*.derateamount **as** *DerateAmount*,
       *dde*.enterprisename **as** *EnterpriseName*,
       *dde*.enterprisefullname **as** *EnterpriseFullName*,
       *dde*.pid **as** *EnterprisePid*,
       *ss*.printcount **as** *PrintCount*,
       *ssd*.productid **as** *ProductId*,
       *prod*.productname **as** *ProductName*,
       *prod*.specification **as** *Specification*,
       *ssd*.producttype **as** *ProductType*,
       *protype*.cdictname **as** *ProductTypeName*,
       nvl(*ddpd*.scalingfactor, 1) **as** *ScalingFactor*,
       *ssd*.measureunit **as** *MeasureUnit*,
       nvl(*ssd*.taxrate, 0) **as** *TaxRate*,
       *ssd*.quantity **as** *Quantity*,
       **case** **when** *sf*.factor **is** **not** **null** **then** **round**(*ssd*.Quantity/(*sf*.factor/100),4)
       **else** *ssd*.Quantity **end** **as** *CompoundFeedQuantity*, -- 换算成配合料的数量
       *ssd*.packages **as** *Packages*,
       *ssd*.unitpricetax **as** *UnitPriceTax*,
       *ssd*.amount **as** *Amount*,
       *ssd*.unitdiscount **as** *UnitDiscount*,
       *ssd*.amountadjust **as** *AmountAdjust*,
       *ssd*.amounttotal **as** *AmountTotal*,
       **ROUND**((*ssd*.AmountTotal - *ssd*.AmountAdjust) / (1 + *ssd*.TaxRate), 2) **as** *AmountNet*,
       *ssd*.gift **as** *IsGift*,
       *ddpd*.nconvert **as** *Nconvert*,
       *ssd*.adjustpackages **as** *AdjustPackages*,
       *ssd*.unitdiscount_1 **as** *UnitDiscount1*,
       *ssd*.unitdiscount_2 **as** *UnitDiscount2*,
       *ss*.remarks **as** *Remarks*,
       *ssd*.Remarks **as** *DetailRemarks*,
       *ss*.ownerid **as** *CreateId*,
       *ss*.CreatedDate **as** *CreateTime*,
       *ss*.ModifiedDate **as** *ModifyTime*,
       **now**() **as** *RunTime*
**from** ods_oa_nxin_qlw_business.ods_sa_sales *ss*
**inner** **join** ods_oa_qlw_nxin_com.ods_biz_enterprise *dde*
    **on** *ss*.enterpriseid = *dde*.enterpriseid and dde.pid = '957025251000000'
**inner** **join** ods_oa_nxin_qlw_business.ods_sa_salesdetail *ssd*
    **on** *ss*.numericalorder = *ssd*.numericalorder
**left** **join** ods_oa_qlw_nxin_com.ods_biz_product *prod*
    **on** *ssd*.productid = *prod*.productid
**left** **join** ods_oa_qlw_nxin_com.ods_biz_customer *cust*
    **on** *ss*.customerid = *cust*.customerid
**left** **join** ods_oa_qlw_nxin_com.ods_biz_market *market*
    **on** *ss*.marketid = *market*.marketid
**left** **join** ods_oa_qlw_nxin_com.ods_hr_person *person*
    **on** *ss*.salesmanid = *person*.personid
**left** **join** ods_oa_qlw_nxin_com.ods_bsdatadict *type*
    **on** *ss*.salestype = *type*.dictid
**left** **join** ods_oa_qlw_nxin_com.ods_bsdatadict *abstract*
    **on** *ss*.salesabstract = *abstract*.dictid
**left** **join** ods_oa_qlw_nxin_com.ods_bsdatadict *protype*
    **on** *ssd*.producttype = *protype*.dictid
**left** **join** ods_oa_qlw_nxin_com.ods_biz_productdetail *ddpd*
    **on** *ss*.enterpriseid = *ddpd*.enterpriseid **and** *ssd*.productid = *ddpd*.productid
**left** **join** ods_oa_nxin_qlw_business.ods_biz_ticketedpoint *t*
    **on** *ss*.ticketedpointid = *t*.ticketedpointid
-- 新增换算逻辑
**left** **join** (
         **select**
                   *a*.productid,
               *a*.productname,
                   *f*.factor
        **from** ods_oa_qlw_nxin_com.ods_biz_product *a*
        **left** **join** ods_oa_qlw_nxin_com.ods_biz_productgroup *b*
            **on** *a*.productgroupid=*b*.productgroupid
        **left** **join** ods_oa_qlw_nxin_com.ods_biz_productgroupclassification *d*
            **on** *b*.classificationid=*d*.classificationid
    **left** **join** (
            **SELECT**
                    *t2*.product_catalog_L1_id,
                    *t2*.product_catalog_L1,
                    *t2*.product_catalog_L2_id,
                    *t2*.product_catalog_L2,
                    *t2*.factor
             **FROM** ods_crm_qlw_mk_uniondigital.ods_crm_business_setting_scheme *t1*
             **join** ods_crm_qlw_mk_uniondigital.ods_crm_pig_feed_conversion_scheme *t2* **on** *t1*.Id = *t2*.scheme_id
             **WHERE** *t1*.status != 0 **and** *t1*.Id = 2511202021080000153
    ) *f* **on** *f*.product_catalog_L2_id = split_part(*d*.caxis, '$',3) **and** *f*.product_catalog_L1_id = split_part(*d*.caxis, '$',2)
) *sf* **on** *sf*.productid = *prod*.productid;





```

### dws_crm_mkt_customerrisk_m

```SQL
CREATE TABLE if not exists dws.dws_crm_mkt_customerrisk_m (
    -- 客户基础维度
    YearMonth          date  NULL     COMMENT '年月',
    CustomerId         BIGINT      NOT NULL COMMENT '客户ID',
    CustomerName       VARCHAR(255) NULL     COMMENT '客户名称',
    IsPersonal BOOLEAN NULL COMMENT '是否个人客户',
    CustomerTypeId     BIGINT      NULL     COMMENT '客户类型ID',
    CustomerTypeName   VARCHAR(255) NULL     COMMENT '客户类型名称',
        AreaCode VARCHAR(765) COMMENT '地区编码',
          AreaName varchar(300) COMMENT '地区名称',

    -- 1.用量下降风险指标
    CurrSaleCnt        DECIMAL(18,6)  COMMENT '本月销售量',
    LastSaleCnt        DECIMAL(18,6)  COMMENT '上月销售量',
    SaleCntDropRate    DECIMAL(18,6)  COMMENT '销量环比下降幅度(%)',
    SaleDropFlag       TINYINT        COMMENT '用量下降风险标记 1=触发阈值 0=未触发',

    -- 2.用料比风险指标
    ActualFeedCnt      DECIMAL(18,6)  COMMENT '实际用料总量',
    TheoryFeedCnt      DECIMAL(18,6)  COMMENT '理论用料量',
    FeedRatio          DECIMAL(18,6)  COMMENT '实际/理论用料占比',
    FeedRatioDropFlag  TINYINT        COMMENT '用料比风险标记 1=触发阈值 0=未触发',

    -- 3.订单中断风险指标
    LastSaleOrderDate  DATE         COMMENT '最近一次销售单日期',
    ContinueNoSaleDays INT            COMMENT '连续无销售单天数',
    SaleInterruptFlag  TINYINT        COMMENT '订单中断风险标记 1=触发阈值 0=未触发',

    -- 4.拜访缺失风险指标
    LastVisitDate       DATE         COMMENT '最近一次拜访日期',
    ContinueNoVisitDays INT           COMMENT '连续无拜访天数',
    VisitLackFlag       TINYINT        COMMENT '拜访缺失风险标记 1=触发阈值 0=未触发',

    -- 5.竞品替代风险指标
    DbnFeedCnt         DECIMAL(18,6)  COMMENT '大北农用料量',
    CompetFeedCnt      DECIMAL(18,6)  COMMENT '竞品用料量',
    CompetFeedRatio    DECIMAL(18,6)  COMMENT '竞品用料占比(%)',
    CompetReplaceFlag  TINYINT        COMMENT '竞品替代风险标记 1=触发阈值 0=未触发',

    -- 6.经营异常风险指标（存栏）
    CurrSowStock       INT            COMMENT '本月母猪存栏',
    LastSowStock       INT            COMMENT '上月母猪存栏',
    StockDropRate      DECIMAL(18,6)  COMMENT '存栏环比下降幅度(%)',
    StockAbnormalFlag  TINYINT        COMMENT '经营异常风险标记 1=触发阈值 0=未触发',

    -- 分区字段 & 技术字段
    RunTime         DATETIME     NOT NULL COMMENT '数据更新时间'
) ENGINE=OLAP
DUPLICATE KEY(`YearMonth`, `CustomerId`)
COMMENT 'CRM_市场_客户风险月度汇总表'
PARTITION BY RANGE(`YearMonth`)()
DISTRIBUTED BY HASH(`CustomerId`) BUCKETS 10
PROPERTIES (
    "replication_allocation" = "tag.location.default: 3",
    "min_load_replica_num" = "-1",
    "is_being_synced" = "false",
    -- 核心修改：开启动态分区并设置为按月(MONTH)调度
    "dynamic_partition.enable" = "true",
    "dynamic_partition.time_unit" = "MONTH",
    "dynamic_partition.time_zone" = "Asia/Shanghai",
    -- 保留近3年历史分区(根据月表业务需求自行调整)
    "dynamic_partition.start" = "-36",
    -- 提前创建未来3个月的分区
    "dynamic_partition.end" = "3",
    "dynamic_partition.prefix" = "p",
    "dynamic_partition.replication_allocation" = "tag.location.default: 3",
    "dynamic_partition.buckets" = "10",
    "dynamic_partition.create_history_partition" = "true",
    "dynamic_partition.history_partition_num" = "36",
    "dynamic_partition.hot_partition_num" = "0",
    "storage_format" = "V2",
    "light_schema_change" = "true",
    "disable_auto_compaction" = "false"
);




insert overwrite table dws.dws_crm_mkt_customerrisk_m
select
        TO_DATE(DATE_FORMAT(NOW(), '%Y-%m-01')) as YearMonth,
        t1.CustomerId,
        t1.CustomerName,
        t1.IsPersonal,
        t1.CustomerTypeId,
        t1.CustomerTypeName,
        t1.AreaCode,
        t1.AreaName,
-- 1.用量下降风险指标
        t2.CurrSaleCnt,
        t2.LastSaleCnt,
        t2.SaleCntDropRate,
        case when t2.SaleCntDropRate <= -20 then 1 else 0 end as SaleDropFlag,
-- 2.用料比风险指标
    t2.CurrSaleCnt as ActualFeedCnt,
    t3.TheoryFeedCnt,
    CASE
        WHEN t3.TheoryFeedCnt = 0 THEN 0
        ELSE ROUND((t2.CurrSaleCnt - t3.TheoryFeedCnt) / t3.TheoryFeedCnt * 100, 2)
    END as FeedRatio,
    case when ROUND((t2.CurrSaleCnt - t3.TheoryFeedCnt) / t3.TheoryFeedCnt * 100, 2) <= -15 then 1 else 0 end as FeedRatioDropFlag,
-- 3.订单中断风险指标
    t4.LastSaleOrderDate,
    t4.ContinueNoSaleDays,
    case when t4.ContinueNoSaleDays >= 30 then 1 else 0 end as SaleInterruptFlag,
-- 4.拜访缺失风险指标
         t5.LastVisitDate,
         t5.ContinueNoVisitDays,
         case when t5.ContinueNoVisitDays >= 30 then 1 else 0 end as VisitLackFlag,
 -- 5.竞品替代风险指标
         t2.CurrSaleCnt as DbnFeedCnt, -- 销售数据就是大北农用量
         t6.CompetFeedCnt,
          CASE
        WHEN t2.CurrSaleCnt = 0 THEN 0
        ELSE ROUND((t6.CompetFeedCnt - t2.CurrSaleCnt) / t2.CurrSaleCnt * 100, 2)
    END as CompetFeedRatio,
    case when ROUND((t6.CompetFeedCnt - t2.CurrSaleCnt) / t2.CurrSaleCnt * 100, 2) >= 50 then 1 else 0 end as CompetReplaceFlag,
-- 6.经营异常风险指标（存栏）
        t7.CurrSowStock,
        t7.LastSowStock,
        t7.StockDropRate,
        case when t7.StockDropRate <= -30 then 1 else 0 end as SaleDropFlag,
        now() as RunTime
from dim.dim_crm_customer t1
-- 1.用量下降风险指标
left join
        (
                SELECT
                    CustomerId,
                    CustomerName,
                    CurrSaleCnt,
                    LastSaleCnt,
                    -- 环比下降幅度：(本月-上月)/上月 * 100，上月为0时避免除0报错
                    CASE
                        WHEN LastSaleCnt = 0 THEN 0
                        ELSE ROUND((CurrSaleCnt - LastSaleCnt) / LastSaleCnt * 100, 2)
                    END AS SaleCntDropRate
                FROM (
                    SELECT
                        CustomerId,
                        CustomerName,
                        SUM(CASE WHEN DATE_FORMAT(DataDate, '%Y-%m') = DATE_FORMAT(NOW(), '%Y-%m') THEN quantity ELSE 0 END) AS CurrSaleCnt,
                        SUM(CASE WHEN DATE_FORMAT(DataDate, '%Y-%m') = DATE_FORMAT(DATE_SUB(NOW(), INTERVAL 1 MONTH), '%Y-%m') THEN quantity ELSE 0 END) AS LastSaleCnt
                    FROM dwd.dwd_oa_sd_sales t2
                    GROUP BY CustomerId, CustomerName
                ) m
        ) t2 on t1.CustomerId = t2.CustomerId
-- 2.用料比风险指标
left join
        (
                select
                        CustomerId,
                        CustomerName,
                        YearMonth,
                        sum(TotalSowInventoryTon + TotalFatInventoryTon) as TheoryFeedCnt -- 理论用量
                from dwd.dwd_crm_mkt_customerinventory
                where YearMonth = DATE_FORMAT(NOW(), '%Y-%m-01')
                group by CustomerId, CustomerName,YearMonth
        ) t3 on t1.CustomerId = t3.CustomerId
-- 3.订单中断风险指标
left join
        (
                SELECT
                    CustomerId,
                    CustomerName,
                    MAX(DataDate) AS LastSaleOrderDate,
                    DATEDIFF(NOW(), MAX(DataDate)) AS ContinueNoSaleDays
                FROM dwd.dwd_oa_sd_sales t2
                GROUP BY CustomerId, CustomerName
        ) t4  on t1.CustomerId = t4.CustomerId
-- 4.拜访缺失风险指标
left join
        (
                select
                        CustomerId,
                        CustomerName,
                        MAX(CreatedTime) AS LastVisitDate,
                    DATEDIFF(NOW(), MAX(CreatedTime)) AS ContinueNoVisitDays
                from dwd.dwd_crm_mkt_customervisit
                GROUP BY CustomerId, CustomerName
        ) t5  on t1.CustomerId = t5.CustomerId
 -- 5.竞品替代风险指标
 left join
        (
                select
                        CustomerId,
                        CustomerName,
                        YearMonth,
                        sum(TotalCompetTon) as CompetFeedCnt
                from dwd.dwd_crm_mkt_customerinventory
                where YearMonth = DATE_FORMAT(NOW(), '%Y-%m-01')
                group by CustomerId, CustomerName,YearMonth
        ) t6  on t1.CustomerId = t6.CustomerId
-- 6.经营异常风险指标（存栏）
 left join
        (
                SELECT
                    CustomerId,
                    CustomerName,
                    CurrSowStock,
                    LastSowStock,
                    -- 环比下降幅度：(本月-上月)/上月 * 100，上月为0时避免除0报错
                    CASE
                        WHEN LastSowStock = 0 THEN 0
                        ELSE ROUND((CurrSowStock - LastSowStock) / LastSowStock * 100, 2)
                    END AS StockDropRate
                FROM (
                    SELECT
                        CustomerId,
                        CustomerName,
                        SUM(CASE WHEN YearMonth = DATE_FORMAT(NOW(), '%Y-%m-%1') THEN SowPigNum + FatPigNum ELSE 0 END) AS CurrSowStock,
                        SUM(CASE WHEN YearMonth = DATE_FORMAT(DATE_SUB(NOW(), INTERVAL 1 MONTH), '%Y-%m-%1') THEN SowPigNum + FatPigNum ELSE 0 END) AS LastSowStock
                    FROM dwd.dwd_crm_mkt_customerinventory
                    GROUP BY CustomerId, CustomerName
                ) m
        ) t7  on t1.CustomerId = t7.CustomerId;
```

### ads_crm_mkt_customerriskscore_m

```SQL
CREATE TABLE if not exists ads.ads_crm_mkt_customerriskscore_m (
    -- 客户基础维度
    YearMonth          date  NULL     COMMENT '年月',
    CustomerId          BIGINT      NOT NULL COMMENT '客户ID',
    CustomerName        VARCHAR(255) NULL     COMMENT '客户名称',
    IsPersonal BOOLEAN NULL COMMENT '是否个人客户',
    CustomerTypeId     BIGINT      NULL     COMMENT '客户类型ID',
    CustomerTypeName   VARCHAR(255) NULL     COMMENT '客户类型名称',
        AreaCode VARCHAR(765) COMMENT '地区编码',
          AreaName varchar(300) COMMENT '地区名称',

    -- 综合评分 & 风险等级
    RiskTotalScore      INT          COMMENT '风险总分（加权后）',
    RiskLevel           TINYINT      COMMENT '风险等级 1高/2中/3低/4正常',
    RiskLevelName       VARCHAR(20) NULL     COMMENT '风险等级名称 高风险/中风险/低风险/正常',
    RiskRuleCnt         INT          COMMENT '触发风险规则总条数',

    -- 各指标单项得分 + 当前生效权重
    ScoreSaleDrop       INT          COMMENT '用量下降风险指标得分',
    WeightSaleDrop      DECIMAL(5,2)  COMMENT '用量下降风险指标当前权重',
    ScoreFeedRatio      INT          COMMENT '用料比风险指标得分',
    WeightFeedRatio     DECIMAL(5,2)  COMMENT '用料比风险指标当前权重',
    ScoreSaleInterrupt  INT          COMMENT '订单中断风险指标得分',
    WeightSaleInterrupt DECIMAL(5,2)  COMMENT '订单中断风险指标当前权重',
    ScoreVisitLack     INT           COMMENT '拜访缺失风险指标得分',
    WeightVisitLack    DECIMAL(5,2)  COMMENT '拜访缺失风险指标当前权重',
    ScoreCompet        INT           COMMENT '竞品替代风险指标得分',
    WeightCompet       DECIMAL(5,2)  COMMENT '竞品替代风险指标当前权重',
    ScoreStock         INT           COMMENT '经营异常风险指标得分',
    WeightStock        DECIMAL(5,2) COMMENT '经营异常风险指标当前权重',
    -- 分区字段 & 技术字段
    RunTime         DATETIME     NOT NULL COMMENT '数据更新时间'
) ENGINE=OLAP
DUPLICATE KEY(`YearMonth`, `CustomerId`)
COMMENT 'CRM_市场_客户风险评分等级表'
PARTITION BY RANGE(`YearMonth`)()
DISTRIBUTED BY HASH(`CustomerId`) BUCKETS 10
PROPERTIES (
    "replication_allocation" = "tag.location.default: 3",
    "min_load_replica_num" = "-1",
    "is_being_synced" = "false",
    -- 核心修改：开启动态分区并设置为按月(MONTH)调度
    "dynamic_partition.enable" = "true",
    "dynamic_partition.time_unit" = "MONTH",
    "dynamic_partition.time_zone" = "Asia/Shanghai",
    -- 保留近3年历史分区(根据月表业务需求自行调整)
    "dynamic_partition.start" = "-36",
    -- 提前创建未来3个月的分区
    "dynamic_partition.end" = "3",
    "dynamic_partition.prefix" = "p",
    "dynamic_partition.replication_allocation" = "tag.location.default: 3",
    "dynamic_partition.buckets" = "10",
    "dynamic_partition.create_history_partition" = "true",
    "dynamic_partition.history_partition_num" = "36",
    "dynamic_partition.hot_partition_num" = "0",
    "storage_format" = "V2",
    "light_schema_change" = "true",
    "disable_auto_compaction" = "false"
);



insert into ads.ads_crm_mkt_customerriskscore_m
with tmp as (
        select
        distinct
                YearMonth, CustomerId, CustomerName, IsPersonal, CustomerTypeId, CustomerTypeName, AreaCode, AreaName,
                case when SaleDropFlag = 1 then 25 else 0 end +
                case when FeedRatioDropFlag = 1 then 25 else 0 end +
                case when SaleInterruptFlag = 1 then 20 else 0 end +
                case when VisitLackFlag = 1 then 10 else 0 end +
                case when CompetReplaceFlag = 1 then 15 else 0 end +
                case when StockAbnormalFlag = 1 then  5 else 0 end as RiskTotalScore,

                case when SaleDropFlag = 1 then 1 else 0 end +
                case when FeedRatioDropFlag = 1 then 1 else 0 end +
                case when SaleInterruptFlag = 1 then 1 else 0 end +
                case when VisitLackFlag = 1 then 1 else 0 end +
                case when CompetReplaceFlag = 1 then 1 else 0 end +
                case when StockAbnormalFlag = 1 then  1 else 0 end as RiskRuleCnt,
                --
                case when SaleDropFlag = 1 then 25 else 0 end as ScoreSaleDrop,
                25 as WeightSaleDrop,
                case when FeedRatioDropFlag = 1 then 25 else 0 end as ScoreFeedRatio,
                25 as WeightFeedRatio,
                case when SaleInterruptFlag = 1 then 20 else 0 end as ScoreSaleInterrupt,
                20 as WeightSaleInterrupt,
                case when VisitLackFlag = 1 then 10 else 0 end as ScoreVisitLack,
                10 as WeightVisitLack,
                case when CompetReplaceFlag = 1 then 15 else 0 end as ScoreCompet,
                15 as WeightCompet,
                case when StockAbnormalFlag = 1 then  5 else 0 end as ScoreStock,
                5 as WeightStock,
                now() as RunTime
        from dws.dws_crm_mkt_customerrisk_m
    where YearMonth = TO_DATE(DATE_FORMAT(now(), '%Y-%m-01'))
)
select
        t1.YearMonth,
        t1.CustomerId, t1.CustomerName,
        t1.IsPersonal, t1.CustomerTypeId, t1.CustomerTypeName,
        t1.AreaCode, t1.AreaName,
        RiskTotalScore,
        case when RiskTotalScore <= 100 and RiskTotalScore >= 80 then 1
                 when RiskTotalScore < 80 and RiskTotalScore >= 50 then 2
                 when RiskTotalScore < 50 and RiskTotalScore >= 20 then 3
                 when RiskTotalScore < 20 and RiskTotalScore >= 0 then 4 end as RiskLevel,
        case when RiskTotalScore <= 100 and RiskTotalScore >= 80 then '高风险'
                 when RiskTotalScore < 80 and RiskTotalScore >= 50 then '中风险'
                 when RiskTotalScore < 50 and RiskTotalScore >= 20 then '低风险'
                 when RiskTotalScore < 20 and RiskTotalScore >= 0 then '正常' end as RiskLevelName,
        RiskRuleCnt, ScoreSaleDrop, WeightSaleDrop,
        ScoreFeedRatio, WeightFeedRatio, ScoreSaleInterrupt, WeightSaleInterrupt,
        ScoreVisitLack, WeightVisitLack, ScoreCompet, WeightCompet, ScoreStock, WeightStock, RunTime
from tmp t1
```

### dwd_crm_mkt_customerinventory

```SQL
CREATE TABLE IF NOT EXISTS dwd.dwd_crm_mkt_customerinventory (
    YearMonth DATE COMMENT '盘点月份',
    CustomerId BIGINT COMMENT '客户Id',
    FarmId BIGINT COMMENT '猪场Id',
    MarketInventoryId BIGINT  NULL COMMENT '市场盘点主键Id',
    CustomerName VARCHAR(100) COMMENT '客户名称',
    CustomerTypeId BIGINT COMMENT '客户类型Id',
    CustomerTypeName VARCHAR(255) COMMENT '客户类型名称',
    FarmName VARCHAR(100) COMMENT '猪场名称',
    VisitId BIGINT COMMENT '拜访Id',
    Year VARCHAR(4) COMMENT '年份',
    Month VARCHAR(2) COMMENT '月份',
    Quarter VARCHAR(2) COMMENT '季度',
    FromDate DATE COMMENT '开始日期',
    ToDate DATE COMMENT '结束日期',
    SowPigNum INT DEFAULT '0' COMMENT '母猪存栏数量(头)',
    BoarPigNum INT DEFAULT '0' COMMENT '公猪存栏数量(头)',
    PigletPigNum INT DEFAULT '0' COMMENT '仔猪存栏数量(头)',
    FatPigNum INT DEFAULT '0' COMMENT '肥猪存栏数量(头)',
    FatPigOutNum INT DEFAULT '0' COMMENT '肥猪出栏数量(头)',
    TotalProcurementAmt DECIMAL(18,6) DEFAULT '0.000000' COMMENT '动保用量-预计采购费用（元/月）',
    TotalSowInventoryTon DECIMAL(18,6) DEFAULT '0.000000' COMMENT '母猪存栏用料量 (标吨)',
    TotalFatInventoryTon DECIMAL(18,6) DEFAULT '0.000000' COMMENT '肥猪存栏用料量 (标吨)',
    TotalFatOutTon DECIMAL(18,6) DEFAULT '0.000000' COMMENT '肥猪出栏用料量 (标吨)',
    TotalCompetTon DECIMAL(18,6) DEFAULT '0.000000' COMMENT '竞品用料量 (标吨)',
    InventorySource BIGINT COMMENT '盘点来源',
    InventorySourceName VARCHAR(50) COMMENT '盘点来源名称',
    CustmomerProfileOperationType BIGINT COMMENT '客户档案操作类型',
    Priority INT COMMENT '优先级',
    Status INT COMMENT '数据状态(待确认/已确认/作废)',
    Remarks VARCHAR(900) COMMENT '备注',
    CreatedId BIGINT  NULL COMMENT '创建人Id',
    CreatedName VARCHAR(50) COMMENT '创建人姓名',
    CreatedTime DATETIME  NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    ModifyId BIGINT COMMENT '更新人id',
    ModifyName VARCHAR(50) COMMENT '更新人姓名',
    ModifyTime DATETIME DEFAULT CURRENT_TIMESTAMP COMMENT '更新时间',
    RunTime DATETIME COMMENT '跑批时间'
)
ENGINE = OLAP
DUPLICATE KEY(YearMonth,CustomerId,FarmId,MarketInventoryId)
COMMENT 'dwd层_客户市场盘点数据(按月统计)'
PARTITION BY RANGE(YearMonth)()
DISTRIBUTED BY HASH(CustomerId,FarmId) BUCKETS 10
PROPERTIES (
"replication_allocation" = "tag.location.default: 3",
"dynamic_partition.enable" = "true",
"dynamic_partition.time_unit" = "month",
"dynamic_partition.time_zone" = "Asia/Shanghai",
"dynamic_partition.start" = "-2147483648",
"dynamic_partition.end" = "2",
"dynamic_partition.prefix" = "p",
"dynamic_partition.replication_allocation" = "tag.location.default: 3",
"dynamic_partition.buckets" = "8",
"dynamic_partition.create_history_partition" = "true",
"dynamic_partition.history_partition_num" = "70",
"dynamic_partition.start_day_of_month" = "1"
);






INSERT OVERWRITE TABLE  dwd.dwd_crm_mkt_customerinventory
SELECT
    inventory_month,
    customer_id,
    pig_farm_id,
    id,
    customer_name,
    customer_type_id,
    customer_type,
    pig_farm_name,
    visit_id,
    yearly,
    monthly,
    quarter,
    from_date,
    to_date,
    total_sow_pig,
    total_boar_pig,
    total_piglet_pig,
    total_stock_market_pig,
    total_offtake_market_pig,
    total_procurement_amt,
    total_sow_inventory_ton,
    total_fat_inventory_ton,
    total_fat_out_ton,
    total_compet_ton,
    inventory_source,
    inventory_source_name,
    custmomer_profile_operation_type,
    priority,
    status,
    remarks,
    created_by,
    created_name,
    created_on,
    updated_by,
    updated_name,
    updated_on,
    now()
FROM ods_crm_qlw_mk_uniondigital.ods_crm_pig_market_inventory
where status IN (1, 0);
;
```
