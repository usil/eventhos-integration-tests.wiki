## All in one machine

```
docker exec -it eventhos-api cat /app/credentials.txt
set BROWSER=chrome
set SERVER_IP=$(hostname -I | awk '{print $1}')
set EVENTHOS_WEB_BASE_URL=http://$SERVER_IP:2110
set EVENTHOS_API_BASE_URL=http://localhost:2109
set MOCK_SERVER_DOMAIN=$SERVER_IP
set MOCK_SERVER_PORT=9000
set ADMIN_PASSWORD=4El9kVAmOHWVCcYoDzQ9wZ8T3s5xr4Cj
npm install chromedriver --detect_chromedriver_version
npm install
npm run test
```

## real http domains

```
docker exec -it zero-code-api cat /app/credentials.txt
set BROWSER=chrome
set ZERO_CODE_WEB_BASE_URL=http://zero-code-ui.acme.com
set ZERO_CODE_API_BASE_URL=http://zero-code-api.acme.com
set ADMIN_PASSWORD=*******
npm install chromedriver --detect_chromedriver_version
npm install
npm run test
```
