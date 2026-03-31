 # Harness Demo                                                                                                                 
                                                                                                                                 
  这是一个用于演示 Harness CI/CD 流程的简单项目。                                                                                
                                                                                                                                 
  ## 项目介绍                                                                                                                    
                  
  本项目包含一个简单的网页应用，用于演示如何使用 Harness 平台实现自动化构建和部署。                                              
                  
  ## 项目结构                                                                                                                    
                  
  harness-demo/                                                                                                                  
  ├── index.html      # 网页文件
  ├── Dockerfile      # Docker 构建配置                                                                                          
  └── README.md       # 项目说明                                                                                                 
                                                                                                                                 
  ## 功能特点                                                                                                                    
                                                                                                                                 
  - 简单的 HTML 网页，无需复杂依赖                                                                                               
  - 使用 Nginx 作为 Web 服务器                                                                                                   
  - 支持 Docker 容器化部署                                                                                                       
                                                                                                                                 
  ## 本地预览                                                                                                                    
                                                                                                                                 
  ```bash                                                                                                                        
  # 直接打开网页  
  open index.html                                                                                                                
                                                                                                                                 
  # 或使用 Docker 构建                                                                                                           
  docker build -t harness-demo .                                                                                                 
  docker run -p 8080:80 harness-demo                                                                                             
                                                                                                                                 
  演示流程                                                                                                                       
                                                                                                                                 
  1. 创建 Pipeline - 在 Harness 中创建流水线                                                                                     
  2. 自动构建 - 构建 Docker 镜像
  3. 自动部署 - 部署到目标环境                                                                                                   
  4. 失败回滚 - 演示自动回滚功能                                                                                                 
                                                                                                                                 
  ---                                                                                                                            
  本项目用于 Harness 平台演示                                                                                                    
                                                                                                                                 
  复制后可以：    
  1. 在 GitHub 仓库页面点击 **"Add file"** → **"Create new file"**                                                               
  2. 文件名填 `README.md`                                                                                                        
  3. 把上面的内容粘贴进去                                                                                                        
  4. 点击 **"Commit new file"**   
