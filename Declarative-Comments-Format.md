### 需要有一个swagger.go文件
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