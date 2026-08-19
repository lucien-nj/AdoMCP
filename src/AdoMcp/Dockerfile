# 使用微软官方提供的 .NET 10.0 预览版运行时作为基础镜像
FROM mcr.microsoft.com/dotnet/runtime:10.0-preview AS base
WORKDIR /app

# 安装必要的区域语言包（防止 Oracle/SQL Server 中文乱码）
RUN apt-get update && apt-get install -y locales && rm -rf /var/lib/apt/lists/* \
    && echo "zh_CN.UTF-8 UTF-8" > /etc/locale.gen && locale-gen
ENV LANG=zh_CN.UTF-8

# 将你用 10.0 编译好的程序拷贝进镜像
COPY ./bin/Release/net10.0/linux-x64/publish/ .

# 暴露 SSE 模式所需的 HTTP 端口
EXPOSE 5100 

# 默认启动命令：启动为 SSE 传输模式
ENTRYPOINT ["dotnet", "AdoMcp.dll","--http"]



