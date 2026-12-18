# Bonbon Rally 克隆站

来源: https://lxfater.github.io/bonbon-rally/ (单文件自包含, 无外部资源)

## 本地启动
- 双击 `start.bat`，或:
  `python -m http.server 8901 --bind 127.0.0.1 --directory site`
- 访问 http://127.0.0.1:8901/

## 部署到线上
- GitHub Pages: 把 `site/` 内容推到 `gh-pages` 分支或 `main` 根目录即可（含 `.nojekyll`）
- 任意静态托管 (Cloudflare Pages / Vercel / Nginx) 直接上传 `site/` 目录
- Nginx 配置:
  ```
  server {
      listen 80;
      server_name example.com;
      root /var/www/bonbon-rally;
      index index.html;
  }
  ```
