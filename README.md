# get_GEFS
scripts to get GEFS data

<!-- local-audit:2026-12-20:start -->

## 仓库说明与审计记录

### 用途

从公开数据源选取 GEFS/GFS 产品、下载 GRIB 子集，并抽取降水、海平面气压与 10 m 风。

### 主要入口

- `autodownload_GEFS_pgrb_2ab.sh`、`get_gefs_amazon_curl.pl`、`get_gefs_aws_cli.pl`、`retreive_apcp.sh`。
- Shell、Perl、curl 或 AWS CLI；变量抽取另需 wgrib2。当前端点、产品路径与历史脚本的适配未联网测试。

### 已核对的范围

- 基准提交：`6cc8081b8b9f`。Shell 语法 6 个文件；ShellCheck 6 个文件。
- 执行的是只读静态检查，不是集成测试；未执行此仓库的脚本、联网下载或科研计算。

### 发现与限制

- 在上述覆盖范围内，未确认新的失败项；不等于代码可运行或算法正确。

### 建议的下一步

只试一个起报时次、一个成员，检查对象名、索引字节范围及 GRIB 内实际预报时效后再批量运行。

<!-- local-audit:2026-12-20:end -->
