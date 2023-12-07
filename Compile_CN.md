## 准备环境
环境需要有python2和python3两个版本，本文使用anaconda进行python环境的管理

## 依赖安装
```
# 切换python2环境
conda activate py27
pip install -r requirements.txt
# 切换python3环境
conda activate py38
pip install -r requirements3.txt
```

## 进行打包
```
conda activate py27
sh rpm/build.sh executer
conda activate py38
sh rpm/build.sh rpm_obd
```

## 常见问题
1. 遇到 _mysql.c:44:23: fatal error: my_config.h: No such file or directory
`yum install mysql-devel`
2. 遇到 backports/lzma/_lzmamodule.c:115:18: fatal error: lzma.h: No such file or directory
`yum install xz-devel`