How to deploy [Saveto.co](https://saveto.co) in production server.

1. Install `nginx`, `pm2`

    ```sh
    sudo apt-get install -y nginx
    sudo npm i -g pm2
    ```

2. Start `PM2` instance.

    ```sh
    pm2 start app.js -i 2 -n 'saveto'
    ```

    With:
         * **-i 2**: start Saveto with 2 instances cluster mode. When some instance down, web service still     available in another one. Make your website has no downtime. 
     * **-n 'saveto'** instance name.

    You will see:
    ```sh
    [PM2] Starting app.js in cluster_mode (2 instances)
    [PM2] Done.
    ┌──────────┬────┬─────────┬──────┬────────┬─────────┬────────┬─────────────┬──────────┐
    │ App name │ id │ mode    │ pid  │ status │ restart │ uptime │ memory      │ watching │
    ├──────────┼────┼─────────┼──────┼────────┼─────────┼────────┼─────────────┼──────────┤
    │ quick    │ 0  │ cluster │ 8362 │ online │ 0       │ 0s     │ 18.047 MB   │ disabled │
    │ quick    │ 1  │ cluster │ 8371 │ online │ 0       │ 0s     │ 15.105 MB   │ disabled │
    └──────────┴────┴─────────┴──────┴────────┴─────────┴────────┴─────────────┴──────────┘
    ```


