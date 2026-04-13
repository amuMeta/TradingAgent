重启项目的步骤：
1. 停止当前运行的服务
# 查找并杀死占用 8001 端口的进程
lsof -ti:8001 | xargs kill -9
2. 重新启动 Web 应用
cd /home/hilo/桌面/Trading-Agent/FinRobot-master
source venv/bin/activate
python run_web_app.py
3. 访问
浏览器打开 http://127.0.0.1:8001