## 需要有一个swagger.go文件
使用`_`导入所有包含文档注解的包
```go
package main

import (
	_ "github.com/teambition/swaggo/example/pkg/api"
)
// @Version 1.0.0
// @Title Swagger Example API
// @Description Swagger Example API
// @Host http://127.0.0.1:3000
// @BasePath /api
// @Contact swagger@teambition.com
// @TermsOfServiceUrl http://teambition.com/
// @License Apache
// @LicenseUrl http://teambition.com/
```
**@Version** API版本号

**@Title** 服务名称

**@Description** 服务描述 

**@Host** 可用服务器地址，用于测试
 
**@BasePath** API路径的前缀
 
**@Contact** 作者信息
 
**@TermsOfServiceUrl** 服务条款说明地址

**@License** 开源协议
 
**@LicenseUrl** 协议地址 

## controller注解
```go
// @Name Controller
// @Description test apis
type Controller struct {
}
```
**@Name** 资源名称
 
**@Description** 资源描述

## handler注解
```go
```