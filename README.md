# AiChatDemo

基于 Spring Boot 3 与 Spring AI 的 LLM 集成示例，通过阿里云百炼（DashScope）调用通义千问大模型。

## 技术栈
- Java 17
- Spring Boot 3.2.5
- Spring AI 1.0.0-M6
- Spring AI Alibaba Starter
- 通义千问（Qwen）

## 前置条件
- JDK 17+
- Maven 3.8+
- 阿里云百炼 API Key

## 配置
- 设置系统环境变量:`DASHSCOPE_API_KEY=sk-你的百炼API密钥`

## 功能
- 提供 HTTP 接口调用大模型
- 基于环境变量安全注入 API Key
- 支持浏览器直接访问

## 接口示例
GET http://localhost:8080/chat?message=你好

## 运行方式
```bash
mvn spring-boot:run
```

## 说明
本项目为 AI 应用开发学习项目，后续将扩展为课程问答 RAG 与多智能体系统。
