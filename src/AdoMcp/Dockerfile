# 1. 编译阶段
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src

# 复制项目文件并还原依赖
COPY . .
RUN dotnet restore ./AdoMcp.csproj -r linux-x64

# 编译并发布为 Release 产物
RUN dotnet publish ./AdoMcp.csproj -c Release --self-contained true -r linux-x64 -o /app/publish --no-restore

# 2. 运行阶段, 使用微软官方提供的 .NET 10.0 预览版运行时作为基础镜像
FROM mcr.microsoft.com/dotnet/runtime:10.0 AS base
WORKDIR /app

# 安装必要的区域语言包（防止 Oracle/SQL Server 中文乱码）
RUN apt-get update && apt-get install -y locales && rm -rf /var/lib/apt/lists/* \
    && echo "zh_CN.UTF-8 UTF-8" > /etc/locale.gen && locale-gen
ENV LANG=zh_CN.UTF-8

# 复制发布产物
COPY --from=build /app/publish .

# 暴露 SSE 模式所需的 HTTP 端口
EXPOSE 5100 

# 默认启动命令：启动为 SSE 传输模式
ENTRYPOINT ["dotnet", "AdoMcp.dll","--http"]


